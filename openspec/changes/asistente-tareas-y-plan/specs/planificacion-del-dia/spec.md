## MODIFIED Requirements

### Requirement: [FRONT] Página «Planificar»
La web SHALL ofrecer una página para planificar hoy o mañana, con dirección propia y accesible desde un botón en «Hoy», también cuando no hay nada pendiente para hoy. SHALL abrirse con el ámbito elegido en «Hoy» y con el día de hoy, o con mañana si el horario de hoy ya terminó. Un enlace SHALL poder indicar el día, hoy o mañana, y el ámbito con los que se abre; un día no admitido o un ámbito que no es del usuario SHALL ignorarse. SHALL permitir cambiar el día, el horario y la pausa. El horario y la pausa SHALL recordarse en ese dispositivo y ser al principio de 9:00 a 19:00 con pausa de 14:00 a 15:00. SHALL mostrar en orden de hora los eventos y las tareas propuestas, distinguiéndolos sin depender solo del color, y aparte las que no caben con su duración. Cada tarea SHALL enlazar a su detalle, y las de duración supuesta SHALL señalarlo. Sin candidatas, SHALL decirlo. Si el calendario no se sincroniza, SHALL avisarlo.

#### Scenario: Abrir el plan
- **WHEN** un usuario con «Hoy» filtrado por «Montrel» pulsa «Planificar» por la mañana
- **THEN** ve la propuesta de hoy solo con tareas de «Montrel», junto a sus eventos

#### Scenario: Horario recordado
- **WHEN** un usuario cambia el horario a 8:00–15:00 y otro día vuelve a la página
- **THEN** la propuesta usa el horario de 8:00 a 15:00

#### Scenario: Por la noche
- **WHEN** un usuario abre la página a las 21:30 con un horario que acaba a las 19:00
- **THEN** la página muestra el plan de mañana

#### Scenario: Móvil
- **WHEN** un usuario abre la página en una pantalla de 375px
- **THEN** ve el plan como una lista vertical por hora, sin desplazamiento horizontal

#### Scenario: Enlace con día y ámbito
- **WHEN** un usuario abre un enlace a la página que indica mañana y «Montrel»
- **THEN** ve el plan de mañana solo con tareas de «Montrel»

#### Scenario: Enlace antiguo
- **WHEN** un usuario abre un enlace cuyo día ya ha pasado
- **THEN** la página se abre como si no indicara ningún día
