# ADR-003: Adopción de API Gateway como punto único de entrada para clientes web y móvil

- Estado: Propuesto (diseño previsto, pendiente de implementación)
- Fecha: 2026-11-28
- Proyecto: SREI — Sistema de Registro de Eventos Interculturales
- Responsable: César Macías

## 1. Contexto

En la primera entrega (E1), el diseño inicial en `c4-contenedores` contemplaba que la aplicación web (Angular 21) se comunicara de forma directa con cada uno de los microservicios mediante los enlaces previstos `INT-04` (hacia `servicio-eventos`), `INT-05` (hacia `servicio-consulta`) e `INT-06` (hacia `servicio-usuarios`).

Para la etapa actual (taller FORM-TL-02 y planificación de E2), se suma un cliente móvil orientado a estudiantes y asistentes. Mantener conexiones directas desde ambos clientes hacia cada servicio por separado genera varios inconvenientes:

1. **Acoplamiento de los clientes a los puertos y rutas internas:** Cualquier cambio de puerto o reorganización de endpoints obligaría a actualizar la configuración del frontend web y de la aplicación móvil.
2. **Validación repetida en cada servicio:** Cada microservicio tendría que gestionar por separado el control de origen cruzado (CORS), la verificación inicial del token JWT y el control de tráfico.
3. **Ausencia de control de tasa de solicitudes:** Sin un punto de entrada común, resulta más difícil limitar peticiones abusivas o intentos repetidos sobre rutas sensibles antes de que lleguen a la lógica de negocio.

Por ello se necesita decidir cómo organizar el acceso de los clientes web y móvil hacia los tres microservicios del SREI.

## 2. Alternativas consideradas

### Opción A: Acceso directo de los clientes a cada microservicio (diseño inicial de E1)
La aplicación web y el cliente móvil llamarían directo a `servicio-eventos` (8080), `servicio-consulta` (8081) y `servicio-usuarios` (8082 propuesto).
- **A favor:** No agrega un componente intermedio ni un salto adicional de red.
- **En contra:** Expone múltiples puertos hacia los clientes y obliga a duplicar reglas de CORS, validación inicial de tokens y límite de solicitudes en los tres servicios.
- **Resultado:** Descartada.

### Opción B: API Gateway único (Spring Cloud Gateway)
Se incorpora un contenedor perimetral único en el ecosistema Spring Boot / Java 21 (puerto 8000 propuesto) que centraliza el enrutamiento, la validación perimetral de tokens JWT y el límite de solicitudes.
- **A favor:**
  - Los clientes web y móvil solo conocen una dirección de entrada.
  - Centraliza el control de CORS, la verificación de firma/expiración del JWT y la limitación de solicitudes antes de alcanzar los servicios de negocio.
  - Mantiene la misma plataforma Java / Spring Boot ya adoptada en `ADR-001`.
- **En contra:**
  - Introduce un salto de red adicional en cada petición.
  - Puede convertirse en un único punto de falla (SPOF) si corre con una sola instancia y no se prevén mecanismos de recuperación.
- **Resultado:** Elegida.

### Opción C: Backend for Frontend (BFF) separado para web y móvil
Mantener dos puertas de enlace distintas, una para la aplicación web y otra para el cliente móvil.
- **A favor:** Permite adaptar respuestas por tipo de pantalla o cliente.
- **En contra:** Duplica componentes, configuración y despliegue cuando ambos clientes consumen los mismos recursos REST del SREI.
- **Resultado:** Descartada para esta etapa.

## 3. Decisión

Se propone incorporar un **API Gateway único** (Opción B, previsto con Spring Cloud Gateway en el puerto 8000) como entrada exclusiva para los clientes web y móvil. Ninguno de los dos clientes se comunicará de forma directa con los microservicios ni con las bases de datos.

El Gateway concentrará tres funciones previstas:

