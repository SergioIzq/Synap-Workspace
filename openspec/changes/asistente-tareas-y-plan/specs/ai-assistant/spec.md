## ADDED Requirements

### Requirement: Consultar las tareas desde la conversación global
Cuando el modelo del usuario admite acciones, el asistente SHALL poder, en la conversación global, leer sus tareas sin hacer para responder preguntas como "¿qué tengo pendiente de Montrel?" o "¿qué vence esta semana?". SHALL poder limitarlas a un periodo, expresado con las palabras del usuario y resuelto por el sistema en su zona horaria, a un ámbito o elemento con todo lo que contiene, y a palabras del título. Un periodo que incluye hoy SHALL traer también las vencidas, señaladas como tales. No SHALL incluir las de elementos archivados. Cuando hay más de las que puede leer, SHALL decir cuántas hay en total. Si el ámbito o elemento no existe o hay varios con ese nombre, SHALL decirlo en vez de leer todas. Las conversaciones acotadas a una nota o a una etiqueta no SHALL leer tareas.

#### Scenario: Pendiente de un ámbito
- **WHEN** un usuario pregunta "¿qué tengo pendiente de Montrel?"
- **THEN** el asistente responde con las tareas sin hacer de «Montrel» y de sus elementos

#### Scenario: Qué tengo hoy
- **WHEN** un usuario con una tarea vencida ayer y otra que vence hoy pregunta qué tareas tiene hoy
- **THEN** el asistente responde con las dos y dice que la primera está vencida

#### Scenario: Ninguna tarea
- **WHEN** un usuario sin tareas para la semana que viene pregunta por ellas
- **THEN** el asistente dice que no tiene ninguna, sin inventarlas

#### Scenario: Ámbito desconocido
- **WHEN** un usuario pregunta por las tareas de un ámbito que no tiene
- **THEN** el asistente dice que no lo encuentra y nombra los que hay

#### Scenario: Tareas de otro usuario
- **WHEN** existen tareas de otro usuario en un ámbito con el mismo nombre
- **THEN** el asistente solo lee las del usuario que pregunta

### Requirement: Crear una tarea desde la conversación global
Cuando el usuario lo pide, el asistente SHALL poder crear una tarea en uno de sus ámbitos o elementos sin archivar, con título y, si los indica, fecha límite, prioridad, duración estimada y pasos. SHALL aplicarse la misma validación que al crearla desde la web. La fecha SHALL expresarse con las palabras del usuario y resolverla el sistema en su zona horaria. Si no dice dónde, el lugar no existe o hay varios con ese nombre, o la fecha no se entiende o no es un único día, no SHALL crearse nada y el asistente SHALL preguntarlo. No SHALL crear tareas por iniciativa propia, ni cambiar, completar, mover o borrar las existentes: cuando se le pida, SHALL decir que no puede y que se hace desde la propia tarea.

#### Scenario: Tarea creada
- **WHEN** un usuario pide "crea una tarea en Montrel para el viernes: preparar la demo, prioridad alta, hora y media"
- **THEN** se crea en «Montrel» la tarea «Preparar la demo», con prioridad alta, 90 minutos y vencimiento ese viernes, y la respuesta lo dice

#### Scenario: Sin decir dónde
- **WHEN** un usuario pide "crea una tarea para llamar al dentista"
- **THEN** no se crea nada y el asistente pregunta en qué ámbito o elemento

#### Scenario: Nombre repetido
- **WHEN** un usuario pide una tarea en «Web» y tiene un elemento «Web» en dos ámbitos
- **THEN** no se crea nada y el asistente pregunta en cuál de los dos

#### Scenario: Fecha con hora
- **WHEN** un usuario pide una tarea "para mañana a las 10"
- **THEN** la tarea vence mañana, y la respuesta dice que las tareas no tienen hora y ofrece un recordatorio

#### Scenario: Recordatorio, no tarea
- **WHEN** un usuario pide "recuérdame mañana a las 9 llamar al banco"
- **THEN** se crea un recordatorio y ninguna tarea

#### Scenario: Completar una tarea
- **WHEN** un usuario pide al asistente que marque una tarea como hecha
- **THEN** la tarea no cambia y el asistente explica cómo hacerlo desde la web

#### Scenario: Llamada repetida
- **WHEN** el modelo pide dos veces la misma creación al responder una pregunta
- **THEN** existe una sola tarea

### Requirement: Proponer el plan del día desde la conversación global
Cuando el usuario lo pide, el asistente SHALL poder proponer un plan para hoy o mañana con las reglas de `planificacion-del-dia`, opcionalmente limitado a un ámbito y con el horario que indique; si no indica ninguno, de 9:00 a 19:00 con pausa de 14:00 a 15:00. La respuesta SHALL decir el horario usado, las tareas con su hora y las que no caben, y que no se ha reservado nada. No SHALL cambiar las horas calculadas ni escribir en el calendario. Para otro día, SHALL decir que solo puede planificar hoy o mañana.

#### Scenario: Plan de mañana
- **WHEN** un usuario pide "organízame el día de mañana"
- **THEN** el asistente responde con las tareas y horas que calcula el sistema y las que no caben, y dice que no ha reservado nada

#### Scenario: Con horario
- **WHEN** un usuario pide "planifícame hoy de 16 a 20"
- **THEN** ninguna tarea propuesta empieza antes de las 16:00 ni termina después de las 20:00

#### Scenario: Pedir que lo reserve
- **WHEN** un usuario pide que el plan quede puesto en su calendario
- **THEN** no se crea ningún evento y el asistente dice que se acepta en la página «Planificar»

#### Scenario: Otro día
- **WHEN** un usuario pide el plan del jueves que viene
- **THEN** el asistente dice que solo puede planificar hoy o mañana

### Requirement: Las acciones sobre tareas se muestran en la respuesta
La respuesta SHALL listar entre sus acciones la tarea creada («Tarea creada: …»), con enlace a su detalle, las tareas consultadas («Tareas consultadas: …»), con el periodo o el lugar leído y sin enlace, y el plan propuesto («Plan propuesto: …»), con enlace a «Planificar» en ese día y ámbito. Las tareas leídas no SHALL guardarse con la respuesta. Al recargar la conversación, las acciones SHALL seguir visibles.

#### Scenario: Abrir la tarea creada
- **WHEN** un usuario selecciona la acción de una tarea creada
- **THEN** se abre el detalle de esa tarea

#### Scenario: Abrir el plan
- **WHEN** un usuario selecciona la acción de un plan de mañana limitado a «Montrel»
- **THEN** se abre «Planificar» en mañana y con «Montrel» elegido

### Requirement: Tareas sin acciones disponibles
Cuando la conversación está acotada o el modelo elegido no admite acciones, el asistente no SHALL afirmar nada sobre las tareas del usuario ni decir que ha creado una. SHALL explicar que ahí no puede consultarlas, crearlas ni planificar el día, y cómo hacerlo.

#### Scenario: Conversación acotada
- **WHEN** un usuario pide crear una tarea en una conversación sobre una nota
- **THEN** no se crea nada y el asistente le dice que lo pida desde la conversación global o la cree en la web

#### Scenario: Modelo sin acciones
- **WHEN** un usuario cuyo modelo no admite acciones pregunta qué tiene pendiente
- **THEN** el asistente dice que el modelo actual no puede consultar las tareas y que puede elegir otro en Configuración
