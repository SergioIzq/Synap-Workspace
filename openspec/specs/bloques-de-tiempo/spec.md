# bloques-de-tiempo Specification

## Purpose

Permite al usuario reservar en su propio calendario ratos para hacer una tarea o para dedicarlos a un ámbito o elemento sin tarea concreta, y verlos, moverlos o quitarlos desde Synap, sin que Synap toque ningún otro evento.

## Requirements

### Requirement: Reservar tiempo para una tarea
El sistema SHALL permitir reservar un bloque de tiempo para una tarea propia que no esté hecha y cuyo elemento no esté archivado ni tenga un ancestro archivado, indicando uno de los calendarios activos del usuario, un inicio y un fin. Un bloque SHALL durar entre 15 minutos y 12 horas, SHALL terminar en el futuro y SHALL empezar dentro de los próximos 365 días. Una tarea SHALL poder tener como máximo 20 bloques que no hayan terminado. Reservar SHALL crear en ese calendario del servidor un evento con el título de la tarea y esas horas, sin su descripción, su checklist ni ningún otro dato, y el bloque SHALL verse en Synap sin esperar a la siguiente sincronización. Reservar no SHALL cambiar la tarea, tampoco su fecha límite ni su estado. El sistema SHALL rechazar lo que incumpla estas reglas con un mensaje en español, sin crear nada.

#### Scenario: Bloque creado
- **WHEN** un usuario reserva para la tarea «Preparar la demo» el 14 de enero de 10:00 a 11:30 en su calendario «Montrel»
- **THEN** su calendario «Montrel» tiene en el servidor un evento «Preparar la demo» a esa hora, y Synap lo muestra enseguida ligado a la tarea

#### Scenario: Varios bloques
- **WHEN** un usuario reserva dos ratos en días distintos para la misma tarea
- **THEN** la tarea tiene los dos bloques, cada uno con su hora

#### Scenario: Duración no válida
- **WHEN** un usuario intenta reservar 5 minutos
- **THEN** el sistema lo rechaza con un mensaje en español y no se crea ningún evento

#### Scenario: Tarea hecha
- **WHEN** un usuario intenta reservar tiempo para una tarea hecha
- **THEN** el sistema lo rechaza con un mensaje en español y no se crea ningún evento

#### Scenario: Sin más datos que el título
- **WHEN** un usuario reserva tiempo para una tarea con descripción y checklist
- **THEN** el evento del servidor lleva el título, pero no la descripción ni la checklist

### Requirement: Repetir una reserva no la duplica
Cada reserva SHALL llevar un identificador elegido por quien la pide. Repetir una reserva con el mismo identificador SHALL devolver el bloque ya creado, sin crear otro.

#### Scenario: Respuesta perdida
- **WHEN** el servidor crea el evento pero la respuesta no llega y el usuario vuelve a pulsar «Reservar» en el mismo diálogo
- **THEN** en el calendario hay un solo evento

### Requirement: Mover un bloque
El sistema SHALL permitir cambiar el inicio y el fin de un bloque que no haya terminado, con las mismas reglas de horas que al reservar, en su mismo calendario. Mover SHALL conservar todo lo demás que tenga el evento en el servidor, también lo que el usuario añadió en otra aplicación. Un bloque que en otra aplicación pasó a repetirse o a durar todo el día SHALL verse, pero no SHALL poder moverse desde Synap.

#### Scenario: Bloque movido
- **WHEN** un usuario mueve un bloque de las 10:00 a las 16:00
- **THEN** el evento cambia de hora en el servidor y en Synap

#### Scenario: Lo añadido fuera se conserva
- **WHEN** el usuario puso una ubicación al evento en su aplicación de calendario y después lo mueve desde Synap
- **THEN** el evento cambia de hora y conserva la ubicación

#### Scenario: Convertido en repetición
- **WHEN** el usuario hizo que el evento se repita cada semana en su aplicación de calendario
- **THEN** Synap lo muestra ligado a la tarea y no permite moverlo, indicando que se cambie en su calendario

### Requirement: Quitar un bloque
El sistema SHALL permitir quitar un bloque, lo que SHALL borrar su evento del servidor y de la copia sin cambiar la tarea. Si el evento ya no existía en el servidor, SHALL darse por quitado. Un bloque que se repite no SHALL poder quitarse desde Synap.

