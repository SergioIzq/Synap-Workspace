## MODIFIED Requirements

### Requirement: Cómo se colocan las tareas
Siguiendo el orden de las candidatas, cada tarea SHALL ocupar un solo rato seguido con lo que le queda de su duración estimada (requisito «Descontar lo ya hecho»), o una hora si no tiene, en el primer hueco libre donde quepa entera. Los huecos SHALL ser el horario pedido menos la pausa, los eventos con hora, los hábitos activos con hora programados ese día y sin cumplir, el pomodoro en marcha y las tareas ya colocadas. SHALL contar como ocupados los eventos de todos los calendarios activos, los hábitos y el pomodoro en marcha, también con un ámbito elegido; los eventos de todo el día no SHALL ocupar tiempo. Un rato reservado para un elemento SHALL tratarse según el requisito «Ratos reservados para un elemento». Cada tarea SHALL empezar en un cuarto de hora en punto y, en el plan de hoy, nunca antes de la hora actual. Una tarea que no cabe SHALL devolverse como tal, sin partirla ni acortarla, y no SHALL impedir que se coloquen las siguientes.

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

#### Scenario: Pomodoro en marcha
- **WHEN** un usuario pide a las 10:00 el plan de hoy con un pomodoro en marcha al que le quedan 20 minutos
- **THEN** ninguna tarea empieza antes de las 10:30

## ADDED Requirements

### Requirement: Ratos reservados para un elemento
Un rato reservado para un elemento SHALL servir para colocar las tareas de ese elemento y de sus descendientes, y contar como ocupado para las demás. Cada tarea SHALL buscar primero sitio entero dentro de sus ratos y, si no cabe, en el primer hueco del día, con esos ratos como libres. El horario, la pausa, los eventos, los hábitos, el pomodoro en marcha y las tareas ya colocadas SHALL respetarse también dentro. Los ratos no SHALL cambiar qué tareas son candidatas ni su orden.

#### Scenario: Tarea de un descendiente
- **WHEN** «Universidad» tiene reservado de 16:00 a 18:00, el día está libre desde las 9:00 y «Práctica 2», de «Cálculo», dura una hora
- **THEN** se coloca de 16:00 a 17:00

#### Scenario: Tarea de otro ámbito
- **WHEN** la siguiente candidata es de «Trabajo» y solo queda libre de 16:00 a 18:00
- **THEN** no se coloca ahí y aparece entre las que no caben

#### Scenario: Varias en el mismo rato
- **WHEN** dos tareas de «Universidad» duran 75 y 45 minutos
- **THEN** se colocan de 16:00 a 17:15 y de 17:15 a 18:00

#### Scenario: No cabe dentro
- **WHEN** una tarea de «Universidad» dura 3 horas y la mañana está libre
- **THEN** se coloca en el primer hueco de la mañana

#### Scenario: Evento dentro del rato
- **WHEN** dentro del rato de 16:00 a 18:00 hay una tutoría de 16:00 a 16:30
- **THEN** la primera tarea de «Universidad» empieza a las 16:30

#### Scenario: Fuera del horario
- **WHEN** el horario acaba a las 19:00 y el rato de «Universidad» es de 20:00 a 22:00
- **THEN** no se coloca ninguna tarea en él

#### Scenario: Repetido en el calendario
- **WHEN** el usuario hizo que el rato se repita cada martes en su aplicación de calendario y pide el plan de un martes
- **THEN** las tareas de «Universidad» se colocan en el rato de ese martes

#### Scenario: Elemento archivado
- **WHEN** el elemento de un rato está archivado
- **THEN** el rato cuenta como ocupado para todas las tareas

#### Scenario: Sin tareas que colocar
- **WHEN** «Universidad» tiene un rato y ninguna de sus tareas es candidata
- **THEN** el rato queda sin tareas y sigue ocupado para las demás

### Requirement: Primer hueco para una tarea con ratos de su ámbito
Al buscar el primer hueco para una tarea, los ratos reservados para su elemento o un ancestro no SHALL contar como ocupados. Al buscarlo para reservar o mover un rato de un elemento, todos los demás SHALL contar como ocupados. Un elemento inexistente o de otro usuario SHALL rechazarse como inexistente.

#### Scenario: Dentro del rato de su ámbito
- **WHEN** el día está ocupado salvo el rato de «Universidad» de 16:00 a 18:00 y se busca una hora para «Práctica 2», de «Cálculo»
- **THEN** el resultado es de 16:00 a 17:00

#### Scenario: Tarea de otro ámbito
- **WHEN** en ese mismo día se busca una hora para una tarea de «Trabajo»
- **THEN** el resultado no cae de 16:00 a 18:00

### Requirement: [FRONT] Ratos reservados en «Planificar»
La página «Planificar» SHALL distinguir los ratos reservados para un elemento del resto de eventos, sin depender solo del color, y mostrar en orden de hora las tareas colocadas en ellos. No SHALL avisar de coincidencia entre una tarea y un rato de su elemento o de un ancestro; con uno de otro elemento, SHALL avisar como con cualquier evento. Aceptar el plan SHALL conservar los ratos.

#### Scenario: Tareas en su rato
- **WHEN** el plan coloca «Práctica 2» a las 16:00, dentro del rato de «Universidad»
- **THEN** la página muestra el rato y la tarea sin avisar de coincidencia

#### Scenario: Movida al rato de otro
- **WHEN** el usuario mueve una tarea de «Trabajo» a las 16:00
- **THEN** la página avisa de que coincide con «Universidad» y permite aceptar

#### Scenario: Aceptar
- **WHEN** acepta el plan
- **THEN** se reserva un bloque para cada tarea y el rato de «Universidad» sigue igual
