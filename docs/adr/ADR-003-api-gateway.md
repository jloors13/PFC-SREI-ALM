# ADR-003: Adopción de API Gateway como punto único de entrada para clientes web y móvil

**Estado:** Aceptado

**Fecha:** 28 de noviembre de 2026

**Proyecto:** SREI — Sistema de Registro de Eventos Interculturales

**Responsable:** César Macías (Desarrollo y Seguridad)

---

## 1. Contexto

En la primera entrega (E1), el diseño inicial contemplaba que la aplicación web (Angular 21) interactuara de forma directa con cada uno de los microservicios del sistema mediante enlaces dedicados: `INT-04` (hacia `servicio-eventos`), `INT-05` (hacia `servicio-consulta`) e `INT-06` (hacia `servicio-usuarios`). 

Para la segunda etapa (FORM-TL-02 y E2), el sistema incorpora además un cliente móvil para estudiantes y asistentes. Mantener el esquema de conexión directa desde múltiples clientes hacia cada microservicio presenta varios inconvenientes técnicos:
1. **Acoplamiento de clientes a la topología interna:** Cualquier cambio en la granularidad de los servicios, reorganización de puertos o refactorización de rutas internas obliga a actualizar y redistribuir los clientes web y móviles.
2. **Duplicación de validación de seguridad:** Cada microservicio tendría que exponerse directamente a redes públicas, gestionar individualmente certificados SSL/TLS, validar tokens JWT y aplicar políticas de control de acceso.
3. **Falta de protección contra sobrecarga o abuso:** No existe un punto unificado para controlar la tasa de peticiones (*rate limiting*) por cliente o por IP, lo que deja expuestos a los servicios de negocio a saturaciones accidentales o intencionadas.

Por lo tanto, se requiere definir el mecanismo para gestionar el tráfico de entrada desde las aplicaciones clientes hacia la arquitectura interna de microservicios.

---

## 2. Alternativas consideradas

### Alternativa 1: Acceso directo desde los clientes a cada microservicio (como en E1)
Cada cliente (Angular y app móvil) conoce las URLs y puertos de `servicio-eventos` (8080), `servicio-consulta` (8081) y `servicio-usuarios` (8082).
- **Ventajas:**
  - No introduce componentes intermedios adicionales en la infraestructura ni latencia añadida por saltos de red.
- **Desventajas:**
  - Expone todos los microservicios a la red externa.
  - Obliga a implementar control de CORS, rate limiting y validación perimetral en cada servicio de forma repetida.
  - La aplicación móvil requeriría actualizarse en las tiendas ante cualquier cambio de endpoint o reorganización de servicios.
- **Resultado:** Descartada.

### Alternativa 2: API Gateway único (Spring Cloud Gateway)
Se incorpora un único punto de entrada perimetral basado en Spring Cloud Gateway (puerto 8000) que centraliza el enrutamiento hacia los microservicios, la verificación preliminar de autenticación (JWT) y la limitación de tasa de solicitudes (*rate limiting*).
- **Ventajas:**
  - Encapsula la arquitectura interna; los clientes solo conocen un dominio y puerto base único (`/api/**`).
  - Centraliza el control de peticiones maliciosas o excesivas antes de que alcancen a los servicios de negocio.
  - Simplifica el manejo de CORS y cabeceras de seguridad para Angular y la aplicación móvil.
  - Se integra de forma nativa con el ecosistema Spring Boot y Java 21 que ya utiliza el proyecto.
- **Desventajas:**
  - Se convierte en un punto único de fallo (*Single Point of Failure*, SPOF) si no se prevén mecanismos de resiliencia y alta disponibilidad.
  - Introduce una pequeña sobrecarga de latencia en cada solicitud al actuar como proxy inverso.
- **Resultado:** Elegida.

### Alternativa 3: Backend for Frontend (BFF) diferenciado para Web y Móvil
Crear dos gateways separados: uno adaptado para la web en Angular y otro optimizado para la aplicación móvil.
- **Ventajas:**
  - Permite formatear y agregar payloads específicamente según las capacidades de pantalla y ancho de banda de cada cliente.
- **Desventajas:**
  - Complejidad innecesaria para la escala y alcance actual del SREI, obligando a mantener dos puertas de enlace y duplicar tareas de despliegue en esta fase.
- **Resultado:** Descartada por sobreingeniería para el estado actual del proyecto.

---

## 3. Decisión

