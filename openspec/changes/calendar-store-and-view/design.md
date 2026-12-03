## Context

Motivación en `proposal.md`. Antes de este change, `calendar-integration` leía el calendario principal en el momento mediante `ICalendarProviderClient` y no guardaba nada; tras `remove-google-calendar`, CalDAV es el único proveedor. La conexión (`CalendarConnection`) guarda credenciales cifradas y la marca de reconexión; la defensa contra SSRF del `HttpClient` CalDAV viene de `calendar-integration` (Decisión 5).

Este design se ha reconstruido a partir del código ya implementado; la numeración de decisiones coincide con las referencias `design.md Decisión N` del código.

## Goals / Non-Goals

**Goals:**
- Una copia por usuario que responda siempre, rápida para la vista y fiel al servidor.
- Sincronización incremental, barata en servidores que lo admiten y correcta en los que no.

**Non-Goals:**
- Escribir en el servidor (`ETag` y `.ics` original se guardan ya pensando en ello).
- Resolver conflictos: el servidor siempre prevalece.

## Decisions

### Decisión 1. Guardar el recurso `.ics` entero, con columnas derivadas para filtrar
Tabla de recursos de evento: `calendar_id`, `user_id` (repetido para aislar sin joins), `href`, `etag`, `ics` y columnas derivadas (inicio del maestro en UTC, fin de la última ocurrencia o null si no tiene fin, si se repite). Las columnas solo eligen candidatos en SQL; lo que se devuelve sale siempre de volver a leer el `.ics`. Horas flotantes y días completos se guardan como si fueran UTC y el lector amplía un día por cada lado.
*Alternativa:* guardar ocurrencias expandidas. Descartada: series infinitas, excepciones `RECURRENCE-ID` y la escritura futura necesitan el original.

### Decisión 2. Tabla `calendars` colgada de la conexión, descubierta desde el home
`calendars`: `href` (único por usuario), nombre y color del servidor (normalizado a `#RRGGBB`; Apple manda `#RRGGBBAA`), color propio, `scope` como texto (`personal`/`work`, igual que en la API), `enabled`, `sync_token`, `ctag`, `last_synced_at`, `last_sync_error` (categoría, nunca contenido). FK a la conexión con borrado en cascada: desconectar o borrar la cuenta se lleva calendarios y eventos. Al conectar se descubre el `calendar-home-set`; si el servidor no deja subir, el calendario hace de home de uno solo. Las conexiones anteriores, que guardaban un calendario, se apuntan a su home en la primera sincronización.

### Decisión 3. Sincronización por calendario en una transacción
Cliente CalDAV propio (PROPFIND y tres REPORT, sin librería): `PROPFIND Depth:1` del home; por calendario activo, `sync-collection` (RFC 6578) desde el token, o sin él `getctag` + comparación de `ETag`; descarga con `calendar-multiget` en lotes que se parten si la respuesta excede el tamaño máximo. Primero se pregunta todo y después se escribe en un único `SaveChanges`. Token rechazado (`valid-sync-token`) → lista completa y se borra lo que falte; `507` → lo que falta llega en la siguiente. `401/403` marca la conexión para reconectar; red o `5xx` se anotan como categoría.

### Decisión 4. Cuándo se sincroniza y sin pisarse
`CalendarSyncHostedService` cada `CalendarSync:IntervalMinutes` (15), como mucho `MaxParallelUsers` (4) usuarios a la vez y `PerUserTimeoutSeconds` (120) por usuario, saltando conexiones marcadas; la primera pasada sale al arrancar. Además se encola al conectar, al activar un calendario y bajo demanda, y el briefing sincroniza antes con un límite de 10 s. Una sola sincronización por usuario con `pg_try_advisory_xact_lock`, que nunca espera: vale con varias instancias.

### Decisión 5. Un único lector sobre la copia
`ICalendarReader` es lo único que ven asistente, briefing y vista; nunca contacta con el servidor. Elige candidatos en SQL entre calendarios activos y expande con Ical.Net en la zona del usuario, descartando cancelados y rechazados por el propio usuario. Devuelve `CalendarCopyState`: última sincronización correcta del calendario activo más atrasado, si alguno falló y si hay que reconectar.

### Decisión 6. API `api/calendar`
`GET calendars`, `PATCH calendars/{id}` (scope, color —vacío vuelve al del servidor—, enabled), `GET events?from&to&scope` (≤62 días, ≤500 eventos) y `POST sync`, que responde 429 con `Retry-After` antes de un minuto (límite en memoria: es UX, no seguridad). Desactivar borra los eventos y resetea token y `ctag`.

### Decisión 7. Vista con FullCalendar
FullCalendar 6.1.15 (daygrid, timegrid, list) con el plugin de Luxon para la zona horaria; barra propia en lugar de la de FullCalendar. `CalendarStore` recuerda en `localStorage` el selector y los calendarios ocultos.

### Decisión 8. Privacidad de registros
Ni la sincronización ni el cliente ni los endpoints registran títulos, descripciones, ubicaciones, `.ics` o cuerpos de respuesta: solo ids, `href` del calendario, recuentos y categorías. Hay tests que lo comprueban.

### Decisión 9. Personal/Trabajo es provisional
La clasificación es un enum cerrado para no adelantar el modelo de ámbitos. **Decisión tomada:** en el change `vista-hoy` se sustituirá por ligar cada calendario a un ámbito de `ambitos-y-tareas`, migrando Trabajo/Personal al ámbito que elija el usuario. El código llama «ámbito» a esta clasificación (`CalendarScope`); al hacer esa sustitución se renombra para no chocar con los ámbitos.

## Risks / Trade-offs

- [Servidores sin `sync-collection`] → caída a `ctag`/`ETag`, más cara pero correcta.
- [Series muy largas] → más allá de un número fijo de ocurrencias se tratan como sin fin: solo cuesta ser candidatas más veces.
- [Copia desactualizada sin que se note] → asistente, briefing y vista dicen siempre desde cuándo no se sincroniza.
- [Choque con `ambitos-y-tareas`] → ambos añaden una entrada de navegación y una migración EF; el que se integre segundo regenera su migración y su delta de `web-experience` incluye las dos entradas.

## Migration Plan

Migración aditiva `AddCalendarStore`. Al desplegar, la primera pasada apunta las conexiones existentes a su home y hace la copia completa. Rollback: revertir la migración; la conexión y sus credenciales se conservan.
