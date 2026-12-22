## Context

`WorkTask.Create` ya valida título, descripción, prioridad, fecha límite y checklist inicial, y `TaskAreas.WritableAsync` comprueba que el elemento es del usuario y no está archivado. La página de elemento carga sus tareas con `AreaTasksStore`, que al crear una tarea recarga también los contadores del árbol. Las áreas ya guardan una lista como `jsonb` (los nombres de nivel).

## Goals / Non-Goals

**Goals:**
- Que las tareas creadas sean tareas normales, con las mismas reglas y sin código paralelo de validación.
- Que usar una plantilla sea una sola operación: todo o nada.

**Non-Goals:**
- Relacionar las tareas con la plantilla de la que salieron (ver proposal).

## Decisions

### D1. Una tabla, con las tareas en `jsonb`

`task_templates`: `id`, `user_id`, `name` (`varchar(100)`), `tasks` (`jsonb`), `created_at` y `updated_at`. Índice por `user_id` y borrado en cascada con el usuario. Cada elemento de `tasks` guarda `title`, `description`, `priority`, `checklist` (textos) y `offsetDays` (entero o nulo). El orden es el de la lista.

La plantilla se lee y se guarda siempre entera, y nada consulta sus tareas por separado.

- *Alternativa descartada, tablas de tareas y pasos de plantilla:* tres tablas, posiciones y sincronización de hijos sin ninguna consulta que lo aproveche.
- *Alternativa descartada, tareas normales marcadas como plantilla:* habría que excluirlas en «Hoy», calendario, contadores, búsqueda, briefing y asistente.

### D2. Validar con la propia tarea

`TaskTemplate` valida cada una de sus tareas construyendo una `WorkTask` con `WorkTask.Create` y descartándola. Así los límites no se duplican, y una plantilla guardada siempre se puede usar. El error se devuelve con el número de tarea delante: «Tarea 3: El título de la tarea no puede estar vacío.»

Los textos se guardan ya recortados, como los deja la tarea.

### D3. API

- `GET /api/task-templates` → las plantillas completas, por nombre. Con 50 como máximo no hace falta un listado resumido ni otra petición para la vista previa.
- `POST /api/task-templates` y `PUT /api/task-templates/{id}` con `{ name, tasks: [{ title, description, priority, checklist, offsetDays }] }`.
- `DELETE /api/task-templates/{id}`.
- `POST /api/task-templates/{id}/apply` con `{ areaId, date }` → `{ created }`, el número de tareas creadas.

`date` es obligatoria y tiene que estar entre 2000 y 2100: evita desbordar el calendario al sumar días y detecta años mal escritos. Todas las tareas se añaden en la misma unidad de trabajo.

Dos ediciones simultáneas de la misma plantilla: gana la última. Pulsar dos veces «Crear» lo evita la web desactivando el botón mientras guarda.

### D4. Plazo como días con signo

Negativo es antes y positivo después. La web lo muestra como un selector («Sin fecha», «El mismo día», «Días antes», «Días después») y un número. Son días naturales: no se saltan fines de semana ni festivos.

### D5. Web

- `TaskTemplateService` y `TaskTemplatesStore` con signals, provisto donde se usa.
- Ruta perezosa `/app/plantillas`. No cuelga de `/app/ambitos/`, donde el segundo tramo es el id de un elemento, ni añade otra entrada a la barra lateral: se llega desde la sección «Ámbitos» y desde el diálogo de uso.
- El editor es un diálogo con la lista de tareas; cada una se despliega para editar descripción, prioridad y pasos. Los pasos se editan en un `textarea`, uno por línea: es lo más rápido para escribir y pegar, sin repetir el editor de pasos de la creación de tareas.
- Reordenar con botones de subir y bajar, que sirven igual con ratón, dedo y teclado. Sin arrastre.
- La vista previa se calcula en la web sumando días a una fecha sin hora, en UTC, para que un cambio de hora no la desplace.
- Usar la plantilla es una acción de `AreaTasksStore`, que al terminar recarga la lista y los contadores (`AreasStore.refreshCounters`), igual que al crear una tarea.

## Risks / Trade-offs

- [Una regla de `WorkTask` se endurece en el futuro y una plantilla antigua deja de ser válida] → Usarla falla entera con el número de la tarea; se corrige editando la plantilla.
- [Usar por error una plantilla de 50 tareas obliga a borrarlas una a una] → La vista previa muestra lo que se va a crear antes de confirmar.
- [Los tests de integración necesitan Docker y el CI no los ejecuta] → La lógica queda en dominio y handlers, con tests unitarios; los de integración se escriben igualmente.

## Migration Plan

La migración `AddTaskTemplates` crea una tabla nueva y no toca datos. El back se despliega antes que el front. Para volver atrás basta con revertir el código; la tabla puede quedarse.
