> Reconstruido desde el código (2026-12-03). Marcadas `[x]` las tareas cuyo código y tests existen en las ramas `feature/calendar-store-and-view`; sin marcar, lo que falta verificar o hacer antes de cerrar.

## 1. Backend (back)

- [x] 1.1 Dominio `Calendar` (preferencias, color normalizado y paleta, clasificación, activar/desactivar, estado de sincronización) y `CalendarEventResource` con columnas derivadas; tests unitarios de `IcsFields` e `IcsOccurrences`
- [x] 1.2 Migración `AddCalendarStore` y configuraciones EF con cascada desde la conexión; test `CalendarStoreCascadeTests`
- [x] 1.3 Cliente CalDAV de sincronización (home, `sync-collection`, `ctag`/`ETag`, `calendar-multiget` por lotes) y descubrimiento del home al conectar; tests `CalDavCalendarClientTests` con grabaciones de servidor
- [x] 1.4 `CalendarSynchronizer` con escritura por calendario en una transacción, borrado de calendarios desaparecidos y marca de reconexión en `401`; test `CalendarSynchronizerTests`
- [x] 1.5 Lock por usuario (`pg_try_advisory_xact_lock`) y servicio periódico con paralelismo y plazo por usuario (`CalendarSync:*`)
- [x] 1.6 `CalendarReader` sobre la copia con expansión en la zona del usuario y estado de la copia; tests de aislamiento `CalendarIsolationTests`
- [x] 1.7 Comandos de conexión: reemplazo borra la copia, reconexión la conserva, ambos encolan la primera sincronización
- [x] 1.8 API `api/calendar` (listar, `PATCH`, eventos ≤62 días, `sync` con 429); test `CalendarApiTests`
- [x] 1.9 Briefing: sincronización acotada antes de construirlo, grupos Trabajo/Personal y aviso con la última sincronización; tests de `BriefingMessage` y `BriefingContentService`
- [x] 1.10 Asistente: parámetro `scope` en `get_calendar_events` y aviso de copia desactualizada; test `AgentCalendarToolTests`
- [x] 1.11 Privacidad de registros en cliente, sincronización y endpoints; tests `CalendarLogPrivacyTests` y `CalendarSyncLogPrivacyTests`
- [ ] 1.12 Integrar `develop` en la rama y pasar build y tests (`dotnet build Synap.slnx -v q -nologo` y suite completa)
- [ ] 1.13 Probar contra un servidor CalDAV real (alta, cambio y borrado de un evento en el servidor y su reflejo tras «Sincronizar ahora»)

## 2. Frontend (front)

- [x] 2.1 Servicio, modelos y `CalendarStore` (calendarios, eventos por intervalo, selector y ocultos en `localStorage`, sincronización); tests del servicio y del store
- [x] 2.2 Vista `CalendarViewComponent` con FullCalendar (día, semana, mes, agenda; agenda por defecto en móvil), selector Personal · Trabajo · Ambos, calendarios ocultables, panel de evento, última sincronización y «Sincronizar ahora»; test del componente
- [x] 2.3 Ruta `/app/calendar` y entrada «Calendario» en la navegación
- [x] 2.4 Sección «Calendario» de Configuración con la lista de calendarios, selector de clasificación y activar/desactivar; tests del componente y del store de settings
- [ ] 2.5 Integrar `develop` en la rama (la rama no parte del `develop` actual y arrastra el commit sin fusionar `afd9b39` de `remove-google-calendar`) y pasar `npm run build` y `npm test`
- [ ] 2.6 Verificar a 375px y a 1280px: navegación, vista agenda/semana sin desplazamiento horizontal y selector recordado tras recargar

## 3. Specs (workspace)

- [ ] 3.1 Al archivar, actualizar el `## Purpose` de `openspec/specs/calendar-integration/spec.md`, que aún dice que los eventos nunca se guardan; verificar con `openspec validate --specs --strict`
