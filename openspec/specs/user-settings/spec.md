# user-settings Specification

## Purpose

Lets each user manage their own personal configuration: the Groq API key and model the assistant uses on their behalf, and the personal access token used by the iOS Shortcut.

## Requirements

### Requirement: Store a personal Groq API key
The system SHALL let an authenticated user save their own Groq API key, validating it against Groq before storing it, and SHALL store it encrypted at rest. When validation cannot be completed, the message the user sees SHALL NOT attribute the failure to Groq unless Groq is what failed: a failure to reach or use Synap's own AI service SHALL be reported as such, and SHALL be distinguishable by whoever operates the system from Groq being unreachable.

#### Scenario: Valid key saved
- **WHEN** a user submits a Groq API key that Groq accepts
- **THEN** the system stores it encrypted, associated only with that user, and reports the key as configured

#### Scenario: Invalid key rejected
- **WHEN** a user submits a Groq API key that Groq rejects as invalid
- **THEN** the system does not store it, keeps any previously stored key unchanged, and returns a clear validation error in Spanish

#### Scenario: Groq unreachable during validation
- **WHEN** a user submits a key and Groq cannot be reached to validate it
- **THEN** the system does not store it and tells the user validation could not be completed and to retry later

#### Scenario: AI service unreachable during validation
- **WHEN** a user submits a key and Synap's own AI service cannot be reached, or rejects the request, before Groq is ever contacted
- **THEN** the system does not store it, the message does not blame Groq, and the recorded cause identifies the AI service as what failed

#### Scenario: Key replaced
- **WHEN** a user who already has a stored key submits a new valid key
- **THEN** the system replaces the old key with the new one

### Requirement: Stored key is never disclosed
The system SHALL never return a stored Groq API key in plaintext through any API response or log entry; it SHALL only expose whether a key is configured, a masked form showing at most its last four characters, and when it was last updated.

#### Scenario: Settings read after saving a key
- **WHEN** a user with a stored key requests their settings
- **THEN** the response indicates the key is configured and includes only its masked form and last update date, never the full key

#### Scenario: Keys isolated between users
- **WHEN** any user requests their settings or uses the assistant
- **THEN** the system never reveals or uses another user's key

### Requirement: Remove the personal Groq API key
The system SHALL let a user delete their stored Groq API key.

#### Scenario: Key removed
- **WHEN** a user deletes their stored key
- **THEN** the system erases it and reports the key as not configured, and the assistant becomes unavailable to that user until a new key is saved

### Requirement: Choose the assistant model
The system SHALL let a user with a configured key choose which Groq chat model the assistant uses for them, from the chat models available to their key; when no model is chosen, the server's default model SHALL be used. The list of models SHALL indicate which ones support assistant actions.

#### Scenario: Available models listed
- **WHEN** a user with a configured key requests the list of models
- **THEN** the system returns the chat-capable models Groq exposes for that key, each marked as supporting assistant actions or not

#### Scenario: Model selected
- **WHEN** a user selects a model from the available list
- **THEN** subsequent assistant answers for that user are generated with that model

#### Scenario: Unknown model rejected
- **WHEN** a user selects a model identifier that is not available to their key
- **THEN** the system rejects the selection and keeps the previous choice

#### Scenario: Default model used
- **WHEN** a user has a configured key but never selected a model
- **THEN** the assistant uses the server's default model

#### Scenario: Action support shown in the picker
- **WHEN** a user opens the model selector in the Settings page
- **THEN** models that support assistant actions are marked as such, and choosing one that does not shows that the assistant will only answer questions with it

