## Context

Motivación y alcance en `proposal.md`; comportamiento en las delta specs. El backend (`back`) sigue DDD + hexagonal + CQRS con MediatR y EF Core sobre PostgreSQL, con una carpeta por agregado en `Synap.Domain` (`Notes/`, `Reminders/`…) y features en `Synap.Application/Features`. El frontend (`front`) usa features standalone con signal store propio (`features/notes`, `features/reminders`). Los recordatorios ya tienen un `note_id` opcional y la composición del mensaje en `ReminderMessage`.

## Goals / Non-Goals

**Goals:**
- Un único modelo de árbol para ámbitos y elementos, con contadores agregados baratos a escala personal.
- Reutilizar la entrega de recordatorios sin un segundo camino de envío.

**Non-Goals:**
- Optimizar para miles de elementos por usuario: la escala esperada son decenas o pocos cientos.
- Sincronización en tiempo real entre pestañas o dispositivos.

## Decisions

### D1. Un ámbito es un elemento raíz (tabla única `areas`)
Agregado `Area` con `ParentId` nulo para los ámbitos y `LevelNames` (jsonb) solo con valor en raíces. Columnas: `id`, `user_id`, `parent_id`, `name`, `kind` (tipo libre), `color`, `icon`, `level_names`, `archived_at`, `created_at`. Índice único `(user_id, parent_id, name_normalizado)` con `NULLS NOT DISTINCT` para la unicidad entre hermanos.
*Alternativa:* tablas separadas `ambitos` y `elementos`. Descartada: duplica operaciones (mover, archivar, convertir en ámbito) y complica mover un elemento a raíz.

Nombres de código en inglés como el resto (`Area`, `WorkTask`, `ChecklistItem`); se evita `Task` por el choque con `System.Threading.Tasks.Task`.

### D2. Archivado con marca propia, herencia calculada
`archived_at` se guarda solo en el elemento archivado; un descendiente se considera archivado si algún ancestro lo está. Así restaurar devuelve el subárbol intacto, incluidos descendientes que el usuario hubiera archivado por separado (siguen archivados).

### D3. Árbol y contadores en una sola consulta
`GET /api/areas/tree` devuelve la lista plana de elementos no archivados con `parentId`, `pending`, `done` y `total` agregados por subárbol, calculados con una CTE recursiva sobre `areas` unida a `tasks`. El front construye el árbol. Es una consulta por carga del árbol; la invalidación es simplemente volver a pedirla tras mutar tareas o elementos.
*Alternativa:* contadores desnormalizados actualizados en cada cambio. Descartada: complejidad de consistencia al mover subárboles, sin necesidad a esta escala.

Mover un elemento valida el ciclo con la misma CTE (el destino no puede estar en el subárbol del origen).

### D4. Tareas y checklist
Agregado `WorkTask` (tabla `tasks`: `area_id` FK, `title`, `description`, `status` smallint, `priority` smallint, `due_date` date, `completed_at`, timestamps) con colección `ChecklistItem` (tabla `task_checklist_items`: `task_id` FK con borrado en cascada, `text`, `done`, `position` int). Reordenar recibe la lista completa de ids y reescribe `position` 0..n-1 en una transacción; se rechaza si el conjunto no coincide exactamente.
La fecha límite es `DateOnly` porque es un día, no un instante: no depende de la zona horaria del usuario. «Vencida» se calcula en el front con la fecha local.
El borrado de `areas` está restringido (`ON DELETE RESTRICT` desde `tasks` y desde hijos) y la regla de negocio lo comprueba antes para dar el mensaje en español.

### D5. Enlaces de recordatorios y notas
- `reminders.task_id` nullable, FK `ON DELETE SET NULL` (igual que `note_id`), con `CHECK (note_id IS NULL OR task_id IS NULL)`.
- `notes.area_id` nullable, FK `ON DELETE SET NULL`. Cambiarlo es un comando propio (como el cambio de estado) para no tocar `updated_at`.
- Completar una tarea cancela sus recordatorios pendientes en el mismo comando y la misma unidad de trabajo, reutilizando la cancelación existente.
- `ReminderMessage` añade título de tarea y ruta de ancestros (consulta recursiva al construir el mensaje) y el enlace `/{base}/tareas/{id}`. Los botones no cambian.

