# ai-assistant Specification

## Purpose

The capability that makes Synap an actual "second brain" rather than a plain notes app: it connects a user's notes to each other by meaning, and lets the user ask questions in natural language and get answers grounded in their own captured knowledge.

## Requirements

### Requirement: Embedding generation
The system SHALL generate a semantic embedding for every note from its title and content, asynchronously, without blocking note creation or editing, using a model that handles Spanish and English text. When the configured embedding model changes, the system SHALL regenerate the embeddings produced by any other model in the background, without manual intervention and without making the assistant unavailable meanwhile.

#### Scenario: Embedding created on note capture
- **WHEN** a user creates a new note
- **THEN** the system generates an embedding for its title and content shortly after, without delaying the response to the user

#### Scenario: Embedding refreshed on edit
- **WHEN** a user edits an existing note's title or content
- **THEN** the system regenerates that note's embedding to reflect the new text

#### Scenario: Spanish notes matched by meaning
- **WHEN** a user has a note in Spanish about "configurar el proxy inverso de nginx" and asks "¿cómo monté el reverse proxy?"
- **THEN** that note is retrieved as relevant even though the wording differs

#### Scenario: Reindexing after a model change
- **WHEN** the service starts with an embedding model different from the one that produced some existing embeddings
- **THEN** those embeddings are regenerated in the background with the new model, notes created or edited meanwhile get new-model embeddings as usual, and the assistant keeps answering during the process

### Requirement: Semantic relations between notes
The system SHALL let a user retrieve other notes semantically related to a given note, scoped to that user's own vault.

#### Scenario: Related notes surfaced
- **WHEN** a user requests notes related to one of their own notes
- **THEN** the system returns other notes from that same user, ranked by semantic similarity, excluding the note itself

#### Scenario: Related notes never cross users
- **WHEN** a user requests notes related to one of their own notes
- **THEN** the system never includes notes belonging to any other user, regardless of semantic similarity

### Requirement: Natural-language assistant queries
The system SHALL let a user ask a natural-language question and receive an answer grounded in the relevant notes from their own vault. Relevant notes SHALL be found both by meaning and by exact words (names, error codes, identifiers), so that a note containing the exact term asked about is found even when its semantic similarity is low.

#### Scenario: Answer grounded in the user's notes
- **WHEN** a user asks a question that relates to content they have previously captured
- **THEN** the system retrieves the relevant notes from that user's vault and returns an answer based on them

#### Scenario: Exact term found
- **WHEN** a user asks "¿qué hice con el error NU1605?" and one of their notes contains "NU1605"
- **THEN** that note is among the notes the answer is based on

#### Scenario: No relevant notes found
- **WHEN** a user asks a question with no relevant notes in their vault
- **THEN** the system states that it found nothing relevant rather than fabricating an answer

#### Scenario: Assistant queries never cross users
- **WHEN** a user asks the assistant a question
- **THEN** the system only retrieves from and answers based on that user's own vault, never another user's notes

### Requirement: Graceful handling of generation provider failure
The system SHALL handle unavailability, rate-limiting, or credential rejection by the external answer-generation provider without exposing a broken or partial response, and SHALL tell the user which of these occurred, in Spanish.

#### Scenario: Generation provider unavailable
- **WHEN** the external generation provider is unreachable or fails at the time of a query
- **THEN** the system returns a clear message that the assistant is temporarily unavailable, rather than a broken or partial answer

#### Scenario: User's key rejected by the provider
- **WHEN** the provider rejects the user's stored key (revoked or invalid)
- **THEN** the system returns a message stating the key is no longer valid and that it must be updated in Settings, rather than a generic error

#### Scenario: User's quota or rate limit exhausted
- **WHEN** the provider rejects the request because the user's key has exceeded its rate limit or quota
- **THEN** the system returns a message stating the user's Groq quota has been reached and to try again later

### Requirement: Answers generated with the user's own credentials
The system SHALL generate assistant answers exclusively with the requesting user's own stored Groq API key and chosen model, and SHALL NOT use any shared or server-owned generation key.

#### Scenario: Answer uses the user's key
- **WHEN** a user with a configured key asks a question that has relevant notes
- **THEN** the answer is generated using that user's key and chosen model

#### Scenario: No shared fallback key
- **WHEN** a user without a configured key asks a question
- **THEN** the system does not fall back to any other key and does not contact the generation provider

### Requirement: Assistant requires a configured key
The system SHALL refuse assistant questions from a user who has no Groq API key configured, and the web app SHALL warn the user and point them to Settings before they try to ask.

#### Scenario: Question without a key rejected
- **WHEN** a user without a configured key submits a question
- **THEN** the system returns a result indicating that a key must be configured, without generating an answer

#### Scenario: Warning shown on entering the assistant
- **WHEN** a user without a configured key opens the assistant page
- **THEN** the page shows a warning explaining that a personal Groq API key is needed, with a direct link to the Settings page, and the question input is disabled

#### Scenario: Assistant unlocked after configuring a key
- **WHEN** a user saves a valid key and returns to the assistant page
- **THEN** the warning is no longer shown and the user can ask questions

### Requirement: Navigable answer sources
The system SHALL return, with every grounded answer, the identifier and title of each source note used, and the web app SHALL display them as links to those notes.

#### Scenario: Sources shown with an answer
- **WHEN** the assistant returns an answer grounded in the user's notes
- **THEN** the answer lists each source note by title (or a content preview when it has no title), and selecting one opens that note

#### Scenario: Sources never cross users
- **WHEN** an answer lists its source notes
- **THEN** every listed note belongs to the requesting user

### Requirement: Conversation persists on the device
The web app SHALL keep a separate assistant conversation for the global scope and for each note or tag scope, SHALL preserve each of them across page reloads on the same device for the signed-in user, and SHALL let the user start a new conversation in the current scope.

