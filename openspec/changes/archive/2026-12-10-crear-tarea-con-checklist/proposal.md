Seguimiento: SergioIzq/Synap-Workspace#59

## Why

Hoy el formulario rápido de la página de elemento solo admite el título de la tarea. Para dejarla lista con sus pasos, prioridad y fecha límite hay que crearla, abrir su detalle y añadir los pasos de uno en uno, y cada paso es una petición. Crear una tarea completa debería costar un solo gesto. Este change es el primero de tres (le siguen `pantallas-a-pantalla-completa` y `atajos-de-teclado`).

## What Changes

- **[BACK]** Crear una tarea acepta, de forma opcional, la lista de textos de su checklist. La tarea y todos sus ítems se guardan en una sola operación: si un ítem no es válido o hay más de 100, se rechaza todo y no se guarda nada. Los ítems se crean sin marcar y en el orden recibido. La API sigue aceptando las peticiones sin checklist.
- **[FRONT]** El formulario rápido de la página de elemento se amplía al escribir un título: aparecen los pasos de la checklist, la prioridad y la fecha límite, y todo se crea de una vez.
  - En los pasos, Enter añade otro paso debajo.
  - Pegar varias líneas crea un paso por línea.
  - Los pasos vacíos se ignoran.
  - Con solo el título, el formulario sigue funcionando como hoy.

## Scope

- El contrato de creación de tareas del back (comando, petición HTTP y validación de dominio).
- El formulario rápido de creación de la página de elemento, en lista y en tablero, en escritorio y en móvil.

## Non-goals

- El detalle de tarea y la forma de editar su checklist (los cubrirá `pantallas-a-pantalla-completa`).
- Los atajos de teclado globales y el componente de ayuda (`atajos-de-teclado`). Aquí solo se definen las teclas propias del formulario: Enter y pegar.
- Crear ítems ya marcados, o crear tareas desde otras pantallas (asistente, Telegram, calendario).

## Capabilities

### New Capabilities

Ninguna.

### Modified Capabilities

- `tareas`:
  - «Una tarea pertenece a un elemento» admite la checklist inicial al crear una tarea, con validación atómica.
  - Se añade el requisito [FRONT] del formulario de creación ampliado.

## Impact

- Repos afectados: **back** y **front**.
- **back:**
  - `CreateTaskCommand` y su handler (`Synap.Application/Features/Tasks/TaskCommands.cs`).
  - `CreateTaskRequest` (`Synap.Api/Controllers/TasksController.cs`).
  - `WorkTask.Create` (`Synap.Domain/Tasks/WorkTask.cs`).
  - Tests unitarios y de integración.
  - No hay cambios de esquema de base de datos: los ítems ya existen como entidad.
- **front:**
  - `TaskInput` (`core/models/task.model.ts`).
  - `area-tasks.component.ts` (formulario) y `area-tasks.store.ts` (`create`).
- **Compatibilidad:** el campo nuevo es opcional y los clientes actuales (Atajo de iOS, asistente) no cambian.
