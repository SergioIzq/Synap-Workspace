## Context

Todo lo que reúne «Hoy» ya existe en el back:

- `ListTasksByDueQuery` para tareas por fecha;
- `IBriefingReadRepository.ListRemindersDueAsync` para recordatorios del día;
- `ICalendarReader` para eventos de la copia;
- el rescate de notas dormidas de `BriefingContentService`;
- `UserClock` para el día local.

`WorkTask.DueDate` es `DateOnly`, independiente de la zona horaria. `Calendar.Scope` (`CalendarScope`: Personal, Work) lo usan el agente, el briefing, `CalendarReader` y Configuración. La palabra «scope» choca con «ámbito» en el dominio.

## Goals / Non-Goals

**Goals:**
- Una sola petición para pintar «Hoy».
- Que desaparezca `CalendarScope` del código, no solo de la API.

**Non-Goals:**
- Cachear «Hoy»: cada petición es barata y se consulta pocas veces al día.

## Decisions

### D1. Una consulta de agregación `GetTodayQuery` en `Features/Today`

`GET /api/today?areaId=` devuelve un `TodayView` con seis secciones, cada una con `items` y `total`, como `BriefingSection`. El handler resuelve el día local con `UserClock` y lanza las lecturas en paralelo sobre repositorios de solo lectura.

Alternativa descartada: que el front componga la página con cuatro llamadas existentes. Serían más viajes en móvil y la lógica de «día local» quedaría duplicada en el front.

### D2. La consulta de tareas de «Hoy» es nueva en `IWorkTaskReadRepository`

Hay que pedir en una consulta, con una pasada por el árbol de ancestros para excluir los archivados y para resolver el ámbito raíz de cada tarea:

- vencidas: `DueDate < hoy` y estado distinto de `done`;
- de hoy: `DueDate = hoy`;
- en curso: `inProgress` y `DueDate` null o mayor que hoy.

Se reutiliza la técnica de `ListTasksByDueQuery`: CTE recursiva sobre `areas`. El filtro por ámbito es `rootId = areaId`.

### D3. Rescate de nota: se extrae del briefing, no se duplica

La selección de nota dormida de `BriefingContentService` pasa a un servicio `IDormantNotePicker`, que usan el briefing y «Hoy». Con filtro de ámbito no se rescata nota, porque las notas no siempre tienen elemento (spec «Filtrar Hoy por ámbito»).

### D4. «Para mañana» es la edición normal de la tarea

El front llama a `PUT /api/tasks/{id}` con `dueDate` = mañana local. No hay endpoint nuevo. Completar usa `PATCH /status`, que ya cancela recordatorios.

### D5. `CalendarScope` → `Calendar.AreaId` (nullable, FK a `areas` con `ON DELETE SET NULL`)

- `SetArea(AreaId?)` valida en el handler que el elemento sea del usuario, raíz y no archivado.
- «Archivado se trata como sin ámbito» se resuelve al leer, uniendo con `areas.archived_at`. No se toca el vínculo al archivar, para que restaurar lo recupere.
- Se renombra todo lo que decía `Scope` en calendario: `ICalendarReader` recibe `AreaId? area` en lugar de `CalendarScope?`.
- `PATCH /api/calendar/calendars/{id}` acepta `areaId` (null para quitarlo) y deja de aceptar `scope`.

Alternativa descartada: una tabla puente calendario↔ámbito. Sería prematuro mientras un calendario tenga un solo ámbito.

### D6. Migración en dos pasos dentro de una sola migración EF

1. Añadir `area_id`.
2. `UPDATE calendars c SET area_id = a.id FROM areas a WHERE a.user_id = c.user_id AND a.parent_id IS NULL AND a.archived_at IS NULL AND a.name_key = CASE c.scope WHEN 'Personal' THEN 'personal' WHEN 'Work' THEN 'trabajo' END`.
3. Quitar `scope`.

`name_key` ya está normalizado sin mayúsculas ni acentos. Si hay dos coincidencias, cosa imposible por el índice de unicidad entre hermanos raíz, no hay ambigüedad.

### D7. Herramienta de calendario del agente

El parámetro `scope` (`work` | `personal`) pasa a `area`: el nombre de un ámbito tal como lo dice el usuario. Se resuelve contra los ámbitos raíz no archivados por `name_key`. Si no hay coincidencia, la herramienta devuelve un error legible para que el modelo lo diga, en vez de leer todos. Si el ámbito no tiene calendarios, devuelve «sin calendarios ligados».

### D8. Front: feature `today` con su signal store

- `TodayStore` carga `GET /api/today` y guarda el ámbito elegido en `localStorage` (clave por usuario, como el resto de preferencias de vista).
- Tras completar o pasar a mañana, recarga la vista en vez de mutar localmente: así se evita duplicar las reglas de sección.
- Navegación: `mainNav` empieza por Hoy (`pi pi-sun`). La barra inferior queda en Hoy · Notas · Ámbitos · Asistente, y Recordatorios, Calendario y Configuración van a «Más».

## Risks / Trade-offs

- [El front desplegado antes que el back rompe el selector de calendario] → Se despliega el back primero (regla de AGENTS.md). Mientras tanto, el front antiguo solo pierde el selector Personal/Trabajo.
- [Usuarios con ámbitos «Personal» y «Trabajo» con otro nombre, p. ej. «Vida personal»] → Sus calendarios quedan sin ámbito tras migrar. Se ligan en Configuración en un minuto. Se documenta en la PR.
- [La consulta de «Hoy» crece con cada change que añade secciones (hábitos, bandeja)] → Cada sección es una lectura independiente en paralelo y su propio change añade la suya.

## Migration Plan

1. Desplegar el back: la migración EF liga calendarios y borra `scope`.
2. Desplegar el front.
3. Rollback: la migración `Down` recrea `scope` con valor `Personal` por defecto. La clasificación anterior se pierde en ese caso, cosa aceptable: un usuario la recupera en segundos.
