Seguimiento: SergioIzq/Synap-Workspace#69

## Why

Lo que llega desde fuera (el bot de Telegram y el Atajo de iOS) se guarda al momento, pero nada distingue lo que el usuario ya ha mirado de lo que capturó de pasada: se mezcla con el resto de notas y tareas y se olvida. Tampoco hay un momento fijo para repasar la semana, así que las tareas vencidas y las notas en curso se acumulan sin que nadie las revise.

## What Changes

- **[BACK]** Las notas y tareas creadas por una captura de Telegram y las notas creadas por la captura rápida (Atajo de iOS) entran en la **bandeja de entrada** del usuario. Lo creado desde la web no entra.
- **[BACK]** Consulta de la bandeja (lo pendiente de procesar, lo más antiguo primero, con su número total) y acciones para procesar cada entrada: marcarla como procesada, ponerla en un elemento, convertir una nota en tarea o borrarla. Cualquiera de ellas la saca de la bandeja.
- **[FRONT]** Página «Bandeja» en `/app/bandeja`, en la navegación con un contador de pendientes, con esas acciones en cada entrada.
- **[BACK]** **Revisión semanal guiada**: una consulta con los pasos de la revisión (bandeja, tareas vencidas, tareas de los próximos 7 días y notas en curso o en pausa) y el registro de cuándo se completó por última vez.
- **[FRONT]** Página «Revisión semanal» en `/app/revision`, que recorre los pasos uno a uno con acciones rápidas y termina con «Revisión completada».
- **[BACK]** **Aviso semanal por Telegram**, desactivado por defecto: el usuario elige día de la semana y hora local; el bot envía un mensaje con los recuentos de cada paso y un enlace a la revisión, como mucho uno por semana y nunca si esa semana ya la completó.
- **[FRONT]** Configuración permite activar el aviso y elegir día y hora.

## Scope

- Marca de bandeja en notas y tareas, con migración (lo existente queda fuera de la bandeja).
- API y página de la bandeja y de la revisión semanal.
- Ajuste y envío del aviso semanal por Telegram, con el mismo barrido periódico que el briefing.

## Non-goals

- Nuevos orígenes de captura (correo, otras apps) o adjuntos.
- Resúmenes o temas de la semana generados con IA (el antiguo *weekly-digest* sigue descartado).
- Revisión configurable por el usuario (pasos propios) o por ámbito.
- Otros canales de aviso distintos de Telegram.

## Capabilities

### New Capabilities

- `bandeja`: qué entra en la bandeja de entrada, cómo se consulta y cómo se procesa cada entrada, en API y web.
- `revision-semanal`: los pasos de la revisión guiada, su registro de completada, la página web y el aviso semanal opcional por Telegram con su configuración.

### Modified Capabilities

- `captura-telegram`: lo que crea una captura entra en la bandeja.
- `knowledge-vault`: la captura rápida desde un disparador externo entra en la bandeja.

## Impact

- Repos afectados: `back` y `front`.
- **back:** columna de bandeja en `notes` y en tareas, ajustes del aviso semanal en `User`, migración EF Core; `TelegramCaptureService` y `QuickCaptureCommandHandler`; nuevos endpoints de bandeja y revisión; el barrido de `BriefingSweepHostedService` también resuelve el aviso semanal.
- **front:** dos páginas nuevas, entrada en la navegación con contador y sección en Configuración.
- Sin dependencias nuevas.