### D6. API REST
`/api/areas` (CRUD, `POST {id}/move`, `POST {id}/archive`, `POST {id}/restore`, `GET tree`, `GET archived`), `/api/areas/{id}/tasks?includeDescendants=`, `/api/tasks?dueFrom=&dueTo=` (tareas por fecha límite para la vista Calendario, ver D9), `/api/tasks/{id}` (CRUD, `PATCH status`, `POST move`), `/api/tasks/{id}/checklist` (añadir, `PUT {itemId}`, `DELETE {itemId}`, `PUT order`). Todo filtrado por el `user_id` del token; un id ajeno devuelve 404.

### D7. Frontend
Feature `features/areas` con `AreasStore` (árbol, expandidos en `localStorage`) y `TasksStore` por elemento. Árbol con `p-tree` de PrimeNG en el layout lateral; en móvil, página `/ambitos`. Rutas `/ambitos/:id` y `/tareas/:id`. Tablero y reordenación de checklist con `@angular/cdk/drag-drop` (ya es dependencia directa). Color y icono de conjuntos cerrados definidos en el front y validados en el back.

### D8. Calendarios y ámbitos: el vínculo llega en `vista-hoy`
`calendar-store-and-view` (#17) clasifica cada calendario como Personal o Trabajo. **Decisión tomada:** esa clasificación es provisional y en `vista-hoy` se sustituirá por ligar cada calendario a un ámbito de este change. Por eso aquí `areas` no tiene relación con `calendars` ni se crea ningún ámbito automático. Ojo con los nombres: ese código llama «ámbito» a su clasificación (`CalendarScope`, `scope`); se renombrará al hacer la sustitución, y aquí no se reutilizan esos nombres.

Integración con #17: los dos changes añaden una migración EF y una entrada de navegación. El que se integre segundo regenera su migración sobre la del otro, y su delta de `web-experience` lista «Notas, Calendario, Ámbitos, Asistente, Ajustes». #17 ya está en `develop`, así que este change es el segundo.

### D9. Tareas en la vista Calendario
`GET /api/tasks?dueFrom=&dueTo=` devuelve las tareas del usuario con `due_date` en el intervalo (como mucho 62 días, el mismo límite que `GET api/calendar/events`), en cualquier estado, excluyendo las de elementos archivados o con un ancestro archivado con la misma CTE de D3. Cada tarea lleva `id`, `title`, `status`, `dueDate`, `areaId`, el nombre de su elemento y su color efectivo (heredado si no tiene propio). Índice en `tasks(due_date)`; el filtro por usuario llega a través de `areas`.
En el front, `CalendarStore` añade una segunda fuente de FullCalendar que pide ese intervalo al cambiar de rango: eventos `allDay` con `editable: false`, clase propia (hechas tachadas, vencidas resaltadas) y `eventClick` que navega a `/tareas/:id`. El interruptor «Mostrar tareas» se guarda en `localStorage` junto a los calendarios ocultos. Las tareas no pasan por el selector Personal/Trabajo porque no tienen esa clasificación.
*Fuera de este change:* recordatorios en el calendario, y filtrar la vista por ámbito, que encaja con ligar calendarios a ámbitos en `vista-hoy` (D8).

## Risks / Trade-offs

- [CTE recursiva en cada carga del árbol] → índices en `areas(user_id, parent_id)` y `tasks(area_id, status)`; si llegara a ser lento, cachear por usuario e invalidar en mutaciones.
- [Cancelar recordatorios al completar puede sorprender si se marca por error] → la web avisa en la notificación de cuántos recordatorios se cancelaron; reabrir no los restaura (decisión de spec).
- [Profundidad ilimitada en móvil] → el árbol indenta poco y la página de elemento es el modo principal de navegar en pantallas estrechas.

## Migration Plan

Una migración EF Core aditiva (`AddAreasAndTasks`): tablas nuevas y columnas nulas en `reminders` y `notes`. Sin transformación de datos. Rollback: revertir la migración; los datos de ámbitos y tareas se pierden, notas y recordatorios no.
