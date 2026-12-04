## 1. Backend (back)

- [x] 1.1 `ai-service`: endpoint `POST /capture/classify` (D1) con salida JSON validada por Pydantic y tests con el proveedor simulado (tarea, nota, elemento fuera de lista, JSON inválido)
- [x] 1.2 `ai-service`: endpoint `POST /transcribe` con Whisper de Groq y la clave del usuario (D5), con tests de éxito, fallo del proveedor y transcripción vacía
- [x] 1.3 `AiServiceClient`: métodos `ClassifyCaptureAsync` y `TranscribeAsync`, con errores mapeados a resultados sin excepciones
- [x] 1.4 Dominio y persistencia: entidad y tabla `capturas_telegram` con índice único `(chat, update_message_id)` y migración EF (D3)
- [x] 1.5 `ITelegramSender`: `EditAsync` con botones opcionales y `DownloadFileAsync` (D5, D6); el controlador mapea `message_id`, `voice` y los adjuntos no admitidos
- [x] 1.6 Captura de texto en `ProcessTelegramUpdateCommand`:
  - Marcador directo, clasificación, creación de tarea o nota con fecha límite y recordatorio, tarea sin elemento como nota, y caída a nota sin clasificar.
  - Respuesta con `CaptureMessage` (D7).
  - Tests: chat no vinculado, comandos intactos, sin clave, proveedor caído, reintento idempotente.
- [x] 1.7 Captura de voz: límite de 5 minutos, descarga, transcripción y mismo camino que el texto; sin clave o con transcripción fallida no se crea nada. Tests de cada caso
- [x] 1.8 Botones `cap:*`:
  - Convertir nota ↔ tarea con elección de elemento, cambiar elemento con los 8 recientes más «Sin elemento» para notas, y deshacer.
  - Los botones quedan inertes si lo creado ya no existe o el chat no es el vinculado.
  - Tests de cada acción y de los casos inertes.
- [x] 1.9 Build y tests en verde (`dotnet build`, `dotnet test`, tests de `ai-service`) y prueba manual con el bot en local: texto, enlace, voz y los tres botones
