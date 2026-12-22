## Context

Las tareas (`WorkTask`) no guardan usuario: su propiedad llega por el elemento. `IAreaReadRepository.LineageAsync` ya resuelve si un elemento es del usuario y si está archivado, y `HasContentAsync` decide si puede borrarse. Las listas de tareas de un subárbol salen de `GET /api/areas/{id}/tasks?includeDescendants=true`. Motivación en `proposal.md`; comportamiento en las specs.

## Goals / Non-Goals

**Goals:**
- Añadir objetivos sin cambiar la tabla `tasks`, `WorkTask` ni los comandos de tareas.
- Progreso calculado al leer, sin columnas derivadas que mantener.

**Non-Goals:**
- Historial de valores (ver proposal).

## Decisions

### D1. Dos tablas: `goals` y `goal_tasks`

`goals`: `id`, `area_id` (FK con borrado en cascada), `title`, `description`, `target_date` (`date`), `measure` (`tasks` | `value`), `start_value`, `current_value`, `target_value` (`numeric(11,2)`, nulos si es por tareas), `unit`, `achieved_at`, `created_at`. Índice por `area_id`. `goal_tasks`: `goal_id` y `task_id`, clave primaria compuesta, ambas FK en cascada e índice por `task_id`.

- *Tabla de enlace en vez de `tasks.goal_id`:* la tarea no se entera. Mover, borrar, completar y repetir siguen igual, y las reglas de la spec (movida sigue vinculada, borrada deja de contar, la ocurrencia nueva no se vincula) salen solas. Además permite una tarea en varios objetivos sin resolver «a cuál pertenece».
- *Sin `user_id`:* como en las tareas, la propiedad llega por el elemento. El borrado de cuenta llega por la cascada usuario → elementos → objetivos.
- *Un solo tipo con campos nulos, no herencia:* son dos formas de medir y tres columnas.

### D2. Dominio

`Goal` (entidad con `GoalId`) valida título, descripción, valores y unidad, y expone `Create`, `Edit`, `SetValue`, `SetTasks`, `Achieve` y `Reopen`. El porcentaje son dos funciones puras en `GoalProgress` (`FromTasks(done, total)`, `FromValue(start, current, target)`), probadas con casos tabulados. `SetTasks` recibe el conjunto ya comprobado.

### D3. Comprobar las tareas al vincular

De los ids que se añaden (los que no estaban ya vinculados) se consulta cuáles son del usuario y en qué elemento están, y con el `IsInSubtreeAsync` que ya existe se comprueba que cada elemento es el del objetivo o un descendiente. Si falta alguno, se rechaza todo con el mismo error, sea ajeno, inexistente o de otro elemento, para no revelar cuál es el caso. Los ya vinculados no se vuelven a comprobar. Los descendientes archivados también valen: archivar no borra nada.

### D4. API

- `GET /api/areas/{id}/goals` → `{ id, title, description, targetDate, measure, startValue, currentValue, targetValue, unit, progress, tasksDone, tasksTotal, tasks: [{ id, title, status, areaName }], achievedAt }`, en el orden de la spec.
- `POST /api/areas/{id}/goals` → id.
- `PUT /api/goals/{id}` (campos editables) y `PUT /api/goals/{id}/value`.
- El alta y la edición aceptan `taskIds`, el conjunto entero de tareas vinculadas; ausente, no lo cambia. Así el objetivo y sus tareas se guardan juntos o no se guarda nada, sin un endpoint aparte.
- `POST /api/goals/{id}/achieve` y `/reopen`, `DELETE /api/goals/{id}`.
- Errores en español como constantes de `Goal`; ajeno o inexistente → 404.

La lectura va con EF Core en dos consultas (objetivos y tareas vinculadas), sin paginar gracias a los límites; no necesita recorrer el árbol, así que no hace falta SQL a mano. La forma de medir solo viaja en el `POST`.

### D5. Vencido se decide en la web

La API devuelve la fecha; la web la compara con el día local, como ya hace con las tareas. No hace falta la zona horaria del usuario en el servidor.

### D6. Web

- `goal.model.ts`, `GoalService` y `AreaGoalsStore`, proporcionado por la página como `AreaTasksStore`. Tras cada cambio el store recarga la lista del elemento: es una petición pequeña y evita recalcular el progreso en dos sitios.
- El progreso tras cambiar una tarea también se recarga, reaccionando a los cambios de `AreaTasksStore`, y solo si algún objetivo es por tareas.
- `area-goals.component` (sección y tarjetas) y `goal-dialog.component` (alta y edición, con las tareas en un `p-multiselect` con filtro). Las opciones son las tareas del subárbol más las ya vinculadas que no estén en él.
- Los campos nulos no llegan en el JSON: el servicio normaliza `undefined` a `null`, como en `area.service.ts`.

## Risks / Trade-offs

- [Dos pestañas cambian a la vez las tareas vinculadas] → gana la última, porque se sustituye el conjunto; aceptable en un uso personal.
- [Una carrera al crear podría superar los 50 objetivos] → es un límite de cortesía, no de integridad; no se bloquea.
- [Un elemento con solo objetivos deja de poder borrarse] → el mensaje de contenido se actualiza para nombrarlos y sigue sugiriendo archivar.

## Migration Plan

Migración aditiva (dos tablas nuevas) que se aplica con el despliegue del back, antes que el front. Volver atrás es desplegar la versión anterior: las tablas nuevas se quedan sin uso.
