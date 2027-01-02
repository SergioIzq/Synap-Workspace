## MODIFIED Requirements

### Requirement: Cómo se colocan las tareas
Siguiendo el orden de las candidatas, cada tarea SHALL ocupar un solo rato seguido con lo que le queda de su duración estimada (requisito «Descontar lo ya hecho»), o una hora si no tiene, en el primer hueco libre donde quepa entera. Los huecos SHALL ser el horario pedido menos la pausa, los eventos con hora, los hábitos activos con hora programados ese día y sin cumplir, el pomodoro en marcha y las tareas ya colocadas. SHALL contar como ocupados los eventos de todos los calendarios activos, los hábitos y el pomodoro en marcha, también con un ámbito elegido; los eventos de todo el día no SHALL ocupar tiempo. Cada tarea SHALL empezar en un cuarto de hora en punto y, en el plan de hoy, nunca antes de la hora actual. Una tarea que no cabe SHALL devolverse como tal, sin partirla ni acortarla, y no SHALL impedir que se coloquen las siguientes.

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

### Requirement: Descontar lo ya hecho
El plan SHALL dar a cada tarea con duración estimada el tiempo que le queda: la estimación menos todo su tiempo dedicado, redondeado hacia arriba al cuarto de hora y nunca menos de 15 minutos. Un pomodoro en marcha o en pausa en esa tarea SHALL descontarse como si terminara completo. Una tarea sin duración estimada SHALL seguir ocupando una hora. La propuesta SHALL incluir el tiempo ya dedicado, y la estimación no SHALL cambiar.

#### Scenario: A medias
- **WHEN** una tarea estimada en 2 horas tiene 50 minutos dedicados
- **THEN** el plan le da 1 hora y 15 minutos

#### Scenario: Estimación agotada
- **WHEN** una tarea estimada en 1 hora tiene 90 minutos dedicados y sigue sin hacer
- **THEN** el plan le da 15 minutos

#### Scenario: Sin estimación
- **WHEN** una tarea sin duración estimada tiene 25 minutos dedicados
- **THEN** el plan le da una hora, señalada como supuesta

### Requirement: El pomodoro en marcha ocupa tiempo al buscar un hueco
La búsqueda del primer hueco SHALL tratar como ocupado, desde ahora, el tiempo que le queda al pomodoro en marcha o en pausa.

#### Scenario: Hueco tras el pomodoro
- **WHEN** un usuario libre todo el día busca a las 10:00 una hora y le quedan 20 minutos de pomodoro
- **THEN** recibe de 10:30 a 11:30

### Requirement: [FRONT] Tiempo ya hecho en «Planificar»
La página «Planificar» SHALL indicar en cada tarea con tiempo dedicado y duración estimada cuánto lleva hecho de lo estimado, también en las que no caben.

#### Scenario: Tarea a medias
- **WHEN** el plan coloca una tarea de 2 horas con 50 minutos hechos
- **THEN** la página muestra que dura 1 hora y 15 minutos y que lleva 50 minutos de 2 horas
