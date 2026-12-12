## Context

`Recurrence` (`Synap.Domain/Reminders/Recurrence.cs`) ya modela daily, `weekly:<0-6>` y `monthly:<1-28>`. Se guarda como `varchar(20)` y calcula `NextAfter(DateTime, timezone)` para instantes. `WorkTask.DueDate` es `DateOnly`. `WorkTask.Edit` y `ChangeStatus` devuelven si la tarea acaba de pasar a «hecha»; los handlers usan ese valor para cancelar recordatorios.

## Goals / Non-Goals

**Goals:**
- Reutilizar `Recurrence` tal cual, sin un segundo vocabulario.
- Que la creación de la siguiente ocurrencia sea atómica con el cambio de estado.

**Non-Goals:**
- Mover `Recurrence` a `Common`. Se puede hacer después; ahora solo se referencia desde `Tasks`.

## Decisions

### D1. Ocurrencia nueva en lugar de reiniciar la misma tarea

Al completar, se crea otra `WorkTask` y la completada queda como historial, con `CompletedAt` y sin repetición.

Alternativa descartada: reiniciar la misma tarea con la nueva fecha. Se perdería el historial de cuándo se hizo cada vez, y «Hoy» no podría mostrar «hecha hoy».

### D2. Cálculo de la fecha: `Recurrence.NextOnOrAfter(DateOnly after, DateOnly today)`

El cálculo es la primera fecha posterior a `after` según la regla; si cae antes de `today`, se avanza hasta la primera que no sea anterior a `today`. Es aritmética pura de fechas, sin zona horaria: la zona solo sirve para que el handler calcule `today` con `UserClock`. Se añade junto a `NextAfter` y se prueba de forma aislada.

### D3. La creación vive en el dominio: `WorkTask.CompleteRecurring` devuelve la siguiente

`Edit` y `ChangeStatus` pasan a devolver un resultado con `JustCompleted` y `Next: WorkTask?`. El handler añade `Next` al repositorio en la misma unidad de trabajo. Como la completada pierde la repetición, reabrirla y completarla otra vez no genera otra ocurrencia: se cumple «Reabrir no duplica» sin estado extra.

### D4. API

- `CreateTaskRequest` y `UpdateTaskRequest` ganan `recurrence: string?` («daily», «weekly:0»…).
- `TaskSummary` y `TaskDetail` devuelven `recurrence`.
- `PATCH /status` devuelve, además de la tarea, `nextOccurrence` (id y fecha) cuando se creó una, para que el front avise sin otra petición.

### D5. Front

El selector se construye como componente compartido `recurrence-picker` en `shared/components`, extrayéndolo del de recordatorios si su forma encaja. Si no encaja, se crea nuevo y se deja anotado. El texto en palabras («Cada lunes») se genera en el front con la misma tabla que `ReminderMessage` usa en el back.

## Risks / Trade-offs

- [Una tarea diaria olvidada durante meses no genera atrasadas en masa] → Es intencionado (escenario «Completada con retraso»): solo existe una ocurrencia.
- [Copiar una checklist de 100 ítems en cada ocurrencia] → Coste despreciable; se respeta `MaxChecklistItems`.

## Migration Plan

Migración EF aditiva (`recurrence` nullable). Rollback: quitar la columna; las tareas existentes no la usan.
