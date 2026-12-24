## ADDED Requirements

### Requirement: [FRONT] Elegir qué hacer cuando coincide
Cuando el rato elegido coincide con otra actividad con hora, el diálogo de reservar o mover SHALL decir cuál es y de qué hora a qué hora, y SHALL ofrecer seguir igualmente o mover la tarea al primer hueco libre desde que termina, diciendo su día y su hora. Elegir ese hueco SHALL cambiar la hora del diálogo sin reservar todavía. Si coincide con varias, el hueco SHALL buscarse desde que termina la última.

#### Scenario: Mover a cuando termine
- **WHEN** un usuario elige las 10:00 para una tarea de una hora, tiene «Informe» de 10:00 a 11:00 y está libre después
- **THEN** ve «Informe» con sus horas, y al elegir mover a las 11:00 el diálogo queda de 11:00 a 12:00 sin aviso ni evento creado

#### Scenario: Reservar igualmente
- **WHEN** en ese mismo caso elige reservar igualmente
- **THEN** se crea el bloque de 10:00 a 11:00 y «Informe» no cambia

#### Scenario: El siguiente rato también está ocupado
- **WHEN** además tiene una reunión de 11:00 a 12:30
- **THEN** la opción de mover propone directamente las 12:30

#### Scenario: El hueco pasa a otro día
- **WHEN** no queda sitio ese día después de la actividad
- **THEN** la opción de mover dice el día y la hora del siguiente hueco

#### Scenario: El hueco pasa de la fecha límite
- **WHEN** el siguiente hueco es posterior a la fecha límite de la tarea
- **THEN** la opción de mover lo indica antes de elegirla

#### Scenario: Sin otro hueco
- **WHEN** no hay ningún hueco después o no se puede buscar
- **THEN** solo se ofrece seguir igualmente o cambiar la hora a mano

### Requirement: [FRONT] Volver a comprobar antes de reservar
Al confirmar, la web SHALL comprobar otra vez el rato elegido. Si coincide con una actividad que el diálogo no había mostrado, SHALL mostrarla y no SHALL reservar hasta que el usuario decida. Si la comprobación falla, SHALL reservar como si no hubiera coincidencias.

#### Scenario: Actividad nueva
- **WHEN** con el diálogo abierto llega a Synap una reunión a la hora elegida y el usuario pulsa «Reservar»
- **THEN** ve la coincidencia con sus opciones y no se crea ningún evento

#### Scenario: Comprobación fallida
- **WHEN** la comprobación no responde al pulsar «Reservar»
- **THEN** el bloque se reserva igualmente

### Requirement: [FRONT] Sin hueco antes de la fecha límite
Si no hay ningún hueco hasta la fecha límite de la tarea, el diálogo SHALL decirlo, SHALL abrirse sin hora elegida y SHALL ofrecer el primer hueco posterior, si existe, elegir la hora a mano o cerrar sin reservar. No SHALL poder reservarse hasta elegir una hora.

#### Scenario: Agenda llena
- **WHEN** una tarea vence el jueves y el primer hueco es el viernes a las 9:00
- **THEN** el diálogo dice que no hay hueco antes del jueves, ofrece el viernes a las 9:00 y «Reservar» está desactivado

#### Scenario: Aceptar el hueco posterior
- **WHEN** el usuario elige el hueco del viernes y pulsa «Reservar»
- **THEN** se crea el bloque el viernes y la fecha límite de la tarea no cambia

### Requirement: [FRONT] Horario con el que se busca hueco
El diálogo SHALL buscar hueco con el horario y la pausa recordados en «Planificar», SHALL decir cuál usa y SHALL permitir incluir los fines de semana, apagado al principio y recordado en ese dispositivo. Elegir una hora a mano fuera de ese horario SHALL permitirse.

#### Scenario: Horario de «Planificar»
- **WHEN** un usuario con el horario de 8:00 a 15:00 en «Planificar» abre «Reservar tiempo»
- **THEN** el hueco propuesto queda dentro de ese horario y el diálogo lo indica

#### Scenario: Incluir fines de semana
- **WHEN** un viernes por la noche activa incluir fines de semana sin haber cambiado la hora
- **THEN** la propuesta pasa al primer hueco del sábado y la próxima vez la opción sigue activada

#### Scenario: Hora a mano
- **WHEN** elige las 21:00 con un horario que acaba a las 19:00 y ese rato está libre
- **THEN** puede reservar sin ningún aviso

## MODIFIED Requirements

### Requirement: [FRONT] Tiempo reservado en el detalle de la tarea
El detalle de una tarea SHALL mostrar una sección «Tiempo reservado» con sus bloques, los pasados atenuados, y permitir reservar, mover y quitar. «Reservar tiempo» SHALL abrir un diálogo con el calendario, el día, la hora de inicio y la duración, y SHALL proponer la duración estimada de la tarea, o una hora si no tiene, el primer hueco libre donde quepa, o la siguiente media hora en punto si no se puede buscar, y un calendario: uno ligado al ámbito de la tarea si lo hay; si no, el último usado en ese dispositivo; si no, el primero. SHALL avisar, sin impedir reservar, cuando el rato elegido coincide con otro evento que no es de todo el día. Quitar SHALL pedir confirmación diciendo que se borra del calendario. Si algo falla, el diálogo SHALL seguir abierto con lo elegido y el error. En una tarea hecha SHALL verse los bloques sin la acción de reservar. Sin calendario conectado, la sección SHALL decirlo y enlazar a Configuración. Al borrar una tarea con bloques próximos, la confirmación SHALL avisar de que sus eventos seguirán en el calendario.

#### Scenario: Reservar desde la tarea
- **WHEN** un usuario abre «Reservar tiempo» en una tarea de «Montrel» sin duración estimada, que tiene ligado el calendario «Trabajo», y pulsa «Reservar» sin cambiar nada
- **THEN** se crea un bloque de una hora en «Trabajo» y aparece en la sección sin recargar la página

#### Scenario: Coincide con otro evento
- **WHEN** el rato elegido se solapa con el evento «Reunión de equipo»
- **THEN** el diálogo avisa de que coincide con «Reunión de equipo» y permite reservar igualmente o moverla a cuando termine

#### Scenario: Fallo al reservar
- **WHEN** el servidor del calendario no responde
- **THEN** el diálogo sigue abierto con el calendario, el día, la hora y la duración elegidos, y muestra el error

#### Scenario: Sin calendario
- **WHEN** un usuario sin calendario conectado abre una tarea
- **THEN** la sección explica que necesita conectar un calendario y enlaza a Configuración

#### Scenario: Duración estimada propuesta
- **WHEN** un usuario abre «Reservar tiempo» en una tarea con una duración estimada de 45 minutos
- **THEN** el diálogo propone 45 minutos y permite cambiarlos sin modificar la tarea

#### Scenario: Primer hueco propuesto
- **WHEN** un usuario abre a las 9:10 «Reservar tiempo» en una tarea de una hora y tiene una reunión de 9:00 a 10:30
- **THEN** el diálogo propone las 10:30

#### Scenario: Búsqueda de hueco fallida
- **WHEN** no se puede buscar hueco al abrir el diálogo a las 9:10
- **THEN** propone las 9:30 y permite reservar
