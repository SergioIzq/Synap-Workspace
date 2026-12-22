Seguimiento: SergioIzq/Synap-Workspace#73

## Why

Hay trabajos que se repiten con las mismas tareas: empezar una asignatura, dar de alta a un cliente o preparar un viaje. Hoy el usuario las escribe a mano cada vez, con sus pasos y calculando cada fecha límite. La repetición de tareas no sirve para esto: repite una sola tarea cada cierto tiempo, no un conjunto cuando el usuario lo decide.

## What Changes

- **[BACK]** **Plantilla de tareas**: un nombre y una lista ordenada de tareas, cada una con título, descripción, prioridad, checklist y un plazo opcional en días antes o después de una fecha que se elige al usarla.
- **[BACK]** **Crear tareas desde una plantilla**: en un elemento y a partir de una fecha, se crean todas las tareas de una vez o ninguna.
- **[FRONT]** Página «Plantillas» para crearlas, editarlas, duplicarlas y borrarlas.
- **[FRONT]** Acción «Desde plantilla» en las tareas de un elemento, con la fecha y una vista previa de lo que se va a crear.

## Scope

- Entidad de plantilla, con migración, y su API.
- Creación de tareas a partir de una plantilla.
- Página de plantillas y diálogo de uso en la página de elemento.

## Non-goals

- Crear una plantilla a partir de las tareas que ya tiene un elemento.
- Tareas que se repiten, recordatorios u objetivos dentro de una plantilla.
- Plantillas que creen también elementos hijos o notas.
- Textos variables («{cliente}») en los títulos.
- Usar plantillas desde el asistente o Telegram, compartirlas entre usuarios o traer plantillas de serie.
- Deshacer de una vez las tareas creadas.

## Capabilities

### New Capabilities

- `plantillas-tareas`: la plantilla y sus reglas, la creación de tareas a partir de ella, el aislamiento entre usuarios, la página «Plantillas» y su uso desde un elemento.

### Modified Capabilities

Ninguna: las tareas creadas son tareas normales y cumplen la spec `tareas` sin cambios.

## Impact

- Repos afectados: `back` y `front`.
- **back:** entidad `TaskTemplate`, configuración EF Core y migración con una tabla nueva, comandos y consultas con su controlador. Reutiliza la creación de `WorkTask`.
- **front:** modelo, servicio, store y página de plantillas, diálogo de uso en la página de elemento y acceso desde «Ámbitos».
- Sin dependencias nuevas ni cambios en datos existentes.
