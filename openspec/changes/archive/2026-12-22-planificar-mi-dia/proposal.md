Seguimiento: SergioIzq/Synap-Workspace#101

## Why

«Hoy» dice qué hay pendiente, pero no si cabe en el día ni cuándo hacerlo. Reservar tiempo exige abrir cada tarea, buscar un hueco y elegir la hora a mano, así que casi nunca se hace para todo el día.

## What Changes

- **[BACK]** **Duración estimada** opcional en las tareas.
- **[BACK]** **Propuesta de plan** para hoy o mañana: encaja las tareas pendientes en los huecos libres del calendario, por urgencia y prioridad, dentro del horario que elige el usuario. Es un cálculo con reglas fijas: sin IA, sin clave de Groq y sin gasto de tokens.
- **[FRONT]** Página «Planificar», a la que se llega desde «Hoy»: muestra el plan junto a los eventos, dice qué no cabe y permite cambiar horas, duraciones y calendario, o quitar tareas.
- **[FRONT]** **Aceptar el plan** reserva los bloques de tiempo en el calendario. Hasta entonces no se escribe nada.
- **[FRONT]** La duración estimada se elige al crear y al editar una tarea, y el diálogo «Reservar tiempo» la propone.

## Scope

- Campo de duración en tareas, con migración.
- Cálculo y consulta del plan de un día.
- Página de planificación y reserva de sus bloques con lo que ya existe en `bloques-de-tiempo`.

## Non-goals

- Usar IA para ordenar tareas o estimar duraciones.
- Planificar solo, sin que el usuario lo pida, o replanificar cuando cambia el calendario.
- Planificar más allá de mañana o una semana entera.
- Partir una tarea en varios bloques.
- Añadir al plan tareas que no son candidatas, hábitos o recordatorios.
- Guardar planes o comparar el tiempo estimado con el real.
- Duración en las plantillas de tareas, o pedir el plan desde el asistente, Telegram o el briefing.

## Capabilities

### New Capabilities

- `planificacion-del-dia`: qué tareas entran en el plan de un día, cómo se colocan en los huecos, qué se dice de las que no caben, y la página para ajustarlo y aceptarlo.

### Modified Capabilities

- `tareas`: una tarea puede tener una duración estimada, que se conserva al repetirse.
- `bloques-de-tiempo`: el diálogo de reservar propone la duración estimada de la tarea.

## Impact

- Repos afectados: `back` y `front`.
- **back:** columna nueva en `tasks` con migración, contratos de tareas, y una consulta nueva de plan que lee tareas y la copia del calendario.
- **front:** formulario y detalle de tarea, diálogo de reservar, página nueva y acceso desde «Hoy».
- La reserva usa la API de bloques que ya existe. El back se despliega antes que el front. Sin dependencias nuevas.
