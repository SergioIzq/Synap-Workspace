Seguimiento: SergioIzq/Synap-Workspace#67

## Why

Muchas tareas personales se repiten: pagar el alquiler, regar las plantas, el informe semanal. Hoy solo se repiten los recordatorios, así que una tarea periódica hay que crearla a mano cada vez o fingirla con un recordatorio que no tiene checklist ni estado. Es el hueco más evidente del modelo de tareas.

## What Changes

- **[BACK]** Una tarea con fecha límite puede tener una repetición: diaria, semanal (un día de la semana) o mensual (un día del 1 al 28). Es el mismo vocabulario que los recordatorios.
- **[BACK]** Al completar una tarea que se repite, se crea en el mismo elemento la siguiente ocurrencia con:
  - el mismo título, descripción, prioridad y repetición;
  - la checklist con los mismos textos, sin marcar;
  - la siguiente fecha que cae en hoy o después.

  La tarea completada queda como historial, sin repetición.
- **[BACK]** Quitar la fecha límite quita la repetición. Quitar la repetición deja la tarea como tarea normal.
- **[FRONT]** El formulario de creación y el detalle de la tarea permiten elegir la repetición. Las tareas que se repiten muestran un icono y su regla.

## Scope

- Modelo, comandos y API de tareas.
- Formulario de creación rápida y detalle de tarea en la web.

## Non-goals

- Reglas complejas: cada N días, varios días por semana, «el último viernes».
- Copiar los recordatorios de una ocurrencia a la siguiente.
- Crear tareas recurrentes desde el asistente o desde Telegram.
- Generar ocurrencias por adelantado: solo existe la siguiente.

## Capabilities

### New Capabilities

Ninguna.

### Modified Capabilities

- `tareas`: se añaden la repetición de una tarea, la siguiente ocurrencia al completarla y su representación en la web.

## Impact

- Repos afectados: **back** y **front**.
- **back:**
  - `WorkTask` (campo `Recurrence?`), con migración EF (columna `varchar(20)` nullable).
  - `TaskCommands` (crear, editar y cambiar estado), `TasksController` y DTOs.
  - `Recurrence` gana el cálculo por fecha (`NextOnOrAfter(DateOnly)`).
- **front:**
  - `task.model.ts`, `task-quick-create.component.ts`, `task-detail.page.ts`.
  - El selector de repetición se comparte con recordatorios si es reutilizable.
