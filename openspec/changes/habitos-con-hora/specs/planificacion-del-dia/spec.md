## MODIFIED Requirements

### Requirement: Cómo se colocan las tareas
Siguiendo el orden de las candidatas, cada tarea SHALL ocupar un solo rato seguido con su duración estimada, o una hora si no tiene, en el primer hueco libre donde quepa entera. Los huecos SHALL ser el horario pedido menos la pausa, los eventos con hora, los hábitos activos con hora programados ese día y sin cumplir, y las tareas ya colocadas. SHALL contar como ocupados los eventos de todos los calendarios activos y los hábitos, también con un ámbito elegido; los eventos de todo el día no SHALL ocupar tiempo. Cada tarea SHALL empezar en un cuarto de hora en punto y, en el plan de hoy, nunca antes de la hora actual. Una tarea que no cabe SHALL devolverse como tal, sin partirla ni acortarla, y no SHALL impedir que se coloquen las siguientes.

#### Scenario: Primer hueco suficiente
- **WHEN** hay un hueco de 9:00 a 9:30 y otro de 11:00 a 13:00, y la primera candidata dura una hora
- **THEN** se coloca de 11:00 a 12:00

#### Scenario: Una tarea corta aprovecha el hueco anterior
- **WHEN** tras esa tarea la siguiente candidata dura 30 minutos
- **THEN** se coloca de 9:00 a 9:30

#### Scenario: Plan empezado el día
- **WHEN** un usuario pide a las 10:07 el plan de hoy con un horario de 9:00 a 18:00
- **THEN** ninguna tarea empieza antes de las 10:15

#### Scenario: Pausa
- **WHEN** el horario es de 13:00 a 17:00 con una pausa de 14:00 a 15:00 y la primera candidata dura 90 minutos
- **THEN** se coloca de 15:00 a 16:30

#### Scenario: No cabe
- **WHEN** una candidata dura 4 horas y el hueco más largo es de 2
- **THEN** aparece entre las que no caben y las demás se colocan igualmente

#### Scenario: Evento de otro ámbito
- **WHEN** un usuario planifica «Montrel» y tiene una clase de 16:00 a 18:00 en un calendario de «Universidad»
- **THEN** ninguna tarea se coloca de 16:00 a 18:00

#### Scenario: Horario terminado
- **WHEN** un usuario pide a las 21:00 el plan de hoy con un horario que acaba a las 20:00
- **THEN** no se coloca ninguna tarea y todas las candidatas aparecen entre las que no caben

#### Scenario: Hábito con hora
- **WHEN** un usuario planifica un lunes y tiene «Gimnasio» los lunes de 18:00 a 19:00 sin cumplir
- **THEN** ninguna tarea se coloca de 18:00 a 19:00

#### Scenario: Hábito ya cumplido
- **WHEN** ese usuario ya ha marcado «Gimnasio» ese día
- **THEN** ese rato vuelve a estar libre

#### Scenario: Hábito sin hora
- **WHEN** un usuario tiene «Leer» diario y sin hora
- **THEN** no ocupa tiempo en el plan

## ADDED Requirements

### Requirement: Los hábitos ocupan tiempo al buscar un hueco
La búsqueda del primer hueco SHALL tratar los hábitos con hora como el plan del día, en cada uno de los días que recorre.

#### Scenario: Hueco tras el hábito
- **WHEN** un usuario busca una hora a partir de las 18:00 de un lunes, con un horario hasta las 21:00, y tiene «Gimnasio» de 18:00 a 19:00 sin cumplir
- **THEN** recibe de 19:00 a 20:00

#### Scenario: Día no programado
- **WHEN** hace la misma búsqueda un martes en el que «Gimnasio» no está programado
- **THEN** recibe de 18:00 a 19:00

### Requirement: [FRONT] Hábitos en «Planificar»
La página «Planificar» SHALL mostrar, en orden de hora junto a los eventos y las tareas, los hábitos que ocupan tiempo ese día, distinguiéndolos sin depender solo del color. SHALL avisar, sin impedir aceptar, cuando una tarea ajustada coincide con uno. Aceptar el plan no SHALL reservar nada para los hábitos.

#### Scenario: Hábito en el plan
- **WHEN** un usuario abre el plan de hoy con «Gimnasio» a las 18:00 sin cumplir
- **THEN** lo ve a su hora entre los eventos y las tareas

#### Scenario: Tarea movida encima
- **WHEN** mueve una tarea a las 18:30
- **THEN** la página avisa de que coincide con «Gimnasio» y permite aceptar

#### Scenario: Aceptar
- **WHEN** acepta un plan con dos tareas y un hábito
- **THEN** se reservan dos bloques, uno por tarea