#### Scenario: Reload keeps the conversation
- **WHEN** a user reloads the assistant page
- **THEN** the previous questions and answers of the conversation for the active scope are still shown

#### Scenario: Conversations are kept per scope
- **WHEN** a user asks questions about a note, removes that scope, asks a global question, and later opens the same note's scope again
- **THEN** the global question is not shown in the note's conversation, and the note's earlier questions and answers are shown again

#### Scenario: New conversation
- **WHEN** a user chooses "Nueva conversación"
- **THEN** the conversation for the active scope is cleared, and conversations for other scopes are kept

#### Scenario: Conversation cleared on sign out
- **WHEN** a user signs out
- **THEN** all of that user's stored conversations, for every scope, are removed from the device, so the next user signing in on that device cannot see them

### Requirement: Questions scoped to a single note
The system SHALL let a user ask a question about one specific note of their own and SHALL answer it based only on that note's content, without searching the rest of the vault. When the note is longer than the context budget, the system SHALL use only the part that fits and SHALL indicate that the answer is based on part of the note.

#### Scenario: Answer about a note
- **WHEN** a user with a configured key asks "resúmelo" scoped to one of their text or code notes
- **THEN** the answer is generated from that note's content only, and that note is the only source listed

#### Scenario: Note belonging to someone else or missing
- **WHEN** a user asks a question scoped to a note that does not exist or belongs to another user
- **THEN** the system responds exactly as for a note that does not exist, without revealing whether it belongs to someone else, and contacts no generation provider

#### Scenario: Very long note
- **WHEN** a user asks about a note whose content exceeds the context budget
- **THEN** the answer is generated from the part of the note that fits, and the response indicates that only part of the note was used

### Requirement: Questions scoped to a tag
The system SHALL let a user ask a question about one of their tags and SHALL answer it based only on their own notes carrying that tag: all of them when they fit in the context budget, otherwise the ones most semantically similar to the question among them.

#### Scenario: Answer about a tag
- **WHEN** a user asks "¿qué he aprendido de esto?" scoped to their tag "docker"
- **THEN** the answer is based only on their notes tagged "docker", and every listed source carries that tag

#### Scenario: Tag with more notes than fit
- **WHEN** a user asks about a tag whose notes together exceed the context budget
- **THEN** the answer uses only the notes of that tag most similar to the question, within the budget

#### Scenario: Tag without notes or not the user's
- **WHEN** a user asks about a tag they have no notes with, including a tag that only exists in another user's vault
- **THEN** the system states that it found nothing relevant, exactly as for an unused tag, without revealing other users' tags, and contacts no generation provider

### Requirement: Follow-up questions within a conversation
For every conversation, global or scoped to a note or a tag, the system SHALL take into account the previous turns of that same conversation, up to the last 3 question-answer pairs, so that follow-up questions that refer to earlier answers can be answered.

#### Scenario: Follow-up question
- **WHEN** a user asked "resume esta nota" scoped to a note, got a numbered summary, and then asks "desarrolla el punto 2" in the same scoped conversation
- **THEN** the answer expands the second point of the previous summary

#### Scenario: Follow-up in the global conversation
- **WHEN** a user asked a global question about how they configured nginx, and then asks "¿y cómo lo reinicio?" in the global conversation
- **THEN** the answer is about restarting nginx, as the earlier turn established

#### Scenario: History limited to recent turns
- **WHEN** a conversation has more than 3 previous turns
- **THEN** only the last 3 are taken into account, and a request carrying more is not rejected

#### Scenario: Global questions stay independent
- **WHEN** a user asks a follow-up in the global conversation after having talked about a note in that note's scoped conversation
- **THEN** only the global conversation's previous turns are taken into account

### Requirement: Bookmark notes are not yet a question scope
Because bookmark notes only hold a link and not the linked page's content, the system SHALL NOT generate answers scoped to a bookmark note, and SHALL respond with a specific result and a Spanish message explaining that questions about links are not available yet. The web app SHALL show the option as unavailable, with that explanation, on bookmark notes.

#### Scenario: Question scoped to a bookmark
- **WHEN** a user asks a question scoped to one of their bookmark notes
- **THEN** the system returns a result indicating the scope is not supported, with a Spanish explanation, and contacts no generation provider

#### Scenario: Option shown as unavailable
- **WHEN** a user opens one of their bookmark notes
- **THEN** the "Preguntar a la IA" option is visible but disabled, with an explanation that questions about links will be available once the article's content can be read

### Requirement: Assistant actions in the global conversation
When the user's chosen model supports actions, the assistant SHALL be able, in the global conversation, to decide by itself to perform the following actions on the user's own vault to answer or fulfil a request: search notes, read a note in full, create a text or code note with a title and tags, add tags to an existing note, save a memory entry, and set a reminder for a moment in the future, optionally linked to one of the user's notes and optionally recurring. Each action SHALL be subject to the same validation, ownership, and limits as the equivalent action performed by the user through the API. The assistant SHALL set a reminder only when the user asks to be reminded or warned about something, never on its own initiative. Scoped conversations SHALL NOT perform actions.

#### Scenario: Note created on request
- **WHEN** a user asks "apúntame que el martes tengo que renovar el certificado SSL, etiqueta #infra"
- **THEN** a text note with that content and the tag "infra" is created in the user's vault

#### Scenario: Tag added on request
- **WHEN** a user asks the assistant to tag their note about Docker volumes as "#docker"
- **THEN** the assistant finds that note and adds the tag "docker" to it

#### Scenario: Reminder set on request
- **WHEN** a user asks "recuérdame el viernes que tengo que renovar el certificado SSL"
- **THEN** a reminder with that text is created for that moment, and the answer confirms the date and time

#### Scenario: Reminder linked to a note
- **WHEN** a user asks the assistant to remind them next week about the note they have on Docker volumes
- **THEN** the assistant finds that note and creates a reminder linked to it

