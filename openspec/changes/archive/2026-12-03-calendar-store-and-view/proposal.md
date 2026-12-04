Seguimiento: SergioIzq/Synap-Workspace#17

> Artefactos reconstruidos el 2026-12-03 a partir del código de las ramas `feature/calendar-store-and-view` de `back` y `front` (commits del 2026-11-05), porque los originales no llegaron a guardarse en el repo.

## Why

Hoy Synap lee el calendario CalDAV en el momento, solo el principal, y nunca guarda eventos. Eso impide una vista de calendario usable (cada pantalla sería una petición lenta al servidor), deja fuera los demás calendarios de la cuenta y hace que el briefing y el asistente se queden sin eventos en cuanto el servidor no responde. Es además la base del change posterior que escribirá eventos.

## What Changes

- **BREAKING (spec)** Synap guarda una copia de los eventos de todos los calendarios de la cuenta CalDAV conectada, sincronizada de forma incremental (`sync-collection`, o `ctag`/`ETag` si el servidor no lo admite), cada 15 minutos, al conectar, bajo demanda y antes del briefing. Sustituye a «Los eventos nunca se almacenan».
- Cada calendario tiene nombre y color del servidor y preferencias propias: color, si está activo y si es **Personal** o **Trabajo**. Desactivar uno borra su copia.
- El asistente, el briefing y la vista leen siempre de la copia, que siempre responde; si no está al día, lo dicen con la hora de la última sincronización correcta.
- El briefing agrupa los eventos en Trabajo y Personal cuando hay de los dos; el asistente puede limitar la lectura a uno de los dos.
- Nueva vista «Calendario» en la web: día, semana, mes y agenda, selector Personal · Trabajo · Ambos, calendarios ocultables y «Sincronizar ahora».
- Configuración lista los calendarios con su color, su clasificación y si están activos.

## Capabilities

### New Capabilities
Ninguna.

### Modified Capabilities
- `calendar-integration`: varios calendarios por conexión, copia local sincronizada, clasificación Personal/Trabajo, activar/desactivar y vista de calendario.
- `briefing`: eventos de los calendarios activos desde la copia, agrupados por Trabajo/Personal, y aviso de copia desactualizada.
- `ai-assistant`: lectura del calendario desde la copia, con filtro Personal/Trabajo y aviso de copia desactualizada.
- `user-settings`: la sección «Calendario» gestiona los calendarios de la conexión.
- `web-experience`: la navegación incluye «Calendario».

## Scope

- Repos afectados: `back` (copia, sincronización, API `api/calendar`, briefing y asistente) y `front` (vista de calendario, navegación y sección de Configuración).
- Solo lectura: Synap nunca cambia nada en el servidor CalDAV.

## Non-goals

- Crear, editar o borrar eventos (change posterior de escritura).
- Más de una conexión CalDAV por usuario o proveedores distintos de CalDAV.
- Mostrar tareas o recordatorios dentro de la vista de calendario.
- **La clasificación Personal/Trabajo es provisional.** En `vista-hoy` se sustituirá por ligar cada calendario a un ámbito (change `ambitos-y-tareas`); aquí no se adelanta nada de ese vínculo.

## Impact

- `back`: tablas `calendars` y de recursos de evento con migración `AddCalendarStore`, servicio de sincronización periódica, endpoints `GET api/calendar/calendars`, `PATCH api/calendar/calendars/{id}`, `GET api/calendar/events` y `POST api/calendar/sync`, configuración `CalendarSync:*`.
- `front`: dependencias FullCalendar 6.1.15 y Luxon 3.5.0, feature `calendar`, ruta `/app/calendar`.
