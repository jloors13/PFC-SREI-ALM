# SREI — Diseño de arquitectura de microservicios

Taller FORM-TL-02 del Proyecto Fin de Curso de Aplicaciones
Distribuidas, Universidad Técnica Estatal de Quevedo.

## Equipo ALM

- Washington Germán Apunte Pazmiño.
- Jordan Josue Loor Suárez.
- César Abrahan Macías Vásquez.

Docente: Gleiston Cicerón Guerrero Ulloa, PhD.

## Propósito del taller

Este trabajo desarrolla el diseño de los componentes internos
del SREI. Incluye las responsabilidades de los servicios,
sus datos propios, los canales de comunicación y las decisiones
que servirán de base para las siguientes entregas del proyecto.

La arquitectura contempla servicio-eventos, servicio-consulta
y servicio-usuarios, cada uno con su propia base de datos.
Los clientes web y móvil accederán mediante un API Gateway.

El contenido corresponde a un diseño en elaboración.
Las funciones propuestas no se presentan como implementadas
ni como verificadas mediante pruebas.

## Base de la entrega 1

El punto de partida es el trabajo disponible en:

[Repositorio de la entrega 1](https://github.com/SteffannyLoorSuarez1/TA-PFC-E1-Proyecto-Fin-de-Curso)

Versión tomada como referencia:
`88526852a3364680c0724476269b2d16beca4d78`.

Los autores de esa entrega son Washington Germán Apunte Pazmiño,
Jordan Josue Loor Suárez y Steffanny del Rocío Loor Suárez.

De esa base se toman los requisitos, los diagramas C4 de contexto
y contenedores y los ADR-001 y ADR-002.
Los archivos importados conservarán su procedencia y los cambios
posteriores se identificarán en el historial de Git.

## Organización del trabajo

- Washington: servicio-consulta, vista general e integración
  de diagramas y documento LaTeX.
- Jordan: servicio-eventos, README, revisión de cobertura
  y comprobación de compilación.
- César: servicio-usuarios, API Gateway y ADR del Gateway.

Cada integrante trabaja en su rama y registra sus propios commits.
La versión integrada se incorporará a `main` mediante pull requests.

## Ubicación prevista de los entregables

- `docs/diagramas/`: diagramas editables en draw.io
  y sus exportaciones.
- `docs/taller/servicios-*.tex`: filas de la tabla de servicios.
- `docs/taller/justificacion-*.tex`: explicación de las decisiones.
- `docs/taller/retro-*.tex`: observaciones reales de la revisión.
- `docs/taller/form-tl-02.tex`: documento principal del taller.
- `docs/taller/form-tl-02.pdf`: documento compilado.
- `docs/adr/`: registros de decisiones de arquitectura.
- `evidencias/diseno/bosquejo-form-tl-02.jpg`: fotografía
  del bosquejo inicial con fecha visible.

Estas rutas describen la organización acordada.
Los entregables pendientes se añadirán durante la integración.

## Compilación del documento

El archivo principal previsto es `docs/taller/form-tl-02.tex`.
Los archivos individuales de servicios, justificación
y retroalimentación son fragmentos y no se compilan por separado.

Cuando el documento principal esté integrado, se compilará
con una distribución LaTeX, como MiKTeX o TeX Live.
Desde la raíz del repositorio:

```powershell
cd docs/taller
pdflatex -interaction=nonstopmode -halt-on-error form-tl-02.tex
pdflatex -interaction=nonstopmode -halt-on-error form-tl-02.tex
```

La compilación y las dependencias se comprobarán desde una copia
limpia antes del cierre. Estas instrucciones se actualizarán
si el documento final requiere pasos adicionales.

## Revisión y cierre

Antes de cerrar la entrega comprobaremos que cada servicio
tenga una responsabilidad definida y una base exclusiva,
que los canales indiquen tecnología y sincronía y que los
requisitos incluidos tengan un servicio responsable.

La revisión del diseño con el docente no se realizó antes
del cierre de esta entrega, porque la siguiente clase
se realizará después de esa fecha. Por este motivo,
la tabla de retroalimentación explica la situación
y no contiene observaciones docentes.

Las comprobaciones internas del equipo se presentan por separado
y no se atribuyen al docente.
