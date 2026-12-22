Seguimiento: SergioIzq/Synap-Workspace#106

## Why

El asistente conoce las notas, el calendario y el diario, pero no las tareas ni los ámbitos. No puede responder «¿qué tengo pendiente de Montrel?», apuntar una tarea ni decir cómo repartir el día, aunque Synap ya tiene todo eso. Quien le pide una tarea acaba con una nota o un recordatorio.

## What Changes

- **[BACK]** El asistente **consulta las tareas** del usuario por periodo, ámbito o elemento y palabras del título, con las vencidas señaladas.
- **[BACK]** El asistente **crea una tarea** cuando el usuario lo pide, en un elemento suyo, con fecha límite, prioridad, duración estimada y pasos opcionales.
- **[BACK]** El asistente **propone el plan de hoy o mañana** con el cálculo de reglas fijas de «Planificar». No reserva nada.
- **[FRONT]** La respuesta muestra esas acciones: la tarea creada enlaza a su detalle, y el plan, a la página «Planificar», donde se ajusta y se acepta.

## Scope

- Tres herramientas nuevas en la conversación global, con los mismos permisos y validaciones que la web.
- Explicar qué no puede hacer con las tareas y dónde hacerlo, también en conversaciones acotadas y con modelos sin acciones.

## Non-goals

- Completar, editar, mover o borrar tareas, ni marcar pasos.
- Reservar bloques de tiempo o aceptar el plan desde el asistente.
- Hábitos, objetivos, plantillas y tareas que se repiten.
- Crear ámbitos o elementos.
- Usar estas acciones desde Telegram o el briefing.

## Capabilities

### New Capabilities

Ninguna.

### Modified Capabilities

- `ai-assistant`: consultar y crear tareas, proponer el plan del día y mostrar esas acciones en la respuesta.
- `planificacion-del-dia`: la página «Planificar» se puede abrir en un día y un ámbito desde un enlace.

## Impact

- Repos afectados: `back` y `front`.
- **back:** herramientas, instrucciones y acciones del asistente. Reutiliza la creación de tareas y la consulta del plan. Consulta de tareas nueva, sin migración.
- **front:** tres tipos de acción nuevos en la conversación.
- Depende de `optimizar-asistente`: su comprobación debe reconocer la tarea creada, y cada herramienta añade tokens a cada petición.
- El front se despliega antes o a la vez que el back, para que no reciba acciones que no conoce. Sin dependencias nuevas.
