# planificacion-del-dia Specification

## Purpose

Propone al usuario cuándo hacer hoy o mañana lo que tiene pendiente, encajando sus tareas en los huecos libres de su calendario con reglas fijas, y reserva ese tiempo solo cuando él lo acepta.

## Requirements

### Requirement: Proponer el plan de un día
El sistema SHALL ofrecer a cada usuario una propuesta de plan para hoy o para mañana, en su zona horaria, a partir de un horario con inicio y fin, una pausa opcional y un ámbito opcional. La propuesta SHALL contener las tareas colocadas, cada una con su inicio, su fin y si su duración es estimada o supuesta; los eventos del día; las candidatas que no caben; y cuántas quedan fuera por tener ya tiempo reservado. Con los mismos datos y a la misma hora SHALL dar siempre el mismo resultado. Calcularla no SHALL cambiar ninguna tarea, escribir en el calendario, usar un modelo de IA ni necesitar una clave de Groq. SHALL rechazarse con un mensaje en español otro día, un horario cuyo fin no sea posterior a su inicio y una pausa que no quede dentro del horario. Un ámbito inexistente, ajeno, archivado o que no es raíz SHALL rechazarse como inexistente.

#### Scenario: Plan de mañana
- **WHEN** un usuario pide el plan de mañana de 9:00 a 14:00, tiene una reunión de 10:00 a 11:00 y dos tareas candidatas de una hora
- **THEN** la propuesta coloca la primera de 9:00 a 10:00 y la segunda de 11:00 a 12:00

#### Scenario: Sin clave de Groq
- **WHEN** un usuario sin clave de Groq pide el plan de hoy
- **THEN** recibe la propuesta igual que cualquier otro

#### Scenario: Nada se guarda
- **WHEN** un usuario pide un plan y no lo acepta
- **THEN** su calendario y sus tareas siguen como estaban

#### Scenario: Día no admitido
- **WHEN** se pide el plan de ayer o de dentro de tres días
- **THEN** el sistema lo rechaza con un mensaje en español

#### Scenario: Ámbito ajeno
- **WHEN** un usuario pide el plan con un ámbito de otro usuario
- **THEN** el sistema responde como si el ámbito no existiera

### Requirement: Qué tareas entran en el plan
SHALL ser candidatas las tareas no hechas del usuario, de elementos sin archivar ni ancestros archivados, que cumplan alguna de estas condiciones respecto al día planificado: su fecha límite es ese día o anterior, están «en curso», o vencen en los 7 días siguientes. Con un ámbito, SHALL contar solo las de ese ámbito. Una tarea con un bloque sin terminar en ese día no SHALL ser candidata. Tampoco SHALL serlo la que tiene un bloque sin terminar cualquier otro día si acaba, como tarde, en su fecha límite.

Las candidatas SHALL ordenarse así:
1. Las que vencen ese día o antes, después las demás «en curso» y por último el resto.
2. Dentro de cada grupo, por prioridad de alta a baja.
3. A igual prioridad, por fecha límite, de la más antigua a la más lejana y sin fecha al final.
4. A igual fecha, la creada antes.

#### Scenario: Urgencia antes que prioridad
- **WHEN** una tarea de prioridad media vence hoy y otra de prioridad alta vence en 5 días
- **THEN** el plan de hoy coloca primero la que vence hoy

#### Scenario: Tarea lejana o sin fecha
- **WHEN** una tarea «por hacer» no tiene fecha límite o vence dentro de 20 días
- **THEN** no entra en el plan

#### Scenario: Ya tiene tiempo reservado
- **WHEN** una tarea que vence hoy tiene un bloque para esta tarde
- **THEN** no se vuelve a colocar y cuenta entre las que ya tienen tiempo reservado

#### Scenario: Bloque ya pasado
- **WHEN** una tarea sin hacer que vence hoy tuvo un bloque que terminó hace una hora
- **THEN** vuelve a ser candidata para el plan de hoy

#### Scenario: Reservada para otro día a tiempo
- **WHEN** una tarea que vence el viernes tiene un bloque el jueves y el usuario pide el plan del miércoles
- **THEN** no se coloca y cuenta entre las que ya tienen tiempo reservado

#### Scenario: Reservada después de vencer
- **WHEN** una tarea que vence hoy tiene su único bloque pasado mañana
- **THEN** sigue siendo candidata para el plan de hoy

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

### Requirement: Plan con el calendario sin conexión o sin conectar
La propuesta SHALL calcularse con la copia de eventos de Synap, sin esperar al servidor de calendario, e indicar desde cuándo no se sincroniza. Sin calendario conectado, SHALL calcularse igualmente sin eventos e indicarlo.

#### Scenario: Servidor caído
- **WHEN** el servidor CalDAV no responde
- **THEN** la propuesta usa los eventos de la copia e indica la última sincronización correcta

#### Scenario: Sin calendario
- **WHEN** un usuario sin calendario conectado pide el plan de hoy
- **THEN** recibe las tareas colocadas en su horario y la indicación de que no hay calendario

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

### Requirement: [FRONT] Ajustar el plan
Antes de aceptar, el usuario SHALL poder cambiar la hora y la duración de cada tarea propuesta, elegir su calendario y quitarla del plan. Estos ajustes no SHALL cambiar la tarea ni mover las demás. La página SHALL avisar, sin impedir aceptar, cuando una tarea coincide con un evento o con otra tarea del plan. Cada tarea SHALL proponer el calendario con el mismo criterio que «Reservar tiempo». Volver a calcular o cambiar el día, el horario, la pausa o el ámbito SHALL descartar los ajustes, pidiendo confirmación si los hay.

