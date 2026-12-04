Seguimiento: SergioIzq/Synap-Workspace#20

## Why

Synap captura bien, pero no organiza: las notas viven en una lista plana con etiquetas y un estado, sin lugar para el trabajo (clientes y proyectos de Montrel) ni para la universidad (años, cuatrimestres, asignaturas), y sin tareas con pasos concretos. Este change pone la base sobre la que irán `vista-hoy` y `captura-por-telegram`.

## What Changes

- **Ámbitos como árbol libre.** Un ámbito (p. ej. «Montrel», «Universidad») es un elemento raíz que contiene elementos anidados a cualquier profundidad. Cada ámbito define opcionalmente los nombres de sus niveles (Cliente → Proyecto; Año → Cuatrimestre → Asignatura) para sugerir el tipo al crear un hijo, sin obligar. Cada elemento tiene nombre, tipo opcional, color e icono; se puede renombrar, mover, archivar y restaurar, y los hermanos se ordenan a mano.
- **Tareas, entidad nueva distinta de las notas.** Una tarea pertenece a un elemento y tiene título, descripción, estado (por hacer / en curso / hecha), fecha límite opcional, prioridad y una checklist de ítems marcables y ordenables con progreso (3/5).
- **Recordatorios ligados a tareas.** Un recordatorio puede ligarse a una tarea igual que hoy a una nota; se entrega por Telegram con los mismos botones y un enlace a la tarea.
- **Notas en un elemento.** Una nota puede colgarse opcionalmente de un elemento.
- **Vistas web.** Sección «Ámbitos» con árbol desplegable (maestro-detalle en escritorio: árbol a la izquierda y elemento seleccionado a la derecha) con contador de tareas pendientes por elemento; página de elemento con sus hijos como tarjetas con progreso, sus tareas (lista o tablero por estado) y sus notas.
- **Tareas en el calendario.** La vista «Calendario» muestra las tareas con fecha límite como elementos de día completo con el color de su elemento, de solo lectura y enlazadas a su detalle, con un interruptor «Mostrar tareas».

## Capabilities

### New Capabilities
- `ambitos`: árbol de ámbitos y elementos del usuario, niveles sugeridos, archivo, contadores y su navegación en la web.
- `tareas`: tareas de un elemento con estado, fecha límite, prioridad y checklist, y su gestión en la web (lista y tablero) y en la vista Calendario.

### Modified Capabilities
- `reminders`: un recordatorio puede ligarse a una tarea; el mensaje entregado enlaza a ella; borrar o completar la tarea afecta a sus recordatorios.
- `knowledge-vault`: una nota puede pertenecer opcionalmente a un elemento y filtrarse por él.
- `web-experience`: la navegación incluye «Ámbitos» y las confirmaciones de borrado cubren elementos y tareas.

## Scope

- Repos afectados: `back` y `front`.
- Todo es propiedad de un único usuario y nunca cruza usuarios; borrar un usuario borra sus ámbitos y tareas.

## Non-goals

- Vista «Hoy»/«Próximo», briefing con tareas y ligar calendarios a ámbitos (change `vista-hoy`).
- Crear tareas o notas escribiendo al bot de Telegram (change `captura-por-telegram`).
- Migrar los estados de nota existentes a tareas: el estado de nota se mantiene tal cual.
- Voz, compartir ámbitos con otros usuarios, tareas recurrentes, subtareas anidadas (más allá de la checklist).
- Mostrar recordatorios en la vista Calendario o filtrarla por ámbito (esto último llega con `vista-hoy`).
- Que el asistente de IA lea o cree tareas o elementos; las tareas no se indexan para búsqueda semántica.

## Impact

- `back`: tablas nuevas y columnas opcionales en recordatorios y notas (migración EF Core aditiva), endpoints REST (incluido el listado de tareas por fecha límite) y mensaje de recordatorio.
- `front`: feature nueva con signal store, sección «Ámbitos» maestro-detalle y cambios en notas, recordatorios y la vista Calendario (`features/calendar`). Sin dependencias externas nuevas.