1. **Enrutamiento hacia los microservicios:** Redirigirá el tráfico bajo prefijos definidos según la base común del equipo:
   - `/api/eventos/**` → `servicio-eventos` (puerto 8080).
   - `/api/consultas/**` → `servicio-consulta` (puerto 8081).
   - `/api/usuarios/**` → `servicio-usuarios` (puerto 8082 propuesto).
2. **Validación perimetral de JWT:**
   - La **emisión** del token JWT corresponderá únicamente a `servicio-usuarios` al validar credenciales en `POST /api/usuarios/auth/login`.
   - El **API Gateway validará** la firma y la vigencia del JWT en las rutas protegidas antes de reenviar la petición; si falta el token o es inválido, responderá `HTTP 401`.
3. **Límite de solicitudes (*rate limiting*):** Se prevé aplicar un filtro de control de tasa por IP en rutas públicas (como inicio de sesión y registro) y por usuario autenticado en rutas protegidas, devolviendo `HTTP 429` cuando se supere el límite configurado.

Con este cambio, los enlaces previstos `INT-04`, `INT-05` e `INT-06` de la Entrega 1 se ajustan para pasar a través del Gateway:
`Clientes (web y móvil) → REST/HTTPS (SYNC) → API Gateway → REST/HTTP (SYNC) → microservicios`.

El API Gateway no almacenará datos de negocio ni consultará directamente ninguna base PostgreSQL.

## 4. Consecuencias

### Positivas
- Unifica la entrada de la aplicación web y del cliente móvil detrás de una sola URL base.
- Evita exponer directamente los puertos internos de `servicio-eventos`, `servicio-consulta` y `servicio-usuarios`.
- Centraliza CORS, control de tasa de peticiones y validación inicial de tokens en una sola pieza, manteniendo el aislamiento de datos definido en `ADR-001` y `RNF-06`.

### Negativas y riesgos previstos
- **Único punto de falla (SPOF):** Si el API Gateway se cae, ni el cliente web ni el móvil pueden acceder al sistema aunque los microservicios sigan arriba.
  - *Mitigación prevista:* Configurar verificaciones de salud (por ejemplo, `/actuator/health`) para reiniciar el contenedor ante fallos y, en un entorno productivo, contemplar réplicas detrás de un balanceador de carga.
- **Usuario desactivado con sesión abierta:** Como un JWT sin estado sigue siendo válido hasta expirar, un usuario desactivado (`HU-03`) podría seguir haciendo peticiones durante ese lapso.
  - *Mitigación prevista:* Utilizar tiempos de vida cortos en el token de acceso y mantener la verificación síncrona del estado activo mediante `INT-02`. Este canal conecta `servicio-consulta` con `servicio-usuarios` a través de dos endpoints: `GET /api/usuarios/validar/{id}`, para confirmar que la cuenta sigue activa antes de registrar una inscripción, y `GET /api/usuarios/{id}`, para obtener el nombre del asistente al generar informes de participación. Ambos usos corresponden únicamente a operaciones de consulta e inscripción; el alcance de otros canales, como los relacionados con propuestas, se definirá cuando se diseñen esos flujos.
- **Salto de red adicional:** Pasar por el Gateway añade un paso más frente a la llamada directa.
  - *Mitigación y seguimiento:* Se prevé usar el modelo reactivo de Spring Cloud Gateway y, una vez implementado en E2, medir su impacto real en los tiempos de respuesta para verificar el cumplimiento de `RNF-01` (umbral máximo de 1.0 s por petición).

## 5. Estado y trazabilidad

Todo lo descrito en este ADR corresponde al diseño arquitectónico previsto en el taller FORM-TL-02; todavía no existe código implementado ni mediciones ejecutadas del API Gateway.

- **Requisitos relacionados:** `SyRS-003`, `SyRS-010`, `SECRS-002`, `HU-01` a `HU-05`, `RNF-02`, `RNF-04`, `RNF-06`.
- **Relación con otros ADR:** Complementa a `ADR-001` (servicios independientes con base propia) y mantiene `ADR-002` (comunicación REST/HTTP síncrona entre servicios).