Se adopta la **Alternativa 2: API Gateway único** como puerta de enlace perimetral del SREI.

El API Gateway asume tres responsabilidades exclusivas:
1. **Enrutamiento perimetral:** Recibe todo el tráfico de los clientes web y móvil bajo una única entrada base (`/api/**`) y lo reenvía al microservicio correspondiente:
   - `/api/eventos/**` $\rightarrow$ `servicio-eventos` (puerto 8080).
   - `/api/consultas/**` y `/api/inscripciones/**` $\rightarrow$ `servicio-consulta` (puerto 8081).
   - `/api/usuarios/**` y `/api/auth/**` $\rightarrow$ `servicio-usuarios` (puerto 8082).
2. **Validación de autenticación perimetral:**
   - La **emisión** de credenciales y generación del token JWT es responsabilidad exclusiva de `servicio-usuarios` tras recibir las credenciales en `/api/auth/login`.
   - El **Gateway valida** la firma, integridad y vigencia del JWT en cada petición entrante dirigida a rutas protegidas. Si el token es inválido o expiró, rechaza la solicitud de inmediato con código `HTTP 401 Unauthorized`, evitando que tráfico ilegítimo consuma hilos y recursos en los servicios de negocio.
3. **Limitación de solicitudes (*Rate Limiting*):** Implementa un filtro de cuota de peticiones por IP y usuario autenticado (mediante algoritmo token bucket / Redis o en memoria local para pruebas) con el objetivo de prevenir ataques de denegación de servicio (DoS) y proteger la disponibilidad del sistema.

Con esta decisión, los enlaces originales `INT-04`, `INT-05` e `INT-06` quedan sustituidos y reestructurados en el flujo:
$$\text{Clientes (Web / Móvil)} \xrightarrow{\text{HTTPS/REST}} \text{API Gateway} \xrightarrow{\text{HTTP/REST (Red interna)}} \text{Microservicios}$$

---

## 4. Consecuencias

### Positivas
- Los clientes web y móvil se comunican con una sola dirección base, sin acoplarse a los puertos internos ni a la estructura física de los contenedores.
- Se aísla la red interna de los microservicios; únicamente el API Gateway expone puertos hacia el exterior.
- La gestión de CORS y certificados TLS se concentra en un solo componente perimetral.
- Se reduce la carga de trabajo de los microservicios de negocio al delegar el filtrado de tokens mal formados y el control de tráfico abusivo.

### Negativas y Mitigaciones
- **Riesgo de punto único de falla (SPOF):** Si el Gateway cae, ningún cliente puede interactuar con el sistema.
  - *Mitigación:* En entornos de producción se desplegará en réplicas detrás de un balanceador de carga. Para contingencias locales, el Gateway cuenta con health checks (`/actuator/health`) para reinicio automático de contenedor.
- **Riesgo de usuarios desactivados con token aún válido:** Debido a que JWT es un mecanismo desacoplado y sin estado (*stateless*), si un usuario es desactivado en `servicio-usuarios`, su token mantendría acceso hasta expirar.
  - *Mitigación:* Se define un tiempo de vida corto para los tokens de acceso (ej. 15 a 30 minutos). Adicionalmente, las operaciones críticas de negocio consultan sincrónicamente el estado de cuenta mediante `INT-02` (`servicio-consulta` $\rightarrow$ `servicio-usuarios`) o el Gateway consulta una lista de revocación en caché para eventos de revocación explícita.
- **Latencia adicional:** Cada petición realiza un salto de red adicional a través del proxy.
  - *Mitigación:* El procesamiento reactivo y no bloqueante de Spring Cloud Gateway minimiza la sobrecarga a tiempos menores a 5 ms en pruebas de red local.

---

## 5. Referencias y Trazabilidad

- **Requisitos cubiertos:**
  - `SyRS-003` (Control de acceso y asignación de usuarios administrativos).
  - `SyRS-010` (Registro y acceso de usuarios internos y externos).
  - `SECRS-002` (Integridad y seguridad de datos personales y credenciales).
  - `RNF-04` (Seguridad perimetral, confidencialidad y control de acceso).
  - `RNF-02` (Tolerancia a fallos y respuestas uniformes ante indisponibilidad).
- **Relación con otros ADRs:**
  - Complementa a `ADR-001` (Estilo de arquitectura distribuida en microservicios independientes).
  - Respeta los principios de `ADR-002` (Comunicación REST síncrona en la capa de interacción de servicios).
