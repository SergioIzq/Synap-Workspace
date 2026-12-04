## Context

La checklist se marca en dos sitios del `front`: el detalle de la tarea (`task-detail.page.ts`, método `toggle`) y la checklist desplegada de la lista (`area-tasks.store.ts`, método `toggleItem`). Ambos actualizan la lista al momento (optimista) y la deshacen si el servidor falla. Configuración ya tiene una tarjeta «Apariencia» con una preferencia local (tema, `ThemeService` con `localStorage`).

## Goals / Non-Goals

**Goals:** sonido corto al marcar, sonido de «completado» al marcar el último, interruptor local en Apariencia.

**Non-Goals:** sonido al cambiar el estado de la tarea, preferencia sincronizada en el servidor, ficheros de audio.

## Decisions

1. **Un servicio `CompletionSoundService` en `core/services`**, `providedIn: 'root'`, con la señal `enabled` (clave `synap.completion-sound` en `localStorage`, `true` por defecto, mismo patrón y tolerancia a fallos de almacenamiento que `ThemeService`), `setEnabled(value)` y `play(allDone: boolean)`.
2. **Web Audio API sin ficheros.** Un `AudioContext` perezoso, creado en el primer `play` (siempre tras un clic del usuario, así que el navegador lo permite). El corto: dos notas senoidales ascendentes (~0,15 s). El de «completado»: arpegio mayor de tres o cuatro notas (~0,5 s). Cada nota es un `OscillatorNode` con envolvente de `GainNode` (ataque rápido, caída exponencial) para que no haga clic. Alternativa descartada: un `.mp3` en `assets` (añade un fichero y una descarga por algo que se sintetiza en pocas líneas).
3. **Cuándo suena.** En los dos puntos de marcado, tras la actualización optimista: si `done` es `true`, se llama a `play(todosMarcados)` calculado sobre la lista ya actualizada. Suena al momento, sin esperar al servidor; si el servidor rechaza, la marca se deshace como hoy y el sonido ya ha sonado (aceptable: es una respuesta al gesto).
4. **Fallos silenciosos.** Si no existe `AudioContext` o lanza, `play` no hace nada.
5. **Interruptor** con `p-toggleswitch` (ya usado en la app) dentro de la tarjeta «Apariencia».

## Risks / Trade-offs

- [El sonido suena aunque el servidor luego rechace la marca] → poco frecuente y la marca se deshace visiblemente.
- [Molestia en contextos silenciosos] → interruptor en Configuración; el volumen respeta el del sistema.
