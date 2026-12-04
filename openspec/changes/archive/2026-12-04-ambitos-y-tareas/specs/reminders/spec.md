## MODIFIED Requirements

### Requirement: A reminder is an owned text with a due moment
Un recordatorio SHALL pertenecer exactamente a un usuario y constar de un texto no vacío de 500 caracteres como máximo, un momento de vencimiento guardado como instante en UTC, un enlace opcional a una nota o a una tarea de ese usuario —nunca a ambas a la vez— y una recurrencia opcional. El sistema SHALL rechazar un recordatorio cuyo texto esté vacío o sea demasiado largo, cuyo momento no esté en el futuro, o que se ligue a la vez a una nota y a una tarea, con un mensaje claro en español, sin guardar nada.

#### Scenario: Reminder created
- **WHEN** un usuario crea un recordatorio con el texto «Renovar el certificado SSL» para un momento futuro
- **THEN** queda guardado como pendiente para ese usuario con ese texto y ese momento

#### Scenario: Text too long
- **WHEN** un usuario crea un recordatorio con un texto de más de 500 caracteres
- **THEN** el sistema lo rechaza con un mensaje en español que indica la longitud máxima, y no se guarda nada

#### Scenario: Empty text
- **WHEN** un usuario crea un recordatorio cuyo texto está vacío o solo tiene espacios
- **THEN** el sistema lo rechaza y no se guarda nada

#### Scenario: Due moment in the past
- **WHEN** un usuario crea un recordatorio para un momento que ya ha pasado
- **THEN** el sistema lo rechaza con un mensaje en español que explica que el momento debe ser futuro, y no se guarda nada

#### Scenario: Nota y tarea a la vez
- **WHEN** un usuario crea un recordatorio ligado a una nota y a una tarea
- **THEN** el sistema lo rechaza con un mensaje en español y no se guarda nada

### Requirement: A delivered reminder shows its text, its note and its options
El mensaje entregado SHALL contener el texto del recordatorio y, cuando está ligado a una nota, un enlace que abre esa nota en la web; cuando está ligado a una tarea, SHALL contener el título de la tarea, la ruta de ancestros de su elemento (p. ej. «Montrel › ACME › Web») y un enlace que abre la tarea en la web. El mensaje SHALL ofrecer botones para confirmar el recordatorio y para posponerlo y, cuando es recurrente, un botón adicional para cancelar toda la serie.

#### Scenario: Reminder linked to a note
- **WHEN** se entrega un recordatorio ligado a una nota
- **THEN** el mensaje incluye el texto del recordatorio y un enlace que abre esa nota

#### Scenario: Recordatorio ligado a una tarea
- **WHEN** se entrega un recordatorio ligado a la tarea «Enviar presupuesto» del proyecto «Web» del cliente «ACME» en «Montrel»
- **THEN** el mensaje incluye el texto, el título de la tarea, la ruta «Montrel › ACME › Web» y un enlace que abre la tarea, con los mismos botones que cualquier recordatorio

#### Scenario: Free-text reminder
- **WHEN** se entrega un recordatorio sin nota ni tarea
- **THEN** el mensaje incluye el texto del recordatorio y ningún enlace

#### Scenario: Options on a one-off reminder
- **WHEN** se entrega un recordatorio puntual
- **THEN** el mensaje ofrece confirmarlo y posponerlo, y no ofrece cancelar una serie

#### Scenario: Options on a recurring reminder
- **WHEN** se entrega un recordatorio recurrente
- **THEN** el mensaje ofrece confirmar esta repetición, posponerla y cancelar toda la serie

## ADDED Requirements

### Requirement: Recordatorios creados desde una tarea
La web SHALL permitir crear un recordatorio directamente desde el detalle de una tarea, con la tarea ya ligada y su título como texto propuesto. Una tarea SHALL poder tener varios recordatorios a la vez, y sus recordatorios pendientes SHALL verse desde la tarea. La sección «Recordatorios» SHALL mostrar, para cada recordatorio ligado a una tarea, el título de la tarea con un enlace a ella.

#### Scenario: Recordatorio desde una tarea
- **WHEN** un usuario crea un recordatorio desde el detalle de una tarea
- **THEN** el recordatorio queda ligado a esa tarea, aparece en ella y en la sección «Recordatorios» con su título

#### Scenario: Varios recordatorios en una tarea
- **WHEN** un usuario crea un segundo recordatorio en una tarea que ya tiene uno
- **THEN** ambos existen como pendientes en la tarea y cada uno se entrega en su momento

### Requirement: Una tarea borrada deja sus recordatorios en pie
Cuando se borra una tarea con recordatorios, sus recordatorios pendientes SHALL conservarse y seguir entregándose, sin enlace a la tarea.

#### Scenario: Tarea ligada borrada
- **WHEN** un usuario borra una tarea que tenía un recordatorio pendiente
- **THEN** el recordatorio sigue pendiente y se entrega con su texto, sin enlace a la tarea

### Requirement: Completar una tarea cancela sus recordatorios pendientes
Cuando una tarea pasa a «hecha», el sistema SHALL cancelar todos sus recordatorios pendientes, puntuales y recurrentes, de modo que no se entregue ninguno más. Reabrir la tarea SHALL NOT restaurarlos. Archivar el elemento de una tarea SHALL NOT cancelar sus recordatorios.

#### Scenario: Tarea completada con recordatorio
- **WHEN** un usuario marca como hecha una tarea con un recordatorio semanal pendiente
- **THEN** el recordatorio deja de estar pendiente y no se entrega nunca más

#### Scenario: Tarea reabierta
- **WHEN** un usuario vuelve a poner «por hacer» una tarea hecha cuyos recordatorios se cancelaron
- **THEN** la tarea no tiene recordatorios pendientes hasta que cree uno nuevo

### Requirement: Recordatorios ligados a tareas ajenas
Una tarea de otro usuario SHALL tratarse como inexistente al crear o editar un recordatorio.

#### Scenario: Tarea ajena ligada
- **WHEN** se crea un recordatorio con el identificador de una tarea de otro usuario
- **THEN** el sistema lo rechaza como tarea inexistente y no se guarda nada