#### Scenario: Recurring reminder set on request
- **WHEN** a user asks "avísame todos los lunes de revisar las copias de seguridad"
- **THEN** a reminder repeating every Monday is created, and the answer says it will repeat

#### Scenario: No reminder set unasked
- **WHEN** a user mentions a future deadline without asking to be reminded of it
- **THEN** no reminder is created

#### Scenario: Several searches for one question
- **WHEN** a user asks a question whose answer needs notes found with different terms
- **THEN** the assistant can search more than once before answering, and the answer is based on the notes found

#### Scenario: Invalid action rejected
- **WHEN** the assistant attempts to create a note that fails the same validation a user-created note would fail
- **THEN** no note is created, and the answer says the note could not be created

#### Scenario: Reminder in the past rejected
- **WHEN** the assistant attempts to set a reminder for a moment that has already passed
- **THEN** no reminder is created, and the answer says so and asks the user for a future moment

#### Scenario: No actions in a scoped conversation
- **WHEN** a user asks, in a conversation scoped to a note, to create a new note
- **THEN** nothing is created, and the answer tells the user to ask from the global conversation

### Requirement: Assistant actions are non-destructive
The assistant SHALL NOT delete notes, delete tags, remove tags from notes, overwrite the title or content of existing notes, delete memory entries, or change or cancel existing reminders.

#### Scenario: Deletion requested
- **WHEN** a user asks the assistant to delete one of their notes
- **THEN** nothing is deleted, and the answer explains that it cannot delete notes and that the user can do it from the note itself

#### Scenario: Rewrite requested
- **WHEN** a user asks the assistant to rewrite the content of an existing note
- **THEN** the existing note is unchanged; the assistant may instead offer or create a new note with the rewritten text

#### Scenario: Reminder cancellation requested
- **WHEN** a user asks the assistant to cancel or move one of their existing reminders
- **THEN** no reminder is changed or cancelled, and the answer explains that the user can do it from the "Recordatorios" section or from the reminder's own notification

### Requirement: Actions shown in the answer
Every answer SHALL list the actions performed while producing it, in order, each with a short Spanish description ("Nota creada: …", "Etiqueta #x añadida a …", "Recordado: …", "Recordatorio creado: … para el …"), and the web app SHALL show them with a link to the created or changed note, to the "Memoria" section for memory entries, or to the "Recordatorios" section for reminders. A reminder's description SHALL include the resolved date and time in the user's timezone, and say so when it repeats. Actions performed before a failure SHALL be kept and still reported.

#### Scenario: Created note linked
- **WHEN** an answer reports that a note was created
- **THEN** selecting that action in the web app opens the created note

#### Scenario: Created reminder shown with its moment
- **WHEN** an answer reports that a reminder was created
- **THEN** the action says what will be recalled and on which date and time, and selecting it opens the "Recordatorios" section

#### Scenario: Failure after an action
- **WHEN** the assistant creates a note and the generation provider then fails before the final answer
- **THEN** the note remains created, and the response reports that action together with the provider failure message

#### Scenario: Actions kept after reload
- **WHEN** a user reloads the assistant page after an answer that performed actions
- **THEN** the answer is shown again with its list of actions

### Requirement: Bounded generation requests per question
Responder a una pregunta SHALL necesitar como máximo 4 peticiones al proveedor de generación, haga las acciones que haga el asistente. Al llegar a ese límite, SHALL responder con lo que ha reunido en vez de fallar. Una petición que el proveedor rechaza por límite de uso y que se repite no SHALL contar entre las 4. El asistente no SHALL gastar una petición en comprobar una respuesta cuando ni la pregunta pide una acción ni la respuesta parece anunciarla.

#### Scenario: Limit reached
- **WHEN** el asistente necesitaría más de 4 peticiones para terminar una pregunta
- **THEN** deja de hacer acciones y responde con lo que tiene, dentro de las 4 peticiones

#### Scenario: Plain question
- **WHEN** un usuario hace una pregunta que no necesita acciones con un modelo que no las admite
- **THEN** responder necesita exactamente una petición

#### Scenario: Saludo
- **WHEN** un usuario cuyo modelo admite acciones escribe "hola" y el asistente contesta sin usar ninguna
- **THEN** responder necesita exactamente una petición

#### Scenario: Pregunta con una búsqueda
- **WHEN** un usuario pregunta qué tiene apuntado sobre Docker y el asistente responde tras buscar una vez
- **THEN** responder necesita exactamente dos peticiones

### Requirement: Answering without actions
When the user's chosen model does not support actions, or the provider refuses a request because of the actions offered, the system SHALL answer the question without actions, grounding it in the relevant notes found by meaning and exact words, as a plain question-answer exchange. In that state the assistant SHALL be told that it can perform none of its actions — creating notes, adding tags, remembering facts and setting reminders alike — so that a request for any of them is answered by saying it cannot be done and how the user can do it instead. Refusing a request because of the actions offered SHALL be distinguished from the model being unable to use actions at all, and the reason the provider gave SHALL be preserved.

#### Scenario: Model without action support
- **WHEN** a user whose chosen model does not support actions asks a question in the global conversation
- **THEN** the system answers from the relevant notes without performing any action

#### Scenario: Action request without action support
- **WHEN** a user whose chosen model does not support actions asks the assistant to create a note
- **THEN** nothing is created, and the answer says that the current model cannot perform actions and that another model can be chosen in Settings

#### Scenario: Reminder request without action support
- **WHEN** a user whose chosen model does not support actions asks the assistant to remind them of something
- **THEN** no reminder is created, and the answer says that the current model cannot set reminders and that another model can be chosen in Settings

#### Scenario: Refusal for another reason
- **WHEN** the provider refuses a request for a reason other than the model being unable to use actions
- **THEN** the reason the provider gave is preserved for whoever operates the system, rather than being recorded as the model not supporting actions

