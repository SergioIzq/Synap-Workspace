## MODIFIED Requirements

### Requirement: Synap solo escribe los bloques que pide el usuario
Synap SHALL crear, cambiar o borrar en el servidor únicamente bloques de tiempo, y solo como respuesta directa a que su propietario lo pida. Pedir mover o quitar un evento que no es un bloque de una tarea o de un elemento del usuario SHALL rechazarse como inexistente, sin contactar con el servidor. Un bloque, una tarea, un elemento o un calendario de otro usuario SHALL tratarse como inexistente. Ningún registro SHALL contener el título de un bloque ni el contenido del evento.

#### Scenario: Evento que no es un bloque
- **WHEN** se pide borrar por la API un evento creado por el usuario en su aplicación de calendario
- **THEN** el sistema responde que no existe y el evento sigue en el servidor

#### Scenario: Bloque ajeno
- **WHEN** un usuario pide mover un bloque de otro usuario
- **THEN** el sistema responde que no existe y el bloque no cambia

### Requirement: [FRONT] Bloques en la vista Calendario
La vista «Calendario» SHALL distinguir los bloques de tarea, los de elemento y el resto de eventos sin depender solo del color, y SHALL mostrar tachados los de tareas hechas. Al pulsar un bloque, el panel del evento SHALL ofrecer además abrir su tarea o su elemento, moverlo y quitarlo, con el mismo diálogo y la misma confirmación que en el detalle de la tarea o en la página del elemento; el resto de eventos SHALL seguir siendo de solo lectura. Tras mover o quitar, la vista SHALL actualizarse sin recargar la página.

#### Scenario: Mover desde el calendario
- **WHEN** un usuario pulsa un bloque en la vista «Calendario», elige «Mover» y cambia la hora
- **THEN** el bloque aparece a la hora nueva sin recargar

#### Scenario: Rato de un elemento
- **WHEN** un usuario pulsa el rato reservado para «Universidad»
- **THEN** el panel ofrece abrir «Universidad», moverlo y quitarlo

#### Scenario: Evento normal
- **WHEN** un usuario pulsa un evento que no es un bloque
- **THEN** el panel no ofrece moverlo ni quitarlo

## ADDED Requirements

### Requirement: Reservar tiempo para un elemento
El sistema SHALL permitir reservar un bloque para un elemento propio, a cualquier profundidad, que no esté archivado ni tenga un ancestro archivado, sin indicar ninguna tarea. SHALL cumplir las mismas reglas de calendario, horas y máximo de bloques próximos que el de una tarea. El evento SHALL llevar como título el nombre del elemento y ningún otro dato. Reservar no SHALL cambiar el elemento ni sus tareas.

#### Scenario: Rato para un ámbito
- **WHEN** un usuario reserva para «Universidad» el 14 de enero de 16:00 a 18:00 en su calendario «Clases»
- **THEN** su calendario «Clases» tiene en el servidor un evento «Universidad» a esa hora, y Synap lo muestra enseguida ligado al ámbito

#### Scenario: Elemento que no es raíz
- **WHEN** reserva para «Cálculo», que cuelga de «Universidad»
- **THEN** el bloque queda ligado a «Cálculo»

#### Scenario: Elemento archivado
- **WHEN** intenta reservar para un elemento de un ámbito archivado
- **THEN** el sistema lo rechaza con un mensaje en español y no se crea ningún evento

#### Scenario: Elemento ajeno
- **WHEN** intenta reservar para un elemento de otro usuario
- **THEN** el sistema responde que no existe

### Requirement: Los bloques de un elemento se comportan como los de una tarea
Repetir una reserva, mover, quitar, los cambios hechos fuera de Synap y los fallos al escribir SHALL seguir para el bloque de un elemento las mismas reglas que para el de una tarea.

#### Scenario: Mover
- **WHEN** un usuario mueve el rato de «Universidad» de las 16:00 a las 17:00
- **THEN** el evento cambia de hora en su calendario y conserva lo que tuviera añadido

#### Scenario: Respuesta perdida
- **WHEN** la respuesta de la reserva no llega y el usuario vuelve a pulsar «Reservar»
- **THEN** en el calendario hay un solo evento

#### Scenario: Cambiado fuera
- **WHEN** quita desde Synap un rato que acaba de mover en su móvil
- **THEN** Synap avisa de que cambió en el calendario y no lo borra

### Requirement: El vínculo entre el bloque y el elemento
El vínculo SHALL viajar en el propio evento y conservarse al moverlo en otra aplicación y al reconectar la cuenta. Renombrar, mover, archivar o borrar el elemento no SHALL cambiar ni borrar sus eventos. Los de un elemento borrado SHALL verse como eventos normales.

#### Scenario: Elemento borrado
- **WHEN** un usuario borra un elemento con un rato para mañana
- **THEN** el evento sigue en su calendario y Synap lo muestra como un evento normal

#### Scenario: Elemento renombrado
- **WHEN** renombra «Universidad» como «Máster»
- **THEN** el evento conserva su título y sigue ligado al elemento

### Requirement: Consultar los bloques de un elemento
El sistema SHALL devolver a su propietario los bloques reservados para un elemento, sin los de sus descendientes ni los de sus tareas, con el mismo orden, los mismos datos y los mismos límites que los de una tarea. Los eventos de la vista «Calendario» SHALL indicar, cuando son un bloque de un elemento, a cuál pertenecen y si está archivado.

#### Scenario: Solo los propios
- **WHEN** «Universidad» tiene un rato y su hija «Cálculo», otro
- **THEN** la consulta de «Universidad» devuelve solo el primero

### Requirement: [FRONT] Reservar para un elemento desde «Calendario»
La vista «Calendario» SHALL permitir reservar un rato eligiendo el elemento. El diálogo SHALL proponer el elemento del filtro si lo hay, una hora de duración, el primer hueco libre y el calendario con el mismo criterio que en una tarea. Sin elemento elegido no SHALL poder reservarse. Sin calendario conectado, la acción no SHALL mostrarse.

#### Scenario: Reservar desde el calendario
- **WHEN** un usuario pulsa reservar en «Calendario», elige «Universidad» y el martes a las 16:00 durante 2 horas
- **THEN** el rato aparece en la vista sin recargar

#### Scenario: Sin elemento
- **WHEN** abre el diálogo y no elige ningún elemento
- **THEN** «Reservar» está desactivado

### Requirement: [FRONT] Un rato de su ámbito no es una coincidencia
Al reservar o mover el bloque de una tarea, los ratos reservados para su elemento o un ancestro no SHALL avisarse como coincidencia. Los de otros elementos SHALL avisarse como cualquier evento.

#### Scenario: Tarea dentro de su rato
- **WHEN** un usuario reserva de 16:00 a 17:00 para «Práctica 2», de «Cálculo», dentro del rato de «Universidad»
- **THEN** el diálogo no avisa y se reserva

#### Scenario: Rato de otro ámbito
- **WHEN** reserva a esa hora para una tarea de «Trabajo»
- **THEN** el diálogo avisa de que coincide con «Universidad»
