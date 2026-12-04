## 1. Frontend (front)

- [x] 1.1 Crear `CompletionSoundService` en `core/services` con la preferencia local `enabled`, `setEnabled` y `play(allDone)` generado con Web Audio API, con fallos silenciosos
- [x] 1.2 Test unitario del servicio: preferencia por defecto activada, se guarda y se lee de `localStorage`, `play` no lanza sin `AudioContext`
- [x] 1.3 Llamar a `play` al marcar un ítem en el detalle de la tarea (`task-detail.page.ts`), con `allDone` si quedan todos marcados; nada al desmarcar
- [x] 1.4 Llamar a `play` al marcar un ítem en la checklist de la lista (`area-tasks.store.ts`, `toggleItem`), con la misma regla
- [x] 1.5 Añadir el interruptor «Sonido al completar» a la tarjeta «Apariencia» de Configuración
- [x] 1.6 Ejecutar `npm run build` y los tests afectados
