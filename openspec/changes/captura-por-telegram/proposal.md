Seguimiento: SergioIzq/Synap-Workspace#36

## Why

Hoy apuntar algo en Synap exige abrir la web y rellenar un formulario, y eso basta para que no se use: las tareas e ideas llegan en cualquier momento y se pierden. El bot de Telegram ya está vinculado a cada usuario para recordatorios y briefing, pero a cualquier mensaje libre solo responde con un texto genérico. Convertirlo en la puerta de entrada hace que apuntar cueste lo mismo que mandar un mensaje.

## What Changes

- Un mensaje de texto que el usuario envía al bot desde su chat vinculado se convierte en una tarea, una nota o un marcador sin abrir la web.
- Una única consulta al modelo, con la clave Groq del usuario, decide el tipo, el título, el elemento (ámbito) que corresponde entre los suyos, las etiquetas y, si el mensaje la menciona, la fecha límite. Si el usuario pide expresamente que se le avise, también crea un recordatorio.
- Un mensaje que es solo un enlace se guarda como marcador sin consultar al modelo.
- Los mensajes de voz se transcriben con Whisper de Groq, con la clave del usuario, y siguen el mismo camino; el bot muestra la transcripción.
- El bot responde con lo creado y con botones para convertirlo en el otro tipo (nota ↔ tarea), cambiar de elemento o deshacerlo.
- Nada se pierde. Sin clave Groq, o si falla el modelo o la transcripción, el texto se guarda como nota sin clasificar y el bot lo dice. Una tarea sin elemento claro se guarda como nota y se ofrece convertirla eligiendo elemento.
- Los comandos (`/start`, `/briefing`) y los chats no vinculados se comportan como hoy.

## Capabilities

### New Capabilities
- `captura-telegram`: captura de tareas, notas y marcadores desde mensajes de texto y de voz al bot de Telegram, con clasificación automática, respuesta con lo creado y botones para corregir o deshacer.

### Modified Capabilities
_Ninguna._ Las tareas, notas, marcadores y recordatorios se crean con las mismas reglas que ya tienen sus specs (`tareas`, `knowledge-vault`, `reminders`).

## Scope

- Repos afectados: `back` (procesado de mensajes del webhook, clasificación, transcripción en el servicio de IA, botones). `front` no cambia: la vinculación de Telegram y la clave Groq ya se gestionan en Configuración.
- Sustituye la parte de Telegram del change antiguo `voice-capture`.

## Non-goals

- Micrófono en la web y audio en el Atajo de iOS: quedan en `voice-capture`.
- Fotos, documentos y otros adjuntos: el bot responde que aún no los admite.
- Preguntar al asistente desde Telegram ni conversación de varios mensajes: cada mensaje es una captura independiente.
- Crear elementos nuevos desde Telegram, o capturas en grupos de Telegram.

## Impact

- `Synap.Application` amplía el procesado de actualizaciones de Telegram: mensajes libres, voz y nuevas pulsaciones de botones, y añade un servicio de clasificación.
- `ai-service` añade una consulta de clasificación con salida estructurada y un endpoint de transcripción hacia Groq.
- Hay que pedir a Telegram que descargue los audios (`getFile`).
- Sin cambios en la API pública ni en el esquema de datos, salvo lo que el diseño decida para deshacer.
