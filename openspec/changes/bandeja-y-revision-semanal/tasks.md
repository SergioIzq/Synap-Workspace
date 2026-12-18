## 1. Backend (back)

- [ ] 1.1 Dominio: `InboxOrigin` (`Telegram`, `Atajo`) y `PutInInbox`/`LeaveInbox` en `Note` y `WorkTask`, con tests unitarios
- [ ] 1.2 Dominio: campos del aviso semanal y de última revisión en `User`, `SetWeeklyReviewReminder` e `IsWeeklyReviewReminderDue`, con tests de día, hora, semana resuelta y revisión ya hecha
- [ ] 1.3 Persistencia: mapeo EF Core, índices parciales y migración (lo existente queda fuera de la bandeja, aviso desactivado)
- [ ] 1.4 Captura: `QuickCaptureCommandHandler` y `TelegramCaptureService` (creación y conversión desde el bot) marcan la bandeja; tests de captura actualizados
- [ ] 1.5 Extraer la conversión nota→tarea de `TelegramCaptureService` a un servicio compartido sin cambiar su comportamiento
- [ ] 1.6 Bandeja: consulta y contador (`GET /api/inbox`, `GET /api/inbox/count`) con tests de orden, total y aislamiento entre usuarios
- [ ] 1.7 Bandeja: acciones procesada, poner en elemento y convertir en tarea, con tests de integración (incluido lo ajeno como inexistente)
- [ ] 1.8 Revisión: `GET /api/review` (pasos, recuentos, exclusión de archivados, última revisión) y `POST /api/review/complete`, con tests
- [ ] 1.9 Aviso: `GET/PUT /api/settings/weekly-review` y `WeeklyReviewReminderService` llamado desde el barrido del briefing en su propio `try`, con tests de envío único por semana, omisión tras revisión y fallo sin marcar la semana

## 2. Frontend (front)

- [ ] 2.1 Servicios HTTP y modelos de bandeja, revisión y ajuste del aviso
- [ ] 2.2 `InboxCountStore` en raíz y contador en la navegación lateral y la barra inferior, refrescado al arrancar, al volver a la pestaña y tras cada acción
- [ ] 2.3 Página `/app/bandeja`: lista, acciones de procesar (procesada, elemento, convertir, borrar) y estado vacío
- [ ] 2.4 Página `/app/revision`: pasos con avance y retroceso, acciones por paso y «Revisión completada» que lleva a «Hoy»
- [ ] 2.5 Configuración: sección del aviso semanal junto al briefing, con aviso si falta Telegram vinculado
- [ ] 2.6 Tests de los stores y de las páginas nuevas; `npm run build` en verde
