## Context

- **Webhook de Telegram.** Ya existe y procesa cada actualización en `ProcessTelegramUpdateCommand`: `/start <código>`, `/briefing` y pulsaciones de botones de recordatorios (`ReminderMessage.Parse`). Cualquier otro texto recibe `UnknownCommandMessage`. El controlador solo mapea texto y callbacks: hoy se ignoran voz y adjuntos.
- **`ITelegramSender`.** Envía mensajes con botones y edita texto, pero al editar quita los botones. No descarga ficheros.
- **Asistente.** El bucle de agente (`AssistantAgent` + `/llm/step` de `ai-service`) sabe crear notas y recordatorios, pero no tareas. Exige un modelo con soporte de acciones y hasta 4 consultas.
- **`ai-service`.** Ya llama a Groq con la clave de cada usuario (BYOK).
- **Notas, tareas y recordatorios.** Notas y tareas tienen sus comandos de creación con validación. Los recordatorios ya pueden ligarse a una nota o a una tarea.

## Goals / Non-Goals

**Goals:**
- Que una captura sea rápida y predecible: una sola consulta de clasificación y la creación con los comandos existentes.
- Deshacer y corregir sin perder nada, y que la misma actualización de Telegram nunca cree dos veces.

**Non-Goals:**
- Reutilizar el bucle de agente del asistente.
- Una cola o procesamiento en segundo plano.
- Cambios en el front.

## Decisions

### D1. Clasificación con una consulta estructurada, no con el agente
Se añade un endpoint `POST /capture/classify` en `ai-service`, que hace una sola llamada a Groq en modo JSON con el modelo elegido por el usuario.
- **Recibe:** el texto, los elementos no archivados del usuario (id y ruta, como mucho 40, los más recientes), la fecha y hora actuales en su zona horaria, y la zona.
- **Devuelve:** `{tipo: tarea|nota, titulo, etiquetas[], elemento_id|null, fecha_limite: YYYY-MM-DD|null, recordatorio: {momento_local, texto}|null}`.

El back no se fía de la respuesta:
- descarta un `elemento_id` que no esté en la lista;
- descarta fechas mal formadas;
- solo crea recordatorio si el momento es futuro;
- ante JSON inválido, la captura queda como nota sin clasificar.

Alternativa descartada: el bucle del agente con una herramienta `create_task`. Cuesta hasta 4 consultas, exige un modelo con acciones y su resultado es menos predecible para deshacer o convertir.

### D2. Marcador sin modelo
Un mensaje que es una sola URL se crea con la inferencia de tipo que ya existe en la captura de notas, sin llamar a `ai-service`.

### D3. Registro de capturas
Una tabla nueva `capturas_telegram` guarda: id `bigint`, usuario, chat, `update_message_id` de Telegram, id del mensaje del bot, tipo creado (nota, tarea o marcador), id de lo creado, id del recordatorio o null, estado (activa o deshecha) y fecha.
- Un índice único `(chat, update_message_id)` hace idempotente el reintento de Telegram: si la fila existe, no se crea nada otra vez.
- Los botones llevan `cap:<acción>:<id>` y, para elegir elemento, `cap:e:<id>:<elementoGuid>`; así no pasan de los 64 bytes de `callback_data`. Las acciones son: `t` (a tarea), `n` (a nota), `m` (cambiar elemento), `e` (elemento elegido), `0` (sin elemento) y `u` (deshacer).
- Cada pulsación comprueba que el chat es el vinculado al dueño, que la captura está activa y que lo creado sigue existiendo. Si no, solo contesta al callback.

### D4. Conversión y deshacer con los comandos existentes
- **Convertir:** crear lo nuevo con los comandos de nota o tarea, reasignar el recordatorio (si lo hay) al nuevo destino, borrar el original y actualizar la fila.
- **Deshacer:** borrar lo creado y cancelar su recordatorio, y marcar la fila como deshecha.

Todo en una unidad de trabajo. Los elementos ofrecidos son los 8 no archivados con actividad más reciente (última nota o tarea creada o modificada en ellos) y, en su defecto, por nombre.

### D5. Voz
- El controlador mapea `message.voice`: `file_id` y `duration`.
- Si `duration > 300`, se rechaza sin descargar.
- `ITelegramSender` gana `DownloadFileAsync(fileId)` (`getFile` + descarga, como máximo 20 MB).
- `ai-service` gana `POST /transcribe` (multipart, clave del usuario): llama a Groq con el modelo `whisper-large-v3-turbo` y `language=es`.
- La transcripción entra por el mismo camino que el texto.

### D6. Edición con botones y procesado en línea
- `EditAsync` acepta botones opcionales, para mantener las opciones tras cambiar de elemento o convertir. Sin botones se comporta como hoy.
- El procesado sigue en la petición del webhook: Groq responde en segundos, y D3 cubre el reintento de Telegram si tarda.

### D7. Mensajes y privacidad
Los textos del bot viven en una clase `CaptureMessage` junto a `ReminderMessage`. Los logs llevan usuario, id de captura y motivo, nunca el contenido.

## Risks / Trade-offs

- **[Clasificación errónea]** → los botones corrigen en un toque, y el caso dudoso va a nota (D1).
- **[Modelo que no respeta el JSON]** → validación en el back y caída a nota sin clasificar; nunca se pierde el texto.
- **[Webhook lento con audios largos]** → límite de 5 minutos y procesado idempotente (D3).
- **[Lista de elementos grande en el prompt]** → tope de 40, los más recientes: cada elemento suma unos 30 tokens y la cuota gratuita de Groq se mide en tokens al día.

## Migration Plan

Una migración EF que crea `capturas_telegram`, aplicada al arrancar. Despliegue: el back y `ai-service` juntos, con una PR `develop` → `main`. Vuelta atrás: revertir el merge; la tabla nueva no afecta a nada más.
