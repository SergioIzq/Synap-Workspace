## MODIFIED Requirements

### Requirement: El briefing incluye los eventos del día
Para un usuario con un calendario conectado, el briefing SHALL incluir una sección con los eventos de sus calendarios activos en el día local que se resume. Los eventos SHALL leerse de la copia de Synap y ordenarse por hora de inicio, cada uno con su título y su hora local de inicio, o indicando que dura todo el día.

Cuando los eventos del día vienen de calendarios ligados a más de un ámbito, o de calendarios con y sin ámbito, la sección SHALL agruparlos bajo el nombre de cada ámbito, en el orden del árbol de ámbitos del usuario, y después bajo «Otros» los de calendarios sin ámbito o ligados a un ámbito archivado. Si todos pertenecen a un mismo grupo, SHALL listarlos sin agrupar.

Bajo cada evento SHALL enlazar como mucho un número de notas relacionadas que fija el sistema, buscadas por el sentido y las palabras del título del evento entre las notas del propio usuario, y SHALL omitir el enlace cuando ninguna nota es lo bastante relevante. La sección SHALL ser la primera del briefing, SHALL omitirse cuando el día no tiene eventos, y SHALL indicar el total cuando muestra solo algunos. Los eventos SHALL contar como contenido: un día con eventos y nada más no es un día vacío. Esto SHALL aplicarse igual al briefing automático y al pedido bajo demanda.

#### Scenario: Eventos del día
- **WHEN** un usuario con calendario conectado tiene tres reuniones hoy
- **THEN** el briefing empieza con una sección que las lista por hora de inicio con su título y su hora local

#### Scenario: Eventos de trabajo y personales
- **WHEN** un usuario tiene hoy dos reuniones en un calendario ligado a «Trabajo» y una cena en un calendario sin ámbito
- **THEN** la sección muestra las reuniones bajo «Trabajo» y la cena bajo «Otros»

#### Scenario: Un solo ámbito
- **WHEN** todos los eventos de hoy de un usuario vienen de calendarios ligados a «Universidad»
- **THEN** la sección los lista sin agrupar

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