#### Scenario: Bloque quitado
- **WHEN** un usuario quita un bloque
- **THEN** el evento desaparece de su calendario y de Synap, y la tarea sigue igual

#### Scenario: Ya borrado fuera
- **WHEN** un usuario quita un bloque que acababa de borrar en su aplicación de calendario
- **THEN** el bloque desaparece de Synap sin mostrar un error

### Requirement: Synap solo escribe los bloques que pide el usuario
Synap SHALL crear, cambiar o borrar en el servidor únicamente bloques de tiempo, y solo como respuesta directa a que su propietario lo pida. Pedir mover o quitar un evento que no es un bloque de una tarea o de un elemento del usuario SHALL rechazarse como inexistente, sin contactar con el servidor. Un bloque, una tarea, un elemento o un calendario de otro usuario SHALL tratarse como inexistente. Ningún registro SHALL contener el título de un bloque ni el contenido del evento.

#### Scenario: Evento que no es un bloque
- **WHEN** se pide borrar por la API un evento creado por el usuario en su aplicación de calendario
- **THEN** el sistema responde que no existe y el evento sigue en el servidor

#### Scenario: Bloque ajeno
- **WHEN** un usuario pide mover un bloque de otro usuario
- **THEN** el sistema responde que no existe y el bloque no cambia

### Requirement: Los cambios hechos fuera de Synap prevalecen
Synap no SHALL sobrescribir ni borrar una versión de un evento que no ha visto. Si un bloque cambió en el servidor desde la última sincronización, moverlo o quitarlo SHALL rechazarse, traer la versión nueva a la copia y avisar de que cambió en el calendario. Un bloque que el usuario mueve o borra en su aplicación de calendario SHALL cambiar o desaparecer en Synap en la siguiente sincronización.

#### Scenario: Movido en los dos sitios
- **WHEN** el usuario movió un bloque en su móvil y, antes de sincronizar, lo mueve también desde Synap
- **THEN** el servidor conserva el cambio del móvil y Synap avisa y muestra esa hora

#### Scenario: Borrado en el calendario
- **WHEN** el usuario borra el evento de un bloque en su aplicación de calendario
- **THEN** en la siguiente sincronización la tarea deja de mostrar ese bloque

### Requirement: Fallos al escribir en el calendario
Si el servidor rechaza una escritura, no responde o falla, la copia SHALL quedarse como estaba y el usuario SHALL recibir un mensaje en español que distinga: la conexión necesita reconectarse, el calendario no permite escribir, el servidor no responde, y hay una sincronización en curso que no terminó a tiempo. Que un calendario no permita escribir no SHALL marcar la conexión para reconectar. Con la conexión marcada para reconectar, no SHALL intentarse ninguna escritura. Si no se sabe si el servidor aplicó el cambio, SHALL lanzarse una sincronización para averiguarlo.

#### Scenario: Calendario de solo lectura
- **WHEN** un usuario reserva tiempo en un calendario compartido en el que no puede escribir
- **THEN** ve que ese calendario no permite añadir eventos y que elija otro, y la conexión no se marca para reconectar

#### Scenario: Servidor caído
- **WHEN** el servidor no responde al reservar
- **THEN** el usuario ve que no se pudo contactar con su calendario y se lanza una sincronización

### Requirement: El vínculo entre el bloque y la tarea
El vínculo SHALL viajar en el propio evento y SHALL conservarse al mover el evento en otra aplicación y al desconectar y volver a conectar la cuenta. Completar, renombrar, mover o borrar la tarea no SHALL cambiar ni borrar sus eventos. Los eventos de una tarea borrada SHALL verse como eventos normales. Desconectar el calendario o borrar la cuenta de Synap no SHALL borrar ningún evento del servidor.

#### Scenario: Reconexión
- **WHEN** un usuario con bloques desconecta su calendario y lo vuelve a conectar
- **THEN** tras sincronizar, sus tareas vuelven a mostrar sus bloques

