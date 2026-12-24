## Context

Motivación en `proposal.md`. Ya existen las piezas: `DayPlanner.Place` busca el primer hueco de un día, `ICalendarReader` lee la copia del calendario, `POST /api/tasks/{id}/blocks` reserva sin duplicar y `TimeBlockDialogComponent` avisa de coincidencias. `GET /api/plan` solo admite hoy o mañana y elige él las tareas, así que no sirve para una tarea concreta.

## Goals / Non-Goals

**Goals:**
- Una sola regla para buscar hueco, la misma en el plan del día y al crear una tarea.
- Ningún camino nuevo de escritura en el calendario.

**Non-Goals:**
- Que el servidor impida reservar encima de otra actividad: sigue siendo decisión del usuario.

## Decisions

### D1. Una consulta de hueco que no necesita la tarea
`GET /api/plan/slot?minutes=&from=&to=&breakFrom=&breakTo=&weekends=&timezone=&dueDate=&after=&ignoreEventId=` devuelve `{ slot: { startUtc, endUtc, afterDueDate } | null, calendar }`.

- `after` es el momento desde el que se busca; sin él, o si ya ha pasado, es ahora. «Mover a cuando termine» es la misma consulta con `after` = fin de la actividad.
- `ignoreEventId` descarta el propio bloque cuando se está moviendo.
- El horario, la pausa y la zona se validan igual que en `GET /api/plan`.

Una sola respuesta cubre los dos casos: el primer hueco es el mejor a tiempo o, si `afterDueDate` es cierto, es que antes no había ninguno.

*Alternativa:* calcularlo en la web con `GET /api/calendar/events`. Duplicaría la regla de los huecos y la zona horaria, que `planificar-mi-dia` D3 dejó en el back a propósito.

### D2. Día a día con `DayPlanner`
Para cada día del horizonte se llama a `DayPlanner.Place` con una sola duración, y se para en el primer resultado. Una tarea no cruza de un día a otro. El horizonte son 60 días desde hoy: cubre cualquier uso razonable sin leer el año entero.

Los eventos se leen por semanas con el tope de 500 del plan, y solo la semana siguiente si en la anterior no hubo hueco. Con un único tope para los 60 días se perderían los eventos del final y se propondría una hora ocupada.

Mover a cuando termine usa el mismo recorrido, así que si el nuevo hueco también está ocupado, sigue hasta el siguiente libre.

### D3. La prioridad no interviene
El hueco es el primero libre. Siempre hay prioridad, «media» por defecto, así que lo que activa la oferta es tener fecha límite y duración.

*Alternativas:* acercar las de prioridad baja a su fecha límite las deja para el último momento; desplazar otras tareas cambia eventos que el usuario no ha pedido tocar.

### D4. Primero la tarea, después la reserva
La tarea se crea con la petición de siempre y luego se abre `TimeBlockDialogComponent` con el hueco propuesto. El bloque necesita el id de la tarea y CalDAV no tiene transacciones: si la reserva falla, la tarea ya está a salvo y el diálogo permite reintentar con el mismo identificador.

*Alternativa:* reservar en `POST /api/tasks`. Una petición con dos resultados posibles, y la creación esperaría al servidor de calendario.

### D5. Un único diálogo
Las opciones de coincidencia viven en `TimeBlockDialogComponent`, así que valen también para «Reservar tiempo» y «Mover». El diálogo recibe además la fecha límite de la tarea.

- **Mover a cuando termine** cambia la hora del formulario, no reserva. Al calcular la coincidencia se pide ya el hueco siguiente, para que el botón diga la hora real.
- **Al pulsar «Reservar»** se vuelve a consultar el rato. Si aparece una coincidencia que no se había mostrado, se enseña y no se reserva. Si la consulta falla, se reserva como hasta ahora.
- **Si falla la búsqueda de hueco**, se propone la siguiente media hora, como hoy.
- Solo vale la respuesta de la última consulta, y una propuesta que llega tarde no pisa lo que el usuario ya haya cambiado.

### D6. Horario compartido en el dispositivo
`readHours`, `saveHours` y `hoursError` salen de `plan.store.ts` a un fichero común, con la misma clave `plan_hours`. «Incluir fines de semana» y «Planificar al crear» se guardan aparte en `localStorage`. La página «Planificar» no usa la de fines de semana: ahí el usuario ya elige el día.

### D7. Tareas ya reservadas para otro día
Al calcular el plan se leen además los eventos desde ahora hasta 7 días después del día planificado, que es lo más tarde que puede vencer una candidata, y se descartan las tareas con un bloque que termina antes de acabar su día límite. Los eventos de otros días no se devuelven en la respuesta.

Una tarea vencida o sin fecha límite conserva la regla actual: solo cuenta un bloque del mismo día.

## Risks / Trade-offs

- [La copia del calendario puede estar atrasada] → El diálogo muestra desde cuándo no se sincroniza y se consulta otra vez al reservar.
- [Un evento marcado como «disponible» ocupa tiempo, como en el plan] → El usuario puede reservar encima.
- [Abrir un diálogo tras cada creación puede cansar] → La casilla se recuerda desmarcada, y «Ahora no» deja la tarea creada.
- [El horario es distinto en cada dispositivo] → Mismo comportamiento que «Planificar»; el diálogo dice qué horario usa.
- [Escribir en CalDAV sigue sin comprobarse contra un servidor real, tarea 3.1 de `bloques-de-tiempo` y de `planificar-mi-dia`] → Se comprueba en este change antes de darlo por terminado.

## Migration Plan

Sin migración de datos. Se despliega antes el back. Volver atrás deja los bloques creados como los demás.
