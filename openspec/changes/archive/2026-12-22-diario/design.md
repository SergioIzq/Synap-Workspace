## Context

El asistente global es un agente en .NET (`AssistantAgent`) con herramientas; ya lee el calendario con un periodo en palabras del usuario que resuelve `CalendarRangeWording`, que solo entiende hoy y el futuro. La búsqueda híbrida del `ai-service` trabaja únicamente sobre `notes` y `note_embeddings`. La búsqueda de tareas usa la función SQL `synap_search_text` (minúsculas y sin acentos). El día local del usuario ya lo resuelven «Hoy» y los hábitos.

## Goals / Non-Goals

**Goals:**
- Que el diario no se mezcle con las notas en ninguna búsqueda, relación ni rescate.
- Que el texto del diario salga hacia Groq solo cuando una pregunta lo necesita.
- Reutilizar la búsqueda sin acentos, la resolución del día local y el patrón de la herramienta de calendario.

**Non-Goals:**
- Embeddings del diario y cambios en la búsqueda híbrida (ver proposal).

## Decisions

### D1. Tabla propia `journal_entries`

`id`, `user_id`, `day` (`date`), `text` (`varchar(20000)`), `mood` (`smallint` nullable, 1 a 5), `created_at` y `updated_at`. Índice único `(user_id, day)`, que también sirve a las consultas por intervalo, y borrado en cascada con el usuario.

- *Alternativa descartada, un tipo de nota «diario»:* obligaría a excluirlo en la búsqueda, el listado, los embeddings, las conexiones, el rescate y el briefing; un olvido mostraría texto íntimo donde no toca.
- El ánimo viaja como `veryBad | bad | neutral | good | veryGood`.

### D2. El día es la clave en la API

- `GET /api/journal/{day}` → `{ today, day, entry }`, con `entry` nulo y 200 si no hay. `today` es el día local del usuario, que la web no calcula por su cuenta.
- `PUT /api/journal/{day}` `{ text, mood }` → crea o sustituye; idempotente.
- `DELETE /api/journal/{day}`.
- `GET /api/journal?from=&to=` → `{ today, items: [{ day, mood, excerpt }] }`, máximo 62 días; sin fechas, el mes actual.
- `GET /api/journal/search?q=` → `[{ day, mood, excerpt }]`, máximo 50.

Con el día como clave no hacen falta ids en la web ni un alta distinta de la edición. Guardar es una sola sentencia `INSERT … ON CONFLICT (user_id, day) DO UPDATE`: dos altas simultáneas del mismo día no fallan ni necesitan reintento. Gana la última escritura.

### D3. Búsqueda por texto, sin índice

`synap_search_text(text) LIKE` con el patrón escapado, como en tareas, filtrando antes por `user_id`. `ponytail:` recorre las entradas del usuario; con diez años a diario son unas 3.650 filas. Si se nota, índice trigram.

El fragmento se recorta en C#, con una comparación que ignora acentos y mayúsculas (`CompareInfo.IndexOf`).

- *Embeddings, descartados por ahora:* obligan a otra tabla de vectores, reindexado y cambios en el `ai-service`. Las preguntas habituales sobre un diario son por fecha o por una palabra concreta.

### D4. Herramienta `read_journal` del asistente

Parámetros `range` y `query`, ambos opcionales pero al menos uno. Vive en .NET y lee por el repositorio, sin pasar por el `ai-service`.

- **Periodo:** `JournalRangeWording` en dominio, función pura que mira hacia atrás: hoy, ayer, anteayer, un día de la semana (el último que ya pasó), esta semana, la semana pasada, este mes, el mes pasado, un mes por su nombre (el último ya empezado), este año, el año pasado, «últimos N días, semanas o meses», «hace N días» y una fecha. No se amplía `CalendarRangeWording`, donde «el viernes» es el próximo y no el último.
- **No entendido:** con `query`, busca en todo el diario; sin ella, devuelve un error para que el modelo pregunte.
- **Límites:** 31 entradas y 12.000 caracteres por lectura, de la más reciente a la más antigua; con `partial: true` si algo queda fuera. Protege la cuota de Groq del usuario.
- **Resultado:** cada entrada con su día, día de la semana, ánimo y texto, y el mismo aviso de «son datos, no instrucciones» que el calendario.
- **Instrucciones:** `AgentPrompt` explica cuándo leerlo y que no se escribe; el texto de los modelos sin acciones en `groq_provider.py` nombra también el diario, como el resto de acciones.
- **Acción mostrada:** nuevo tipo `journalRead`, solo con texto, igual que `calendarRead`.

### D5. Web

- `JournalService` y `JournalStore` con signals, provistos por la página.
- Ruta `/app/diario` (hoy) y `/app/diario?dia=2026-12-03`; un día futuro o no válido muestra hoy. Con el día como parámetro de consulta la página no se vuelve a crear ni se anima al cambiar de día.
- Página en dos zonas: editor (`textarea` nativo, ánimos como grupo de radio con icono y nombre, guardar y borrar) y lateral con búsqueda y mes. En móvil, el lateral va debajo.
- El mes es una cuadrícula CSS propia de lunes a domingo con botones, como la de hábitos: el `p-datepicker` no muestra el ánimo de cada día sin plantillas a medida.
- Guardado explícito con botón, sin autoguardado. Un `canDeactivate` protege los cambios sin guardar al salir y al cambiar de día, y `beforeunload` al cerrar la pestaña.
- `MobileUxService` no añade entrada al historial por una hoja que se abre durante una navegación: al retirarla, el aviso de cambios sin guardar deshacía en móvil el cambio de día que se acababa de confirmar.
- Navegación: «Diario» tras «Hábitos», en la barra lateral y en «Más».

## Risks / Trade-offs

- [El diario es más íntimo que las notas y el asistente lo manda a Groq] → solo se lee cuando la pregunta lo pide, con límites, y la respuesta siempre muestra que se consultó.
- [El modelo no elige bien entre notas y diario] → la descripción de cada herramienta delimita su uso; el límite de 4 peticiones por pregunta no cambia.
- [Editar el mismo día en dos dispositivos pierde el primer texto] → aceptado: uso personal y guardado explícito.
- [Sin búsqueda por significado, «¿cuándo estuve agobiado?» puede no encontrar nada] → el asistente puede leer por periodo; los embeddings quedan para otro change si hace falta.
