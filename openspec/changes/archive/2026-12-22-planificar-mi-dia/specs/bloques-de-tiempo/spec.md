## MODIFIED Requirements

### Requirement: [FRONT] Tiempo reservado en el detalle de la tarea
El detalle de una tarea SHALL mostrar una sección «Tiempo reservado» con sus bloques, los pasados atenuados, y permitir reservar, mover y quitar. «Reservar tiempo» SHALL abrir un diálogo con el calendario, el día, la hora de inicio y la duración, y SHALL proponer la duración estimada de la tarea, o una hora si no tiene, la siguiente media hora en punto y un calendario: uno ligado al ámbito de la tarea si lo hay; si no, el último usado en ese dispositivo; si no, el primero. SHALL avisar, sin impedir reservar, cuando el rato elegido coincide con otro evento que no es de todo el día. Quitar SHALL pedir confirmación diciendo que se borra del calendario. Si algo falla, el diálogo SHALL seguir abierto con lo elegido y el error. En una tarea hecha SHALL verse los bloques sin la acción de reservar. Sin calendario conectado, la sección SHALL decirlo y enlazar a Configuración. Al borrar una tarea con bloques próximos, la confirmación SHALL avisar de que sus eventos seguirán en el calendario.

#### Scenario: Reservar desde la tarea
- **WHEN** un usuario abre «Reservar tiempo» en una tarea de «Montrel» sin duración estimada, que tiene ligado el calendario «Trabajo», y pulsa «Reservar» sin cambiar nada
- **THEN** se crea un bloque de una hora en «Trabajo» y aparece en la sección sin recargar la página

#### Scenario: Coincide con otro evento
- **WHEN** el rato elegido se solapa con el evento «Reunión de equipo»
- **THEN** el diálogo avisa de que coincide con «Reunión de equipo» y permite reservar igualmente

#### Scenario: Fallo al reservar
- **WHEN** el servidor del calendario no responde
- **THEN** el diálogo sigue abierto con el calendario, el día, la hora y la duración elegidos, y muestra el error

#### Scenario: Sin calendario
- **WHEN** un usuario sin calendario conectado abre una tarea
- **THEN** la sección explica que necesita conectar un calendario y enlaza a Configuración

#### Scenario: Duración estimada propuesta
- **WHEN** un usuario abre «Reservar tiempo» en una tarea con una duración estimada de 45 minutos
- **THEN** el diálogo propone 45 minutos y permite cambiarlos sin modificar la tarea
