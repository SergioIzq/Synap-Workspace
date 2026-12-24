Seguimiento: SergioIzq/Synap-Workspace#135

## Why

Al crear una tarea ya se sabe cuándo vence y cuánto dura, pero reservarle tiempo exige abrirla después y buscar un hueco a mano. Synap propone siempre la siguiente media hora, esté libre o no, y si coincide con otra actividad solo avisa.

## What Changes

- **[BACK]** **Buscar el primer hueco libre** para una duración, desde un momento dado y a lo largo de varios días, dentro del horario del usuario. Dice si el hueco llega después de la fecha límite.
- **[BACK]** «Planificar mi día» deja fuera las tareas que ya tienen un rato reservado otro día antes de vencer.
- **[FRONT]** Al crear una tarea con fecha límite y duración, la opción **«Planificar al crear»** propone ese hueco, y se reserva con un clic.
- **[FRONT]** Si la hora elegida **coincide con otra actividad**, el diálogo dice cuál y a qué hora, y deja reservar igualmente o **mover la tarea a cuando termine**.
- **[FRONT]** Si no hay hueco antes de la fecha límite, lo dice y no elige otro por el usuario.
- **[FRONT]** «Crear › Tarea» permite indicar también la fecha límite y la prioridad.

## Scope

- Los dos formularios web de creación de tareas.
- El diálogo de reservar y mover, también desde el detalle de la tarea y «Calendario».
- El horario y la pausa de «Planificar», más una opción para incluir fines de semana.

## Non-goals

- Reservar sin que el usuario confirme la hora.
- Que la prioridad cambie el hueco propuesto.
- Mover o quitar otras actividades para hacer sitio.
- Partir una tarea en varios ratos.
- Planificar las siguientes ocurrencias de una tarea que se repite, o las tareas de una plantilla.
- Ofrecerlo desde el asistente, Telegram o al convertir una nota en tarea.
- Cambiar lo que pasa al arrastrar un bloque en «Calendario».

## Capabilities

### New Capabilities

Ninguna.

### Modified Capabilities

- `planificacion-del-dia`: buscar el primer hueco para una duración, y qué tareas ya reservadas quedan fuera del plan.
- `bloques-de-tiempo`: hora propuesta al reservar, qué hacer cuando coincide y cuando no hay hueco a tiempo.
- `tareas`: ofrecer la planificación al crear.
- `web-experience`: fecha límite y prioridad en «Crear › Tarea».

## Impact

- Repos afectados: `back` y `front`.
- **back:** una consulta nueva de solo lectura y un cambio en la del plan. Sin migración.
- **front:** los dos formularios de creación, el diálogo de reserva y el horario de «Planificar», que pasa a compartirse.
- La reserva usa la API de bloques que ya existe. El back se despliega antes que el front. Sin dependencias nuevas.
