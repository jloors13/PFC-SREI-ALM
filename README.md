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

El contenido corresponde al diseño del taller.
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
Los cambios se integran en `main` mediante pull requests.

## Entregables del repositorio

- `docs/diagramas/c4-componentes.drawio`: diagrama unido editable.
- `docs/diagramas/c4-componentes.pdf`: exportación de cuatro páginas
  (General, Consulta, Eventos y Usuarios/Gateway).
- `docs/diagramas/c4-componentes-eventos.drawio` y su `.drawio.png`:
  diagrama individual de eventos y exportación.
- `docs/diagramas/c4-contenedores.drawio` y `.pdf`: C4 nivel 2.
- `docs/diagramas/c4-contexto.drawio` y `.pdf`: C4 nivel 1.
- `docs/taller/form-tl-02.tex`: documento principal LaTeX.
- `docs/taller/form-tl-02.pdf`: PDF del taller almacenado en el repositorio.
- `docs/taller/servicios-*.tex` y `justificacion-*.tex`: tablas y decisiones.
- `docs/taller/cobertura-jordan.tex`: revisión de cobertura de Jordan.
- `docs/taller/retro-*.tex`: registro del estado real de la revisión docente.
- `docs/taller/declaracion-jordan.tex`: declaración de IA de Jordan.
- `docs/adr/`: ADR-001, ADR-002 y ADR-003.
- `evidencias/diseno/bosquejo-form-tl-02.jpg`: foto del bosquejo inicial.

El archivo `form-tl-02.tex` determina qué fragmentos aparecen
en el PDF. La presencia de un fragmento en la carpeta no implica
que esté incorporado en el documento principal.

## Compilación del documento

Se necesita una distribución LaTeX con `pdflatex`, como MiKTeX
o TeX Live, y los paquetes indicados en el preámbulo. El documento
usa las imágenes y los PDF de las rutas relativas del repositorio;
se debe conservar esa estructura.

Desde una copia nueva del repositorio, ejecutar en su raíz:

```powershell
cd docs/taller
pdflatex -interaction=nonstopmode -halt-on-error form-tl-02.tex
pdflatex -interaction=nonstopmode -halt-on-error form-tl-02.tex
```

El resultado se genera en `docs/taller/form-tl-02.pdf`.
No se requiere Biber para este documento. Los fragmentos individuales
no se compilan por separado. Los archivos `.aux`, `.log`, `.out`
y `.synctex.gz` son auxiliares y no forman parte de los entregables.

La comprobación local de estos comandos se realizó con dos pasadas
de `pdflatex`, sobre una copia de `main` sin auxiliares y con los
ajustes individuales de Jordan. Ambas pasadas terminaron sin errores.
Es una comprobación de compilación; no equivale a aprobar el contenido
de los demás integrantes ni a validar funcionalmente los servicios.
Cada versión del PDF corresponde al conjunto de fuentes utilizado
en su compilación.

## Revisión y cierre

La revisión interna examina la responsabilidad y la base exclusiva
de cada servicio, la tecnología y sincronía de los canales y la
asignación de los requisitos. Los resultados y límites de esta revisión
se documentan en los archivos de cobertura y justificación.

La revisión del diseño con el docente no se realizó antes
del cierre de esta entrega, porque la siguiente clase
se realizará después de esa fecha. Por este motivo,
la tabla de retroalimentación explica la situación
y no contiene observaciones docentes.

Las comprobaciones internas del equipo se presentan por separado
y no se atribuyen al docente.
