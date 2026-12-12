Seguimiento: SergioIzq/Synap-Workspace#66

## Why

Lo que hay que hacer hoy está repartido en cuatro páginas: tareas con fecha en cada elemento, recordatorios, calendario y notas rescatadas en el briefing. La web abre en Notas, que es material y no trabajo. Además, los calendarios se clasifican como «Personal» o «Trabajo», una segunda taxonomía paralela a los ámbitos (decisión del 2026-12-03: se sustituye en este change).

## What Changes

- **[BACK]** Una consulta «Hoy» que, en la zona horaria del usuario, devuelve:
  - tareas vencidas;
  - tareas que vencen hoy;
  - tareas en curso;
  - eventos del día;
  - recordatorios pendientes del día;
  - una nota dormida rescatada.

  Se puede filtrar por ámbito.
- **[FRONT]** Página «Hoy» en `/app/hoy`. Pasa a ser la página de inicio y la primera de la navegación, en escritorio y en móvil. Tiene filtro por ámbito y acciones rápidas en cada tarea: completar y «Para mañana».
- **[BACK] BREAKING:** cada calendario deja de clasificarse como Personal o Trabajo y puede ligarse a un ámbito, o a ninguno. La migración liga cada calendario al ámbito raíz del usuario que se llame como su clasificación («Personal», «Trabajo»), si existe; si no, queda sin ámbito.
- **[BACK]** El asistente acota la lectura del calendario al ámbito que nombra el usuario. El briefing agrupa los eventos por ámbito.
- **[FRONT]** Configuración permite elegir el ámbito de cada calendario. En la vista Calendario, el selector Personal · Trabajo · Ambos se sustituye por un selector de ámbito, que también filtra las tareas.

## Scope

- Consulta y API de «Hoy», página y navegación.
- Modelo de calendario: de clasificación a ámbito, con migración de datos.
- Lectores del calendario: vista, asistente, briefing y Configuración.

## Non-goals

- Hábitos, revisión semanal y bandeja en «Hoy»: los añaden sus propios changes (`habitos`, `bandeja-y-revision-semanal`).
- Ligar un calendario a un elemento que no sea raíz, o a varios ámbitos.
- Reordenar o personalizar las secciones de «Hoy».
- Notificaciones push.

## Capabilities

### New Capabilities

- `vista-hoy`: la consulta del día y la página «Hoy» como inicio.

### Modified Capabilities

- `calendar-integration`: preferencias del calendario (ámbito en lugar de clasificación) y vista de calendario.
- `ai-assistant`: consulta del calendario acotada por ámbito.
- `briefing`: eventos agrupados por ámbito.
- `user-settings`: sección «Calendario» con selector de ámbito.
- `tareas`: el selector de ámbito de la vista Calendario filtra también las tareas.

## Impact

- Repos afectados: **back** y **front**.
- **back:**
  - `Calendar` y `CalendarScope` (se sustituye por `AreaId?`), con migración EF y de datos.
  - `CalendarManagementCommands`, `CalendarReader` / `ICalendarReader`, `CalendarQueries`.
  - `AssistantAgent` (herramienta de calendario), `BriefingMessage`.
  - Nuevo `Features/Today` y `TodayController`.
  - Tests que usan `CalendarScope`.
- **front:**
  - Nueva feature `today`; `app.routes.ts` (redirección a `hoy`); `app-shell.component.ts` (navegación).
  - Sección de calendario en Configuración y vista Calendario (selector).
- **Compatibilidad:** la API de calendarios cambia `scope` por `areaId`. Front y back se despliegan juntos (el back primero, según AGENTS.md).
