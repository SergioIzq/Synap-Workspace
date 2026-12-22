## Context

Motivación en `proposal.md`. Ya existen las piezas principales: `ListForTodayAsync` elige y ordena tareas por día, `ICalendarReader` lee los eventos de la copia, y `POST /api/tasks/{id}/blocks` reserva un bloque sin duplicarlo si se repite. Faltan la duración de una tarea y el cálculo que las une.

## Goals / Non-Goals

**Goals:**
- Un cálculo puro y determinista, que se pueda probar sin base de datos ni calendario.
- Ningún camino nuevo de escritura en el calendario.

**Non-Goals:**
- El reparto óptimo. Se busca uno razonable, rápido y fácil de explicar.

## Decisions

### D1. Reglas fijas en lugar de un modelo de IA
El plan tiene que respetar horas exactas y no solaparse, y eso lo garantiza un cálculo. Un modelo podría equivocarse, tardaría más y gastaría la cuota gratuita de Groq del usuario, que comparte con el asistente y la captura.

*Alternativa:* que el asistente lo proponga. Puede añadirse después llamando a esta misma consulta.

### D2. Primer hueco donde cabe, sin partir
Se recorren las candidatas en orden y cada una toma el primer hueco suficiente. Una tarea corta puede quedar antes que otra más urgente si aprovecha un hueco donde la urgente no cabía.

El cálculo vive en el dominio, en una clase estática `DayPlanner` que recibe la ventana, los ratos ocupados y las candidatas ya ordenadas, todo en UTC, y devuelve colocadas y no colocadas. Los inicios se redondean al siguiente cuarto de hora.

*Alternativa:* optimizar el conjunto para llenar mejor el día. Mejora poco con unas decenas de tareas, y el usuario no entendería por qué una tarea acabó donde está.

### D3. El plan se calcula en el back y se ajusta en el front
`GET /api/plan?date=&from=&to=&breakFrom=&breakTo=&areaId=`, con las horas como `HH:mm` locales. `UserClock` las convierte a UTC, también en los días de cambio de hora. Un parámetro opcional `timezone` lleva la zona del navegador, que manda si es válida; si no, se usa la guardada del usuario, que solo existe tras usar el asistente o los recordatorios. Devuelve `{ date, items, unplaced, alreadyReserved, events, calendar }`. `unplaced` se limita a 20 con su total, como las secciones de «Hoy».

Los ajustes son estado de la página y no se guardan: mover una tarea no recalcula las demás, para que el plan no cambie bajo las manos del usuario. Los avisos de coincidencia salen de los datos ya cargados.

*Alternativa:* calcular en el front. Evitaría un endpoint, pero el asistente y Telegram no podrían usarlo y el «día local» quedaría duplicado.

### D4. Consulta propia de candidatas
Se añade una lectura al repositorio de tareas en vez de ampliar `ListForTodayAsync`: los conjuntos son distintos (7 días más, sin hechas) y cambiar la de «Hoy» alteraría esa página. Reutiliza la misma pasada por el árbol de ámbitos.

Una tarea se descarta por tener tiempo reservado cuando un evento sin terminar del día lleva su `UID` de bloque (`TimeBlock.TaskOf`).

Los eventos se leen con un tope de 500, muy por encima del de «Hoy» (100): aquí un evento omitido haría proponer una hora ocupada.

### D5. Aceptar usa la API de bloques, una tarea tras otra
La web genera el identificador de cada reserva al recibir el plan y llama en serie a `POST /api/tasks/{id}/blocks`. En serie porque cada escritura toma el candado de sincronización del usuario. Reintentar una tarea conserva su identificador, así que no se duplica, salvo que el usuario haya cambiado su calendario, hora o duración: entonces se genera otro, porque repetir el anterior devolvería el bloque con los datos viejos.

Si la respuesta se perdió y además el usuario cambia algo antes de reintentar, podrían quedar dos bloques. Por eso, tras un fallo dudoso, la web consulta antes los bloques de la tarea (`GET /api/tasks/{id}/blocks`) y, si el bloque ya existe, la da por reservada.

*Alternativa:* un endpoint que reserve todo de una vez. CalDAV no tiene transacciones, así que habría que informar igualmente de fallos parciales.

### D6. Duración en la tarea
Columna `estimated_minutes` (`smallint`, nula) en `tasks`, con las reglas en `WorkTask` y los mismos límites que un bloque. Se guarda en `PUT /api/tasks/{id}` como la repetición: si no se envía, se quita. Todos los puntos de la web que guardan una tarea completa, como «Para mañana», tienen que enviarla.

### D7. Horario en el dispositivo
El horario y la pausa se recuerdan en `localStorage`, como el último calendario o el filtro de ámbito. No hacen falta en el servidor mientras el plan solo se pida desde la web.

*Alternativa:* ajustes del usuario en el servidor. Se añadirán si el briefing o Telegram llegan a proponer planes.

### D8. Página y no diálogo
`/app/hoy/planificar`, con acceso desde «Hoy» y sin entrada propia en el menú, que ya tiene diez secciones. Hay demasiado que ajustar para una hoja en el móvil. Reutiliza `time-blocks.ts` para duraciones, calendario propuesto y coincidencias.

## Risks / Trade-offs

- [La copia del calendario puede estar atrasada] → La página muestra la última sincronización y avisa si no se sincroniza.
- [Un evento marcado como «disponible» también ocupa tiempo, porque la copia no lo distingue al leer] → El usuario puede mover la tarea encima. Si molesta, se lee `TRANSP`.
- [Sin duraciones, todo dura una hora y el plan parece falso] → La página señala las duraciones supuestas y enlaza a la tarea.
- [Una versión antigua de la web, aún en caché, borra la duración al editar una tarea] → Dura hasta que la app se actualiza, y solo se pierde una estimación.
- [La escritura en CalDAV sigue sin probarse contra un servidor real (tarea 3.1 de `bloques-de-tiempo`)] → Se comprueba en este change antes de darlo por terminado, porque aceptar un plan escribe varios bloques seguidos.

## Migration Plan

La migración añade una columna nula, sin tocar datos. Se despliega antes el back. Volver atrás deja la columna sin uso y los bloques creados como eventos normales.
