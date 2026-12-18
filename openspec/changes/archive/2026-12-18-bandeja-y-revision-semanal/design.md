## Context

Las capturas externas ya existen: `TelegramCaptureService` crea notas, marcadores o tareas (y registra un `TelegramCapture`), y `QuickCaptureCommandHandler` crea notas para el Atajo de iOS. Ninguna deja marca de que lo creado está sin revisar. El briefing diario ya resuelve un envío periódico por usuario (`BriefingSweepHostedService` cada 15 min, `User.IsBriefingDue`, `BriefingLastResolvedOn`) y «Hoy» ya tiene las acciones rápidas de tareas (completar, «Para mañana»).

## Goals / Non-Goals

**Goals:**
- Una marca de bandeja barata en notas y tareas, sin tabla nueva.
- Reutilizar las operaciones existentes (mover de elemento, convertir, borrar, completar, «Para mañana») en vez de duplicarlas.
- Aviso semanal sobre el mismo barrido que el briefing.

**Non-Goals:**
- Historial de revisiones (solo la última).
- Bandeja para capturas desde la web o el asistente.

## Decisions

### D1. Marca `InboxOrigin` nullable en `Note` y `WorkTask`

Una columna `inbox_origin` (null = fuera de la bandeja; `telegram` | `atajo` = en la bandeja) en `notes` y en tareas, más `captured_at` implícito en `FechaCreacion`. Métodos de dominio `PutInInbox(origin)` y `LeaveInbox()`. La migración añade la columna a null: lo existente queda fuera, como pide la spec.

- *Alternativa descartada:* tabla `inbox_entries` polimórfica. Obliga a sincronizarla con cada borrado y a un join por tipo; la columna se borra con la fila.
- *Alternativa descartada:* reutilizar `TelegramCapture`. No cubre el Atajo y desaparece la marca al convertir.

Índice parcial `WHERE inbox_origin IS NOT NULL` por `user_id` en ambas tablas para la consulta y el contador.

### D2. Quién pone y quita la marca

- `TelegramCaptureService.CreateNoteAsync` y la creación de tarea de la captura llaman a `PutInInbox(Telegram)`. La conversión desde el bot crea el nuevo elemento también con la marca (la spec lo mantiene en la bandeja); el cambio de elemento desde el bot no la toca; deshacer borra el elemento, y con él la marca.
- `QuickCaptureCommandHandler` llama a `PutInInbox(Atajo)`.
- Las acciones de la bandeja llaman a `LeaveInbox()`. Mover el elemento desde su detalle no la quita (solo editar desde la bandeja procesa), coherente con «Editar una entrada desde su detalle SHALL NOT sacarla».

### D3. API de bandeja

- `GET /api/inbox` → `{ total, items: [{ kind: note|bookmark|snippet|task, id, title, excerpt, areaPath, origin, capturedAt }] }`, unión de notas y tareas en la bandeja ordenada por `FechaCreacion` ascendente. Sin paginación: la bandeja se vacía; `ponytail:` límite de 200 entradas, paginar si alguien lo alcanza.
- `GET /api/inbox/count` → `{ total }` para el contador de la navegación (barato, se pide al cargar y tras cada acción).
- `POST /api/inbox/{kind}/{id}/processed` → `LeaveInbox()`.
- `POST /api/inbox/{kind}/{id}/area` `{ areaId | null }` → reutiliza el comando de mover (nota o tarea) y después `LeaveInbox()`.
- `POST /api/inbox/note/{id}/to-task` `{ areaId }` → reutiliza la conversión nota→tarea que ya usa la captura de Telegram, extraída a un servicio de aplicación compartido; la tarea nueva sin marca.
- Borrar usa los `DELETE` existentes de notas y tareas.

Comandos CQRS por acción en `Features/Inbox`, cada uno comprobando la propiedad igual que el resto (lo ajeno = 404).

### D4. Consulta de revisión

`GET /api/review` en la zona horaria del usuario, reutilizando las consultas de «Hoy» para vencidas y añadiendo un rango de 7 días (hoy + 6). Notas en curso/pausa ordenadas por `StatusChangedAt` ascendente. Devuelve `lastCompletedAt`. `POST /api/review/complete` guarda `User.WeeklyReviewLastCompletedAt = now`.

### D5. Aviso semanal en `User` y en el barrido del briefing

Campos en `User`: `WeeklyReviewReminderEnabled`, `WeeklyReviewReminderDay` (`DayOfWeek`), `WeeklyReviewReminderHour`, `WeeklyReviewReminderLastResolvedWeek` (`DateOnly` del lunes de la semana local resuelta), `WeeklyReviewLastCompletedAt`. `User.IsWeeklyReviewReminderDue(nowUtc)` replica `IsBriefingDue`: activado, día local == elegido, hora local >= elegida, semana no resuelta y sin revisión completada desde el lunes local.

`BriefingSweepHostedService` llama, en el mismo tick y en un `try` propio (un fallo no corta el briefing), a un `WeeklyReviewReminderService.SweepAsync`, que envía con `ITelegramSender` y marca la semana resuelta tanto si envía como si la omite por revisión hecha. Un fallo de envío no marca la semana (se reintenta en el siguiente tick ese mismo día) y se registra sin contenido.

`GET/PUT /api/settings/weekly-review` como el ajuste del briefing, devolviendo también si Telegram está vinculado.

### D6. Front

- `features/inbox`: página `/app/bandeja` con un signal store (`items`, `total`) y acciones; el selector de elemento reutiliza el de notas (búsqueda por nombre con ruta).
- Contador: un `InboxCountStore` en raíz que la navegación lee; se refresca al arrancar, al volver a la pestaña y tras cada acción de la bandeja o la revisión.
- `features/review`: página `/app/revision` con un paso actual en una signal; los pasos reutilizan los componentes de la bandeja y las acciones de tareas de «Hoy».
- Configuración: sección junto al briefing con interruptor, día y hora.

## Risks / Trade-offs

- [La conversión nota→tarea vive hoy dentro de `TelegramCaptureService`] → extraerla a un servicio compartido antes de reutilizarla; los tests de captura cubren que no cambia.
- [Contador desactualizado si llega una captura con la web abierta] → se acepta; se refresca al volver a la pestaña. Sin push en tiempo real.
- [Un aviso semanal puede llegar hasta 15 min tarde] → igual que el briefing; la spec promete «a esa hora o después».

## Migration Plan

Una migración EF Core: columna `inbox_origin` nullable y su índice parcial en notas y tareas; columnas del aviso semanal en usuarios con el aviso desactivado. Sin datos que transformar; reversible quitando las columnas.

## Open Questions

Ninguna bloqueante. Supuestos tomados: la semana local va de lunes a domingo; la revisión no tiene pasos configurables; las tareas creadas por Telegram entran en la bandeja aunque ya tengan elemento.
