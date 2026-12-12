## MODIFIED Requirements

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
