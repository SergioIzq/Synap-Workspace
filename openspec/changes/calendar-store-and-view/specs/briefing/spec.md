## MODIFIED Requirements

### Requirement: El briefing incluye los eventos del día
Para un usuario con un calendario conectado, el briefing SHALL incluir una sección con los eventos de sus calendarios activos en el día local que se resume, leídos de la copia de Synap, ordenados por hora de inicio, cada uno con su título y su hora local de inicio, o indicando que dura todo el día. Cuando el día tiene eventos de calendarios de Trabajo y de Personal, la sección SHALL agruparlos bajo «Trabajo» y «Personal», en ese orden; si solo hay de uno, SHALL listarlos sin agrupar. Bajo cada evento SHALL enlazar como mucho un número de notas relacionadas que fija el sistema, buscadas por el sentido y las palabras del título del evento entre las notas del propio usuario, y SHALL omitir el enlace cuando ninguna nota es lo bastante relevante. La sección SHALL ser la primera del briefing, SHALL omitirse cuando el día no tiene eventos, y SHALL indicar el total cuando muestra solo algunos. Los eventos SHALL contar como contenido: un día con eventos y nada más no es un día vacío. Esto SHALL aplicarse igual al briefing automático y al pedido bajo demanda.

#### Scenario: Eventos del día
- **WHEN** un usuario con calendario conectado tiene tres reuniones hoy
- **THEN** el briefing empieza con una sección que las lista por hora de inicio con su título y su hora local

#### Scenario: Eventos de trabajo y personales
- **WHEN** un usuario tiene hoy dos reuniones en un calendario de Trabajo y una cena en uno Personal
- **THEN** la sección muestra las reuniones bajo «Trabajo» y la cena bajo «Personal»

#### Scenario: Calendario desactivado fuera del briefing
- **WHEN** un usuario tiene eventos hoy en un calendario que ha desactivado
- **THEN** esos eventos no aparecen en el briefing

#### Scenario: Evento con notas relacionadas
- **WHEN** el usuario tiene hoy una "Revisión de código del módulo de pagos" y notas sobre el módulo de pagos
- **THEN** bajo ese evento aparecen enlaces a esas notas, como mucho el número que fija el sistema

#### Scenario: Evento sin notas relacionadas
- **WHEN** ningún contenido del usuario es lo bastante relevante para un evento
- **THEN** el evento aparece sin notas, en vez de con notas que no tienen relación

#### Scenario: Evento de todo el día
- **WHEN** el usuario tiene hoy un evento de todo el día
- **THEN** aparece indicando que dura todo el día, antes de los eventos con hora

#### Scenario: Día sin eventos
- **WHEN** el calendario del usuario no tiene eventos hoy
- **THEN** la sección de calendario no aparece y el resto del briefing no cambia

#### Scenario: Solo eventos
- **WHEN** a la hora elegida un usuario tiene eventos hoy y nada más que contar
- **THEN** el briefing se envía con la sección de calendario

#### Scenario: Sin calendario conectado
- **WHEN** un usuario sin calendario conectado recibe su briefing
- **THEN** no aparece ninguna sección de calendario ni ningún aviso sobre el calendario

### Requirement: Un calendario ilegible no detiene el briefing
Antes de construir el briefing de un usuario con calendario conectado, el sistema SHALL intentar sincronizar sus calendarios durante un tiempo acotado que fija el sistema, y después SHALL leer la copia, que siempre responde. Cuando la sincronización falla, no termina a tiempo o la conexión necesita reconectarse, el briefing SHALL construirse y enviarse con los eventos de la copia y una línea que diga desde cuándo no se sincroniza el calendario (o que aún no se ha podido sincronizar), y cuando la conexión necesita reconectarse SHALL añadir que se reconecte en Configuración. Ese aviso no SHALL contar como contenido: un día sin nada más que contar SHALL seguir sin enviarse de forma automática. Un fallo con el calendario de un usuario no SHALL impedir el briefing de los demás.

#### Scenario: Proveedor caído al construir el briefing
- **WHEN** el servidor del calendario de un usuario no responde a la hora de su briefing
- **THEN** el briefing se envía con los eventos de la copia, sus notas y recordatorios, y una línea que dice desde qué hora no se sincroniza el calendario

#### Scenario: Conexión que necesita reconectarse
- **WHEN** la conexión de un usuario está marcada para reconectar a la hora de su briefing
- **THEN** el briefing incluye los eventos de la copia y una línea que dice desde cuándo no se sincroniza y que lo reconecte en Configuración

#### Scenario: Solo el aviso
- **WHEN** a la hora elegida la copia no está al día, no tiene eventos ese día y el usuario no tiene nada más que contar
- **THEN** el briefing automático no se envía y el día cuenta como resumido