### Requirement: Settings page in the web app
The web app SHALL provide a Settings page reachable from the main navigation, containing an AI assistant section (Groq key status, save/replace/delete, link to obtain a key, model selector), a "Memoria" section (the user's assistant memory entries), an iOS Shortcut section (personal access token status, generate/regenerate, copy) and an account section (user email).

#### Scenario: Settings reachable from navigation
- **WHEN** an authenticated user opens the main navigation
- **THEN** a "Configuración" entry is present and leads to the Settings page

#### Scenario: Memory section present
- **WHEN** a user opens the Settings page
- **THEN** the "Memoria" section is shown, whether or not a Groq key is configured

#### Scenario: Personal access token generated from the UI
- **WHEN** a user generates or regenerates their personal access token in the Settings page
- **THEN** the plaintext token is shown once with a copy action, and the previous token stops working

#### Scenario: Token not shown again
- **WHEN** a user returns to the Settings page after generating a token
- **THEN** the page shows only whether a token exists and since when, never its value

### Requirement: Sección "Calendario" con conexión CalDAV
La página de Configuración SHALL incluir una sección "Calendario" que muestre si hay un calendario conectado y, si lo hay, la cuenta conectada, desde cuándo, la última sincronización y si necesita reconectarse. Sin calendario conectado SHALL ofrecer conectar un calendario CalDAV con un formulario de URL, usuario y contraseña que explique que conviene una contraseña de aplicación. No SHALL ofrecer conectar Google Calendar. Con un calendario conectado SHALL listar sus calendarios con su color y su nombre, y permitir en cada uno elegir un ámbito entre sus ámbitos no archivados o «Sin ámbito», y activarlo o desactivarlo; también SHALL ofrecer reconectar y desconectar la cuenta, y la desconexión SHALL pedir confirmación. Cuando el usuario no tiene ningún ámbito, el selector SHALL explicarlo y enlazar a la sección «Ámbitos». El estado que muestra la sección SHALL ser el que devuelve la API, y todos los mensajes SHALL estar en español.

#### Scenario: Sin calendario
- **WHEN** un usuario sin calendario conectado abre Configuración
- **THEN** la sección "Calendario" ofrece conectar un calendario CalDAV y no muestra ninguna opción de Google

#### Scenario: Calendario conectado
- **WHEN** un usuario con un calendario CalDAV conectado abre Configuración
- **THEN** la sección muestra la cuenta conectada, desde cuándo, la última sincronización y la lista de sus calendarios, con opciones para reconectar y desconectar

#### Scenario: Clasificar un calendario
- **WHEN** un usuario elige el ámbito «Montrel» para el calendario «Montrel»
- **THEN** el cambio se guarda, y la vista, «Hoy» y el briefing tratan sus eventos como de «Montrel»

#### Scenario: Sin ámbitos
- **WHEN** un usuario sin ningún ámbito abre el selector de un calendario
- **THEN** ve que aún no tiene ámbitos y un enlace a la sección «Ámbitos»

#### Scenario: Desactivar un calendario
- **WHEN** un usuario desactiva un calendario de la lista
- **THEN** la lista lo muestra desactivado y sus eventos dejan de mostrarse

#### Scenario: Conexión recién hecha
- **WHEN** un usuario conecta un calendario CalDAV válido desde la sección
- **THEN** la sección pasa a mostrarlo como conectado con su cuenta, sin recargar la página

#### Scenario: Necesita reconectarse
- **WHEN** la conexión de un usuario está marcada para reconectar
- **THEN** la sección lo indica de forma visible y ofrece reconectar

#### Scenario: Desconexión confirmada
- **WHEN** un usuario pulsa desconectar el calendario
- **THEN** se le pide confirmación antes de desconectarlo

### Requirement: Consultar el consumo del asistente
El sistema SHALL ofrecer a cada usuario el consumo de su asistente en el día actual de su zona horaria: peticiones y tokens por modelo y, si el proveedor lo ha comunicado y sigue vigente, las peticiones diarias que le quedan y su total. Cada usuario SHALL ver solo el suyo. Un límite cuyo momento de renovación ya ha pasado no SHALL presentarse como vigente.

#### Scenario: Consumo de hoy
- **WHEN** un usuario que hoy ha gastado 12 peticiones consulta su consumo
- **THEN** recibe esas 12 peticiones, sus tokens y las que le quedan según Groq

#### Scenario: Sin uso
- **WHEN** un usuario que hoy no ha usado el asistente consulta su consumo
- **THEN** recibe cero peticiones y cero tokens, no un error

#### Scenario: Límite caducado
- **WHEN** el último límite visto ya se ha renovado
- **THEN** no se indica cuántas peticiones quedan

### Requirement: [FRONT] Consumo del asistente en Configuración
Configuración SHALL mostrar, junto a la clave y el modelo, las peticiones y los tokens que el asistente ha gastado hoy y las peticiones que quedan cuando se conozcan. SHALL aclarar que Groq cuenta también otros usos de la misma clave, como la captura. Sin clave guardada, la sección no SHALL mostrarse. Si no se puede cargar, SHALL decirlo sin impedir usar el resto de la página.

#### Scenario: Consumo visible
- **WHEN** un usuario con clave abre Configuración tras usar el asistente
- **THEN** ve las peticiones y los tokens de hoy y las peticiones que le quedan

#### Scenario: Restantes desconocidas
- **WHEN** Groq no ha comunicado ningún límite vigente
- **THEN** ve su consumo de hoy sin ninguna cifra de restantes

#### Scenario: Fallo al cargar
- **WHEN** la consulta del consumo falla
- **THEN** la sección dice que no se ha podido cargar y el usuario puede cambiar la clave y el modelo
