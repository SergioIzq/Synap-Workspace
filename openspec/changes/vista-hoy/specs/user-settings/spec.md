## MODIFIED Requirements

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
