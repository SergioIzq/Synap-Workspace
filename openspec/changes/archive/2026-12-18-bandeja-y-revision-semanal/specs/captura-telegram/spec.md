## ADDED Requirements

### Requirement: Lo capturado entra en la bandeja
La nota, marcador o tarea que crea una captura de Telegram SHALL entrar en la bandeja de entrada del usuario (spec `bandeja`). Lo que resulta de convertirla o cambiarla de elemento desde los botones del bot SHALL seguir en la bandeja mientras el usuario no la procese desde la web. Deshacer la captura SHALL sacarla de la bandeja.

#### Scenario: Captura en la bandeja
- **WHEN** un usuario escribe al bot «idea: usar colas para los envíos de correo»
- **THEN** la nota creada aparece en su bandeja

#### Scenario: Convertida desde el bot
- **WHEN** un usuario pulsa «Es una tarea» en una captura y elige «Trabajo»
- **THEN** la tarea creada aparece en su bandeja y la nota original ya no

#### Scenario: Deshecha
- **WHEN** un usuario pulsa «Deshacer» en una captura
- **THEN** lo que creó deja de aparecer en la bandeja