#### Scenario: Cambiar la duración
- **WHEN** un usuario alarga una tarea del plan de 10:00–11:00 a dos horas y la siguiente empieza a las 11:00
- **THEN** la página avisa de que coinciden, las demás no se mueven y la duración estimada de la tarea no cambia

#### Scenario: Quitar del plan
- **WHEN** un usuario quita una tarea del plan y acepta
- **THEN** no se reserva tiempo para ella y la tarea sigue igual

#### Scenario: Recalcular con ajustes
- **WHEN** un usuario con cambios sin aceptar pulsa «Volver a calcular»
- **THEN** la página pide confirmación antes de descartarlos

### Requirement: [FRONT] Aceptar el plan
Aceptar SHALL reservar un bloque de tiempo por cada tarea del plan, con las reglas de `bloques-de-tiempo`, y no SHALL escribirse nada en el calendario antes de ello. El botón SHALL decir cuántos bloques se van a reservar. La página SHALL mostrar el resultado de cada tarea. Si alguna falla, las reservadas SHALL conservarse, las fallidas SHALL seguir en el plan con su motivo y reintentar SHALL enviar solo esas, sin duplicar ningún bloque. Mientras se reserva no SHALL poder aceptarse otra vez ni cambiarse el plan. Si todas se reservan, SHALL avisarlo y volver a «Hoy», con los bloques visibles si el plan es de hoy. Sin calendario conectado, SHALL sustituirse el botón por la explicación de que hace falta uno y un enlace a Configuración.

#### Scenario: Plan aceptado
- **WHEN** un usuario acepta un plan de hoy con tres tareas
- **THEN** se crean tres eventos en su calendario y los ve en «Hoy» sin recargar la página

#### Scenario: Falla una
- **WHEN** al aceptar tres tareas la segunda falla porque su calendario no permite escribir
- **THEN** la primera y la tercera quedan reservadas, y la segunda sigue en el plan con el motivo para elegir otro calendario y reintentar

#### Scenario: Respuesta perdida
- **WHEN** un bloque se crea pero su respuesta no llega y el usuario reintenta
- **THEN** en el calendario hay un solo evento para esa tarea

#### Scenario: Sin calendario
- **WHEN** un usuario sin calendario conectado abre la página
- **THEN** ve la propuesta y un enlace a Configuración en lugar del botón de aceptar

### Requirement: Buscar el primer hueco para una duración
El sistema SHALL devolver a cada usuario el primer rato libre donde quepa entera una duración de 15 minutos a 12 horas, desde el momento indicado, o desde ahora si no indica ninguno o ya ha pasado, y hasta 60 días después de hoy. SHALL usar un horario, una pausa opcional y la zona horaria del usuario, con las mismas reglas de ocupación y de cuarto de hora en punto que el plan del día. Los sábados y domingos solo SHALL usarse si se pide. Un rato no SHALL repartirse entre dos días.

#### Scenario: Primer día con sitio
- **WHEN** un usuario busca 90 minutos con un horario de 9:00 a 19:00, hoy no le queda ningún hueco de esa duración y mañana está libre desde las 10:00
- **THEN** recibe mañana de 10:00 a 11:30

#### Scenario: Desde el final de una actividad
- **WHEN** busca una hora a partir de las 11:00 y tiene otra actividad de 11:00 a 12:30
- **THEN** recibe de 12:30 a 13:30

#### Scenario: No cabe en lo que queda del día
- **WHEN** busca dos horas a partir de las 18:00 con un horario que acaba a las 19:00
- **THEN** recibe el primer hueco del siguiente día laborable

#### Scenario: Fin de semana
- **WHEN** busca un viernes a las 20:00 sin pedir fines de semana
- **THEN** el hueco es el lunes o después

#### Scenario: Fin de semana incluido
- **WHEN** busca un viernes a las 20:00 pidiendo fines de semana y el sábado está libre
- **THEN** el hueco es el sábado al empezar su horario

#### Scenario: Sin sitio en 60 días
- **WHEN** la duración pedida no cabe en ningún día de los próximos 60
- **THEN** la respuesta dice que no hay hueco, sin error

#### Scenario: Entradas no válidas
- **WHEN** se busca una duración de 5 minutos o con un horario que acaba antes de empezar
- **THEN** el sistema lo rechaza con un mensaje en español

### Requirement: Hueco respecto a la fecha límite
Si se indica una fecha límite, la respuesta SHALL decir si el hueco encontrado es posterior a ella. El propio día límite SHALL contar como a tiempo, hasta el final del horario.

#### Scenario: El mismo día límite
- **WHEN** la tarea vence el jueves y el primer hueco es el jueves de 17:00 a 18:00
- **THEN** la respuesta indica que llega a tiempo

#### Scenario: Nada antes de la fecha límite
- **WHEN** la tarea vence el jueves y el primer hueco es el viernes a las 9:00
- **THEN** la respuesta devuelve ese hueco indicando que es posterior a la fecha límite

### Requirement: La búsqueda de hueco solo lee
Buscar un hueco no SHALL cambiar ninguna tarea, escribir en el calendario ni usar un modelo de IA. SHALL usar la copia de eventos de Synap, sin esperar al servidor de calendario, e indicar desde cuándo no se sincroniza. Al buscar para un bloque que se mueve, ese mismo bloque no SHALL contar como ocupado.

#### Scenario: Servidor caído
- **WHEN** el servidor CalDAV no responde
- **THEN** la búsqueda usa la copia e indica la última sincronización correcta

#### Scenario: Mover un bloque
- **WHEN** se busca sitio para mover un bloque de 10:00 a 11:00 y el resto de la mañana está libre
- **THEN** el rato de 10:00 a 11:00 cuenta como libre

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