#### Scenario: Tarea borrada
- **WHEN** un usuario borra una tarea con un bloque para mañana
- **THEN** el evento sigue en su calendario y Synap lo muestra como un evento normal

#### Scenario: Tarea completada
- **WHEN** un usuario completa una tarea con un bloque para mañana
- **THEN** el evento sigue en su calendario hasta que lo quite

### Requirement: Consultar los bloques de una tarea
El sistema SHALL devolver a su propietario los bloques de una tarea que están en calendarios activos, ordenados por inicio, con su calendario, sus horas y si pueden moverse, leídos de la copia sin esperar al servidor. SHALL incluir todos los que no han terminado y los 5 últimos ya pasados. Los eventos que devuelve la consulta de la vista «Calendario» SHALL indicar, cuando son un bloque, la tarea a la que pertenecen y si está hecha.

#### Scenario: Próximos y pasados
- **WHEN** una tarea tiene 8 bloques pasados y 2 próximos
- **THEN** la consulta devuelve los 2 próximos y los 5 pasados más recientes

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

### Requirement: [FRONT] Arrastrar un bloque en la vista Calendario
En las vistas de día y de semana, la web SHALL permitir arrastrar un bloque a otra hora o a otro día conservando su duración, y cambiar su fin tirando de su borde inferior, en pasos de 15 minutos. En la vista de mes, SHALL permitir arrastrarlo a otro día conservando su hora y su duración. Al soltarlo SHALL guardarse sin pedir confirmación, con las mismas reglas que al mover. Si no puede guardarse, el bloque SHALL volver a donde estaba y SHALL mostrarse el motivo. Soltarlo en la franja de todo el día no SHALL cambiarlo. En una pantalla táctil, arrastrar SHALL empezar con una pulsación larga, para no estorbar al desplazamiento. No SHALL poder arrastrarse ningún otro evento, ninguna tarea, ni un bloque que ya terminó, que se repite o que dura todo el día. Todo lo que se hace arrastrando SHALL poder hacerse también con el diálogo.

#### Scenario: Arrastrar a otro día
- **WHEN** un usuario arrastra en la vista de semana un bloque del martes de 10:00 a 11:30 hasta el jueves a las 16:00
- **THEN** el bloque queda el jueves de 16:00 a 17:30, también en su calendario

#### Scenario: Cambiar la duración
- **WHEN** un usuario tira del borde inferior de un bloque de 10:00 a 11:00 hasta las 12:00
- **THEN** el bloque queda de 10:00 a 12:00

#### Scenario: Fallo al soltar
- **WHEN** un usuario arrastra un bloque y el servidor del calendario no responde
- **THEN** el bloque vuelve a su hora anterior y se muestra el error

#### Scenario: Evento normal
- **WHEN** un usuario intenta arrastrar un evento que no es un bloque
- **THEN** el evento no se mueve

### Requirement: [FRONT] Configuración explica qué escribe Synap
La sección del calendario en Configuración SHALL decir que Synap lee los calendarios y que solo escribe en ellos los bloques de tiempo que el usuario reserva.

#### Scenario: Antes de conectar
- **WHEN** un usuario sin calendario abre la sección del calendario en Configuración
- **THEN** lee que Synap solo creará, moverá o borrará los bloques de tiempo que él reserve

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

### Requirement: [FRONT] Los hábitos con hora cuentan como coincidencia
El diálogo de reservar o mover un bloque SHALL tratar un hábito con hora, programado ese día y sin cumplir, como otra actividad con la que se puede coincidir, también al confirmar. Si los hábitos no pueden leerse, SHALL seguir solo con los eventos.

#### Scenario: Coincide con un hábito
- **WHEN** un usuario elige las 18:00 para una tarea de una hora y tiene «Gimnasio» de 18:00 a 19:00 sin cumplir
- **THEN** ve «Gimnasio» con sus horas y puede reservar igualmente o mover la tarea a cuando termine

#### Scenario: Ya cumplido
- **WHEN** ese usuario ya ha marcado «Gimnasio» ese día
- **THEN** el diálogo no avisa de ninguna coincidencia

#### Scenario: Hábitos no disponibles
- **WHEN** falla la lectura de los hábitos
- **THEN** el diálogo avisa solo de los eventos y permite reservar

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
