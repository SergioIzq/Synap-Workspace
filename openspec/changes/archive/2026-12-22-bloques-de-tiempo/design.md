## Context

Motivación en `proposal.md`. La copia del calendario (`calendar-store-and-view`) guarda ya de cada evento su `href`, su `ETag` y el `.ics` original, pensando en escribir algún día. Hoy el cliente CalDAV solo hace `PROPFIND` y `REPORT`, y la spec y Configuración prometen que Synap nunca escribe.

La propuesta original de este change se perdió sin llegar al repositorio; esta se ha rehecho a partir del código y las specs actuales.

## Goals / Non-Goals

**Goals:**
- Que Synap no pueda dañar un evento que no es suyo ni pisar un cambio hecho en otra aplicación.
- Una sola fuente de verdad: el servidor. El bloque no se guarda aparte.

**Non-Goals:**
- Un editor de eventos general.
- Cola de escrituras pendientes: si el servidor no responde, se dice y se reintenta a mano.

## Decisions

### D1. El vínculo va en el `UID` del evento, sin tabla propia
El `UID` de un bloque es `synap-task-<id de la tarea>-<id de la reserva>`. La copia ya guarda el `UID`, así que los bloques de una tarea son los eventos del usuario con ese prefijo. El `UID` es lo único que un cliente CalDAV está obligado a conservar al editar un evento, y al reconectar la cuenta el vínculo vuelve solo.

El id de la tarea se busca siempre entre las tareas del propio usuario. Si no existe, es un evento normal: un evento ajeno con un `UID` inventado no da acceso a nada.

*Alternativas:* una tabla `task_blocks` se pierde al desconectar y hay que mantenerla de acuerdo con la copia; una propiedad `X-SYNAP-TASK` puede borrarla el servidor u otro cliente.

### D2. Escritura condicionada siempre
- **Crear:** `PUT <calendario>/<uid>.ics` con `If-None-Match: *`. Un `412` significa que esa reserva ya se creó: se descarga y se devuelve. El id de la reserva lo genera la web al abrir el diálogo.
- **Mover:** se parte del `.ics` de la copia y se cambian solo `DTSTART`, `DTEND`, `DTSTAMP`, `LAST-MODIFIED` y `SEQUENCE`; se envía con `If-Match: <ETag>`.
- **Quitar:** `DELETE` con `If-Match`. Un `404` o `410` cuenta como quitado.
- Un `412` al mover o quitar descarga la versión nueva a la copia y se responde que cambió en el calendario.
- Si la copia no tiene `ETag`, primero se descarga el evento; si el servidor sigue sin darlo, no se escribe.

Las horas se escriben en UTC, sin `VTIMEZONE`. El evento lleva `SUMMARY` y nada más de la tarea.

### D3. Después de escribir, se relee
Muchos servidores cambian el `.ics` al guardarlo o no devuelven `ETag`. Tras un `PUT` se descarga ese recurso con `calendar-multiget` y se guarda lo que tenga el servidor. Si esa lectura falla, se guarda lo enviado sin `ETag`, y la siguiente sincronización lo corrige.

### D4. Mismo candado que la sincronización
Una escritura toma el candado por usuario de la sincronización, para que las dos no modifiquen la copia a la vez. Si está ocupado, reintenta hasta 5 segundos y después responde que hay una sincronización en curso. El candado actual no espera; el reintento va en el servicio de escritura, sin cambiar el contrato.

### D5. Errores
El cliente gana un resultado propio para escrituras, porque un `403` no significa lo mismo que al leer:

| Respuesta | Efecto |
|---|---|
| `401` | Conexión marcada para reconectar |
| `403`, `405` | «Ese calendario no permite escribir»; la conexión no se marca |
| `412` | D2 |
| Red, tiempo agotado, `5xx` | «No se pudo contactar»; se encola una sincronización por si el cambio llegó a aplicarse |

No se pregunta antes si un calendario admite escritura: requeriría una columna y otra propiedad en cada sincronización para evitar un error que ya se explica. Si molesta en el uso, se añade `current-user-privilege-set`.

La escritura usa el mismo `HttpClient`, con su defensa contra SSRF, HTTPS obligatorio y sin redirecciones a otro host.

### D6. API
- `GET /api/tasks/{id}/blocks`
- `POST /api/tasks/{id}/blocks` con `{ id, calendarId, startUtc, endUtc }`
- `PUT /api/calendar/blocks/{eventId}` con `{ startUtc, endUtc }`
- `DELETE /api/calendar/blocks/{eventId}`

`eventId` es el id del evento en la copia, que se conserva al actualizarlo. Los eventos de `GET /api/calendar/events` ganan `block: { eventId, taskId, taskDone, movable }` cuando lo son. El asistente, el briefing y «Hoy» siguen viendo eventos normales.

### D7. Web
- Un único diálogo para reservar y mover, usado en el detalle de la tarea y en «Calendario». Campos nativos de fecha y hora, y duración en un selector (15, 30 y 45 minutos, 1, 1½, 2, 3 y 4 horas, más la que ya tenga el bloque si es otra).
- El aviso de coincidencia usa `GET /api/calendar/events` del rato elegido. Es solo un aviso: si la consulta falla, no se muestra.
- Arrastrar y cambiar la duración usan `@fullcalendar/interaction` 6.1.15, la versión de los demás paquetes. Todo evento nace no editable y solo se habilitan los bloques con `movable`. Al soltar se llama al mismo `PUT` que el diálogo; si falla, `revert()`. El diálogo se mantiene porque arrastrar no sirve con teclado ni en la vista de agenda.
- Mientras se guarda un bloque arrastrado no puede volver a arrastrarse, para que dos cambios seguidos no lleven el mismo `ETag`.
- El bloque se distingue con un icono y un borde, además de su color de calendario.
- El último calendario usado se recuerda en `localStorage`.
- El aviso al borrar una tarea con bloques próximos sale también al borrarla desde la lista de un elemento, no solo desde su detalle.

## Risks / Trade-offs

- [Un fallo aquí toca datos fuera de Synap] → Solo se escribe sobre eventos con el prefijo de D1 y una tarea propia, siempre con condición; un test comprueba que ninguna otra ruta llega al `PUT` o al `DELETE`.
- [Usuarios que conectaron su calendario con la promesa de que Synap no escribía] → Nada se escribe sin pulsar «Reservar», y el texto de Configuración cambia en el mismo despliegue.
- [Tarea renombrada o borrada con bloques] → El evento conserva el título antiguo; al borrar, la web avisa.
- [Servidores CalDAV que se comportan distinto] → Los tests usan respuestas grabadas; antes de darlo por bueno hay que probar a mano contra el servidor real del usuario.
- [Los tests de integración necesitan Docker y el CI no los ejecuta] → Las reglas y el armado del `.ics` van en clases con tests unitarios.

## Migration Plan

Sin migración de datos. Se despliega antes el back. Volver atrás deja los bloques creados como eventos normales del usuario.