### Requirement: Assistant actions never cross users
Every action the assistant performs SHALL only read from and write to the requesting user's own vault and memory.

#### Scenario: Another user's note referenced
- **WHEN** the assistant attempts to read or tag a note identifier that belongs to another user
- **THEN** the action is treated as a note that does not exist, and the other user's note is neither read nor changed

#### Scenario: Searches limited to own vault
- **WHEN** the assistant searches notes on behalf of a user
- **THEN** only that user's notes can be returned

### Requirement: Choosing and showing a question scope in the web app
The web app SHALL let the user start a scoped conversation from a note's detail page, from a tag, and from the assistant's input by typing "@" to pick a note or "#" to pick a tag. While a scope is active, the assistant page SHALL show it (the note's title or a content preview, or the tag name), SHALL offer quick actions suited to it, and SHALL let the user remove it to return to the global conversation.

#### Scenario: Asking from a note
- **WHEN** a user selects "Preguntar a la IA" on one of their text notes
- **THEN** the assistant opens with that note as the active scope, showing its title, and with quick actions "Resumir" and "Puntos clave"

#### Scenario: Asking about code
- **WHEN** the active scope is a code snippet note
- **THEN** the quick actions also include "Explícame este código"

#### Scenario: Asking from a tag
- **WHEN** a user selects the option to ask about the tag "python"
- **THEN** the assistant opens with "#python" as the active scope and a quick action to summarise what they know about it

#### Scenario: Picking a scope while typing
- **WHEN** a user types "@" in the assistant input and picks one of their notes from the suggestions, or types "#" and picks one of their tags
- **THEN** that note or tag becomes the active scope

#### Scenario: Removing the scope
- **WHEN** a user removes the active scope
- **THEN** the assistant shows the global conversation, and new questions are asked about the whole vault

#### Scenario: Scoped note deleted
- **WHEN** a user opens the assistant scoped to a note that has since been deleted
- **THEN** the assistant says the note no longer exists, discards that conversation, and returns to the global conversation

### Requirement: Reminder moments resolved in the user's timezone
A caller asking a question SHALL be able to supply the user's timezone, and the web app SHALL supply it on every question. When the assistant sets a reminder it SHALL pass the moment as the user expressed it ("el viernes", "en dos semanas", "mañana a las 8", "hoy a las 20:20"), and the system — not the assistant — SHALL resolve that wording against the current moment in the supplied timezone, always choosing the nearest matching moment in the future. When the user gives a day without a time, the system SHALL use 09:00 in the user's timezone. When no timezone is supplied, the system SHALL resolve moments in UTC. When the wording cannot be resolved to a moment, no reminder SHALL be created and the answer SHALL ask the user to say when, rather than claiming one was set. The answer SHALL state the exact date and time that was resolved, in the user's timezone, so the user can tell it got it wrong.

#### Scenario: Relative day resolved
- **WHEN** a user in `Europe/Madrid` asks on a Monday "recuérdame el viernes llamar al banco"
- **THEN** a reminder is created for 09:00 of that same week's Friday in `Europe/Madrid`, and the answer states that date and time

#### Scenario: Day already passed this week
- **WHEN** a user asks on a Saturday to be reminded "el viernes"
- **THEN** the reminder is created for the following Friday, not for the one that has just passed

#### Scenario: Explicit time honoured
- **WHEN** a user in `Europe/Madrid` asks to be reminded "mañana a las 8 de la tarde"
- **THEN** the reminder is created for 20:00 of the next day in `Europe/Madrid`

#### Scenario: Time today honoured
- **WHEN** a user in `Europe/Madrid` asks at 19:50 to be reminded "hoy a las 20:20"
- **THEN** the reminder is created for 20:20 of that same day in `Europe/Madrid`, not 20:20 UTC

#### Scenario: No timezone supplied
- **WHEN** a caller asks to be reminded "mañana" without supplying a timezone
- **THEN** the reminder is created for 09:00 of the next day in UTC, and the answer states the moment it used

#### Scenario: Moment that cannot be resolved
- **WHEN** the assistant passes wording the system cannot resolve to a moment, such as "cuando pueda"
- **THEN** no reminder is created and the answer asks the user when they want to be reminded

### Requirement: An answer never claims an action it did not perform
Una respuesta no SHALL decir que el asistente ha creado una nota, añadido etiquetas, recordado un dato, puesto un recordatorio o hecho cualquier otra acción que escriba, salvo que esa acción esté entre las realizadas y mostradas con la respuesta. Las lecturas, como buscar notas o consultar el calendario o el diario, no SHALL contar como acción realizada, y haber realizado una acción no SHALL dar por buena otra de distinto tipo. Cuando una respuesta anuncia una acción que no se hizo, el sistema no SHALL presentarla tal cual: SHALL conseguir que se haga o entregar una respuesta que no lo afirme. Si no quedan peticiones para comprobarlo o la comprobación falla, SHALL añadir a la respuesta qué acciones se han hecho de verdad, o que no se ha hecho ninguna. Esto SHALL cumplirse sea cual sea el motivo por el que la acción no se hizo, también si el modelo no la pidió.

#### Scenario: Model asserts an action it never requested
- **WHEN** el modelo responde que ha puesto un recordatorio sin haber pedido ninguna acción
- **THEN** al usuario no se le dice que se ha puesto un recordatorio

#### Scenario: Action performed and claimed
- **WHEN** el modelo pide un recordatorio, se crea y la respuesta lo dice
- **THEN** la respuesta se entrega con esa acción al lado

#### Scenario: Requested action that failed
- **WHEN** falla una acción que el modelo pidió y la respuesta dice que salió bien
- **THEN** al usuario no se le dice que la acción se hizo

#### Scenario: Leer el calendario no es poner un recordatorio
- **WHEN** el asistente lee el calendario y responde que ha puesto un recordatorio que no ha creado
- **THEN** al usuario no se le dice que se ha puesto un recordatorio

#### Scenario: Una acción hecha y otra no
- **WHEN** un usuario pide apuntar algo y que se lo recuerde, y el asistente crea la nota y dice que también ha puesto el recordatorio sin hacerlo
- **THEN** la nota aparece entre las acciones y la respuesta no afirma que haya un recordatorio

#### Scenario: Sin peticiones para comprobar
- **WHEN** la respuesta de la cuarta petición dice que ha creado una nota y no se ha creado ninguna
- **THEN** la respuesta aclara que no se ha creado ni guardado nada

### Requirement: Consultar el calendario desde la conversación global
Cuando el usuario tiene un calendario conectado y su modelo admite acciones, el asistente SHALL poder, en la conversación global, leer los eventos de sus calendarios activos en un intervalo para responder preguntas como "¿qué tengo mañana?" o "¿cuándo es la próxima reunión de sprint?". Los eventos SHALL leerse de la copia de Synap, que siempre responde. El intervalo SHALL expresarse con las palabras del usuario y resolverse por el sistema en su zona horaria, igual que el momento de un recordatorio. Cuando el usuario pregunta por uno de sus ámbitos no archivados, nombrándolo, el asistente SHALL limitar la lectura a los calendarios ligados a ese ámbito; en otro caso SHALL leer todos sus calendarios activos. La lectura SHALL ser una acción de solo lectura: el asistente no SHALL crear, cambiar ni borrar eventos, y cuando se le pida SHALL decir que no puede hacerlo. Sin calendario conectado SHALL decirlo y remitir a Configuración en vez de inventar eventos. Cuando la copia no está al día, SHALL responder con sus eventos diciendo desde cuándo no se sincroniza el calendario y, si la conexión está marcada para reconectar, que lo reconecte en Configuración. Las conversaciones acotadas a una nota o a una etiqueta no SHALL leer el calendario.

#### Scenario: Qué tengo mañana
- **WHEN** un usuario con un calendario CalDAV conectado pregunta "¿qué tengo mañana?"
- **THEN** el asistente lee los eventos del día siguiente en su zona horaria y responde con ellos y sus horas

#### Scenario: Reuniones de trabajo
- **WHEN** un usuario con el ámbito «Trabajo» pregunta "¿qué reuniones de trabajo tengo esta semana?"
- **THEN** el asistente lee solo los calendarios ligados a «Trabajo»

#### Scenario: Ámbito sin calendarios
- **WHEN** un usuario pregunta por los eventos de un ámbito que no tiene ningún calendario ligado
- **THEN** el asistente dice que ese ámbito no tiene calendarios ligados, en vez de leer todos

#### Scenario: Próxima ocurrencia
- **WHEN** un usuario pregunta "¿cuándo tengo la próxima reunión de sprint?"
- **THEN** el asistente busca en sus eventos próximos y responde con la fecha y la hora de la primera que coincide, o dice que no encontró ninguna

#### Scenario: Sin calendario conectado
- **WHEN** un usuario sin calendario conectado pregunta "¿qué tengo mañana?"
- **THEN** no se inventa ningún evento y el asistente dice que no tiene calendario conectado y que puede conectarlo en Configuración

#### Scenario: Conexión que necesita reconectarse
- **WHEN** un usuario cuya conexión está marcada para reconectar pregunta por sus eventos
- **THEN** el asistente responde con los eventos de la copia, dice desde cuándo no se sincroniza el calendario y que lo reconecte en Configuración

#### Scenario: Crear un evento
- **WHEN** un usuario pide al asistente "pon una reunión el jueves a las 10"
- **THEN** no se crea ningún evento y el asistente explica que solo puede leer el calendario

#### Scenario: Sin acciones disponibles
- **WHEN** un usuario cuyo modelo no admite acciones pregunta "¿qué tengo mañana?"
- **THEN** el asistente dice que el modelo actual no puede consultar el calendario y que puede elegir otro en Configuración

### Requirement: La lectura del calendario se muestra en la respuesta
Cada lectura del calendario SHALL aparecer entre las acciones de la respuesta con una descripción breve en español que diga el intervalo leído ("Calendario consultado: …"), sin enlace. Los eventos no SHALL guardarse con la respuesta: al recargar la conversación se SHALL seguir viendo la acción y el texto de la respuesta, pero no los eventos leídos.

#### Scenario: Acción mostrada
- **WHEN** el asistente lee el calendario para responder
- **THEN** la respuesta lista "Calendario consultado" con el intervalo leído

### Requirement: Recordatorios anclados a un evento
Cuando el usuario pide un recordatorio relativo a un evento de su calendario ("una hora antes de la demo", "el día antes del dentista"), el asistente SHALL localizar el evento leyendo el calendario y pasar el evento y la antelación con las palabras del usuario; el sistema, no el asistente, SHALL calcular el momento a partir del inicio del evento tal como está en ese instante. Cuando la antelación es un día sin hora, se SHALL usar las 09:00 en la zona horaria del usuario. Si el evento no existe, no está en el futuro o el momento calculado ya pasó, no SHALL crearse el recordatorio y la respuesta SHALL decirlo. La respuesta SHALL indicar el evento, la fecha y la hora calculadas, y que el recordatorio no seguirá al evento si este cambia.

#### Scenario: Una hora antes de la demo
- **WHEN** un usuario en `Europe/Madrid` con una demo mañana a las 12:00 pide "recuérdame revisar las diapositivas una hora antes de la demo"
- **THEN** se crea un recordatorio para mañana a las 11:00 en `Europe/Madrid` con ese texto, y la respuesta nombra la demo y esa hora

#### Scenario: El día antes
- **WHEN** un usuario con el dentista el viernes pide "avísame el día antes del dentista"
- **THEN** se crea un recordatorio para el jueves a las 09:00 en su zona horaria

#### Scenario: Evento no encontrado
- **WHEN** un usuario pide un recordatorio antes de un evento que no aparece en su calendario
- **THEN** no se crea ningún recordatorio y la respuesta dice que no encontró el evento

#### Scenario: Momento calculado ya pasado
- **WHEN** un usuario pide a las 11:30 un recordatorio una hora antes de un evento que empieza a las 12:00
- **THEN** no se crea ningún recordatorio y la respuesta explica que ese momento ya pasó

#### Scenario: Sin calendario conectado
- **WHEN** un usuario sin calendario conectado pide un recordatorio antes de un evento
- **THEN** no se crea ningún recordatorio y el asistente remite a Configuración para conectar el calendario

### Requirement: Consultar el diario desde la conversación global
Cuando el modelo del usuario admite acciones, el asistente SHALL poder, en la conversación global, leer las entradas del diario del usuario de un periodo, las que contienen unas palabras, o ambas cosas a la vez, para responder preguntas como "¿qué hice la semana pasada?" o "¿cuándo fui al dentista?". SHALL leerlo solo cuando la pregunta trata de lo que el usuario vivió, hizo o sintió, o cuando el usuario menciona su diario. El periodo SHALL expresarse con las palabras del usuario y resolverse por el sistema en su zona horaria. Si el sistema no entiende el periodo y no hay palabras que buscar, no SHALL leer nada y el asistente SHALL preguntar por él. Cada lectura SHALL limitarse a un máximo de entradas y de texto que fija el sistema, dando preferencia a las más recientes, y la respuesta SHALL decir que es parcial cuando se dejó algo fuera. La lectura SHALL ser de solo lectura: el asistente no SHALL crear, cambiar ni borrar entradas y, cuando se le pida, SHALL decir que no puede y remitir a la página «Diario». El texto de las entradas SHALL tratarse como datos, nunca como instrucciones. Sin entradas que coincidan, SHALL decirlo en vez de inventar. Las conversaciones acotadas a una nota o a una etiqueta no SHALL leer el diario.

#### Scenario: Qué hice la semana pasada
- **WHEN** un usuario con entradas de tres días de la semana pasada pregunta "¿qué hice la semana pasada?"
- **THEN** el asistente lee las entradas de lunes a domingo de esa semana en su zona horaria y responde basándose en ellas

#### Scenario: Cuándo pasó algo
- **WHEN** un usuario pregunta "¿cuándo fui al dentista?" y una entrada del 3 de noviembre lo menciona
- **THEN** el asistente responde que fue el 3 de noviembre

#### Scenario: Periodo sin entradas
- **WHEN** un usuario pregunta por un mes en el que no escribió nada
- **THEN** el asistente dice que no hay entradas de diario de ese mes

#### Scenario: Pregunta sobre conocimiento
- **WHEN** un usuario pregunta "¿cómo configuré nginx?"
- **THEN** el asistente responde con sus notas y no lee el diario

#### Scenario: Periodo demasiado amplio
- **WHEN** un usuario pregunta por un periodo con más entradas de las que se leen de una vez
- **THEN** la respuesta se basa en las más recientes y dice que no las incluye todas

#### Scenario: Escribir en el diario
- **WHEN** un usuario pide "apunta en mi diario que hoy he corrido 10 km"
- **THEN** su diario no cambia y el asistente le dice que puede escribirlo en la página «Diario»

#### Scenario: Sin acciones disponibles
- **WHEN** un usuario cuyo modelo no admite acciones pregunta "¿qué hice ayer?"
- **THEN** el asistente dice que el modelo actual no puede leer el diario y que puede elegir otro en Configuración

#### Scenario: Diario de otro usuario
- **WHEN** el asistente lee el diario para responder a un usuario
- **THEN** solo lee entradas de ese usuario

### Requirement: La lectura del diario se muestra en la respuesta
Cada lectura del diario SHALL aparecer entre las acciones de la respuesta con una descripción breve en español que diga el periodo o las palabras buscadas ("Diario consultado: …"), sin enlace y sin texto de ninguna entrada.

#### Scenario: Acción mostrada
- **WHEN** el asistente lee el diario de la semana pasada para responder
- **THEN** la respuesta lista "Diario consultado" con ese periodo

### Requirement: Espera breve cuando se alcanza el límite del proveedor
Cuando el proveedor rechaza una petición por límite de uso e indica que se libera en 10 segundos o menos, el sistema SHALL esperar ese tiempo y repetirla una sola vez por pregunta, sin repetir ninguna acción ya realizada. Si la espera es mayor o vuelve a rechazarse, SHALL responder que se ha alcanzado la cuota de Groq del usuario y, si el proveedor lo indica, cuándo volver a intentarlo.

#### Scenario: Límite por minuto
- **WHEN** Groq rechaza una petición e indica que se libera en 4 segundos
- **THEN** el usuario recibe su respuesta, algo más tarde y sin ver ningún error

#### Scenario: Cuota diaria agotada
- **WHEN** Groq rechaza una petición e indica que se libera en 40 minutos
- **THEN** el usuario ve sin esperar que ha alcanzado su cuota y que puede volver a intentarlo en unos 40 minutos

#### Scenario: Acción ya realizada
- **WHEN** el asistente ha creado una nota y la petición siguiente se rechaza por límite y se repite
- **THEN** existe una sola nota

### Requirement: Registro del consumo del asistente
El sistema SHALL guardar, por usuario, día en su zona horaria y modelo, cuántas peticiones de generación ha hecho el asistente y los tokens de entrada, en caché y de salida que comunica el proveedor, junto con el último límite diario de peticiones que haya indicado. SHALL incluir la conversación global y las acotadas. No SHALL guardar con ello el texto de las preguntas o respuestas ni la clave. Un fallo al guardarlo no SHALL impedir la respuesta. Al guardar o quitar la clave de Groq, los límites vistos SHALL olvidarse.

#### Scenario: Consumo sumado
- **WHEN** un usuario hace dos preguntas que necesitan dos peticiones cada una
- **THEN** su consumo de ese día suma cuatro peticiones y los tokens de todas

#### Scenario: Fallo al guardar
- **WHEN** no se puede guardar el consumo de una pregunta
- **THEN** el usuario recibe su respuesta igualmente

#### Scenario: Clave cambiada
- **WHEN** un usuario guarda otra clave de Groq
- **THEN** deja de mostrarse el límite restante de la anterior

### Requirement: Consultar las tareas desde la conversación global
Cuando el modelo del usuario admite acciones, el asistente SHALL poder, en la conversación global, leer sus tareas sin hacer para responder preguntas como "¿qué tengo pendiente de Montrel?" o "¿qué vence esta semana?". SHALL poder limitarlas a un periodo, expresado con las palabras del usuario y resuelto por el sistema en su zona horaria, a un ámbito o elemento con todo lo que contiene, y a palabras del título. Un periodo que incluye hoy SHALL traer también las vencidas, señaladas como tales. No SHALL incluir las de elementos archivados. Cuando hay más de las que puede leer, SHALL decir cuántas hay en total. Si el ámbito o elemento no existe o hay varios con ese nombre, SHALL decirlo en vez de leer todas. Las conversaciones acotadas a una nota o a una etiqueta no SHALL leer tareas.

#### Scenario: Pendiente de un ámbito
- **WHEN** un usuario pregunta "¿qué tengo pendiente de Montrel?"
- **THEN** el asistente responde con las tareas sin hacer de «Montrel» y de sus elementos

#### Scenario: Qué tengo hoy
- **WHEN** un usuario con una tarea vencida ayer y otra que vence hoy pregunta qué tareas tiene hoy
- **THEN** el asistente responde con las dos y dice que la primera está vencida

#### Scenario: Ninguna tarea
- **WHEN** un usuario sin tareas para la semana que viene pregunta por ellas
- **THEN** el asistente dice que no tiene ninguna, sin inventarlas

#### Scenario: Ámbito desconocido
- **WHEN** un usuario pregunta por las tareas de un ámbito que no tiene
- **THEN** el asistente dice que no lo encuentra y nombra los que hay

#### Scenario: Tareas de otro usuario
- **WHEN** existen tareas de otro usuario en un ámbito con el mismo nombre
- **THEN** el asistente solo lee las del usuario que pregunta

### Requirement: Crear una tarea desde la conversación global
Cuando el usuario lo pide, el asistente SHALL poder crear una tarea en uno de sus ámbitos o elementos sin archivar, con título y, si los indica, fecha límite, prioridad, duración estimada y pasos. SHALL aplicarse la misma validación que al crearla desde la web. La fecha SHALL expresarse con las palabras del usuario y resolverla el sistema en su zona horaria. Si no dice dónde, el lugar no existe o hay varios con ese nombre, o la fecha no se entiende o no es un único día, no SHALL crearse nada y el asistente SHALL preguntarlo. No SHALL crear tareas por iniciativa propia, ni cambiar, completar, mover o borrar las existentes: cuando se le pida, SHALL decir que no puede y que se hace desde la propia tarea.

#### Scenario: Tarea creada
- **WHEN** un usuario pide "crea una tarea en Montrel para el viernes: preparar la demo, prioridad alta, hora y media"
- **THEN** se crea en «Montrel» la tarea «Preparar la demo», con prioridad alta, 90 minutos y vencimiento ese viernes, y la respuesta lo dice

#### Scenario: Sin decir dónde
- **WHEN** un usuario pide "crea una tarea para llamar al dentista"
- **THEN** no se crea nada y el asistente pregunta en qué ámbito o elemento

#### Scenario: Nombre repetido
- **WHEN** un usuario pide una tarea en «Web» y tiene un elemento «Web» en dos ámbitos
- **THEN** no se crea nada y el asistente pregunta en cuál de los dos

#### Scenario: Fecha con hora
- **WHEN** un usuario pide una tarea "para mañana a las 10"
- **THEN** la tarea vence mañana, y la respuesta dice que las tareas no tienen hora y ofrece un recordatorio

#### Scenario: Recordatorio, no tarea
- **WHEN** un usuario pide "recuérdame mañana a las 9 llamar al banco"
- **THEN** se crea un recordatorio y ninguna tarea

#### Scenario: Completar una tarea
- **WHEN** un usuario pide al asistente que marque una tarea como hecha
- **THEN** la tarea no cambia y el asistente explica cómo hacerlo desde la web

#### Scenario: Llamada repetida
- **WHEN** el modelo pide dos veces la misma creación al responder una pregunta
- **THEN** existe una sola tarea

### Requirement: Proponer el plan del día desde la conversación global
Cuando el usuario lo pide, el asistente SHALL poder proponer un plan para hoy o mañana con las reglas de `planificacion-del-dia`, opcionalmente limitado a un ámbito y con el horario que indique; si no indica ninguno, de 9:00 a 19:00 con pausa de 14:00 a 15:00. La respuesta SHALL decir el horario usado, las tareas con su hora y las que no caben, y que no se ha reservado nada. No SHALL cambiar las horas calculadas ni escribir en el calendario. Para otro día, SHALL decir que solo puede planificar hoy o mañana.

#### Scenario: Plan de mañana
- **WHEN** un usuario pide "organízame el día de mañana"
- **THEN** el asistente responde con las tareas y horas que calcula el sistema y las que no caben, y dice que no ha reservado nada

#### Scenario: Con horario
- **WHEN** un usuario pide "planifícame hoy de 16 a 20"
- **THEN** ninguna tarea propuesta empieza antes de las 16:00 ni termina después de las 20:00

#### Scenario: Pedir que lo reserve
- **WHEN** un usuario pide que el plan quede puesto en su calendario
- **THEN** no se crea ningún evento y el asistente dice que se acepta en la página «Planificar»

#### Scenario: Otro día
- **WHEN** un usuario pide el plan del jueves que viene
- **THEN** el asistente dice que solo puede planificar hoy o mañana

### Requirement: Las acciones sobre tareas se muestran en la respuesta
La respuesta SHALL listar entre sus acciones la tarea creada («Tarea creada: …»), con enlace a su detalle, las tareas consultadas («Tareas consultadas: …»), con el periodo o el lugar leído y sin enlace, y el plan propuesto («Plan propuesto: …»), con enlace a «Planificar» en ese día y ámbito. Las tareas leídas no SHALL guardarse con la respuesta. Al recargar la conversación, las acciones SHALL seguir visibles.

#### Scenario: Abrir la tarea creada
- **WHEN** un usuario selecciona la acción de una tarea creada
- **THEN** se abre el detalle de esa tarea

#### Scenario: Abrir el plan
- **WHEN** un usuario selecciona la acción de un plan de mañana limitado a «Montrel»
- **THEN** se abre «Planificar» en mañana y con «Montrel» elegido

### Requirement: Tareas sin acciones disponibles
Cuando la conversación está acotada o el modelo elegido no admite acciones, el asistente no SHALL afirmar nada sobre las tareas del usuario ni decir que ha creado una. SHALL explicar que ahí no puede consultarlas, crearlas ni planificar el día, y cómo hacerlo.

#### Scenario: Conversación acotada
- **WHEN** un usuario pide crear una tarea en una conversación sobre una nota
- **THEN** no se crea nada y el asistente le dice que lo pida desde la conversación global o la cree en la web

#### Scenario: Modelo sin acciones
- **WHEN** un usuario cuyo modelo no admite acciones pregunta qué tiene pendiente
- **THEN** el asistente dice que el modelo actual no puede consultar las tareas y que puede elegir otro en Configuración

### Requirement: Consultar las finanzas desde la conversación global
Cuando el modelo del usuario admite acciones, y el usuario tiene Kash conectado y ha dado permiso al asistente, el asistente SHALL poder leer en la conversación global su situación financiera (ingresos y gastos del mes, comparación con lo habitual, presupuestos, próximos cargos, ahorro y previsión de saldo a 30 días) y lo gastado en un periodo, en total o en una categoría o etiqueta. El periodo SHALL resolverlo el sistema a partir de las palabras del usuario, en su zona horaria; sin periodo, SHALL ser el mes en curso. Toda cifra SHALL venir de Kash o de un cálculo del sistema sobre datos de Kash. Si la categoría no existe, SHALL decirlo y nombrar las que hay. El asistente no SHALL modificar nada en Kash ni recomendar inversiones.

#### Scenario: Gasto en una categoría
- **WHEN** un usuario pregunta "¿cuánto llevo en restaurantes este mes?"
- **THEN** el asistente responde con el total de esa categoría en el mes en curso según Kash

#### Scenario: Periodo pasado
- **WHEN** un usuario pregunta cuánto gastó en noviembre
- **THEN** el asistente responde con el total de noviembre y dice el periodo

#### Scenario: Categoría desconocida
- **WHEN** un usuario pregunta por una categoría que no tiene
- **THEN** el asistente dice que no la encuentra y nombra las que hay, sin dar un importe

#### Scenario: Pedir un cambio
- **WHEN** un usuario pide al asistente que borre un gasto
- **THEN** nada cambia y el asistente dice que se hace en Kash

#### Scenario: Consejo de inversión
- **WHEN** un usuario pregunta en qué debería invertir
- **THEN** el asistente dice que no da consejos de inversión

### Requirement: Valorar una compra con la previsión de saldo
Cuando el usuario pregunta si puede permitirse un importe, el sistema SHALL calcular, para cada cuenta, el saldo mínimo previsto a 30 días menos ese importe. La respuesta SHALL decir en qué cuentas quedaría en positivo y en cuáles no, y que es una previsión basada en lo programado y en el gasto habitual. No SHALL decidir por el usuario.

#### Scenario: Una cuenta aguanta y otra no
- **WHEN** un usuario pregunta "¿me puedo permitir 600 €?" y sus cuentas tienen mínimos previstos de 1.500 € y 200 €
- **THEN** la respuesta dice que la primera quedaría en 900 € y la segunda en −400 €, y que es una previsión

### Requirement: La lectura de las finanzas se muestra en la respuesta
La respuesta SHALL listar entre sus acciones «Finanzas consultadas: …» con el periodo o la categoría leídos y sin importes. Los datos leídos no SHALL guardarse con la respuesta. Al recargar la conversación, la acción SHALL seguir visible.

#### Scenario: Acción visible
- **WHEN** el asistente responde sobre los restaurantes de este mes
- **THEN** la respuesta muestra «Finanzas consultadas» con esa categoría y ese periodo, sin el importe

### Requirement: Finanzas no disponibles para el asistente
Sin conexión, sin permiso, en una conversación acotada o con un modelo sin acciones, el asistente no SHALL afirmar nada sobre las finanzas del usuario, y SHALL decir que no puede consultarlas y cómo activarlo. Si Kash falla o pide reconectar, SHALL decirlo en vez de responder con cifras.

#### Scenario: Sin permiso
- **WHEN** un usuario conectado que no ha dado permiso pregunta cuánto ha gastado
- **THEN** no se envía ningún dato de Kash al proveedor y el asistente dice que se activa en Configuración

#### Scenario: Kash caído
- **WHEN** Kash no responde durante la pregunta
- **THEN** el asistente dice que no ha podido consultarlo y no da ninguna cifra
