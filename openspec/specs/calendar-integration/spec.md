# calendar-integration Specification

## Purpose

Permite a cada usuario conectar su cuenta de calendario (un servidor CalDAV) y mantiene en Synap una copia sincronizada de los eventos de todos sus calendarios activos, para que la vista «Calendario», el asistente y el briefing los muestren al instante aunque el servidor no responda, avisando de cuándo fue la última sincronización correcta.

## Requirements

### Requirement: Conectar un calendario CalDAV
El sistema SHALL permitir conectar un calendario CalDAV indicando la URL del servidor, de la cuenta o de un calendario, un usuario y una contraseña. Antes de guardar nada, el sistema SHALL comprobar contra el servidor que las credenciales son válidas y localizar la cuenta con al menos un calendario de eventos. Si la comprobación falla, no SHALL guardarse nada y el mensaje en español SHALL distinguir credenciales rechazadas, servidor inalcanzable y servidor sin calendario utilizable. La URL SHALL usar HTTPS.

#### Scenario: Conexión CalDAV válida
- **WHEN** un usuario indica la URL de su servidor CalDAV con un usuario y una contraseña de aplicación válidos
- **THEN** se localiza su cuenta, la conexión se guarda, Configuración la muestra como conectada y se lanza la primera sincronización

#### Scenario: Credenciales rechazadas
- **WHEN** el servidor CalDAV rechaza el usuario o la contraseña
- **THEN** no se guarda nada y el usuario ve que las credenciales no son válidas

#### Scenario: Servidor inalcanzable
- **WHEN** el servidor CalDAV no responde durante la comprobación
- **THEN** no se guarda nada y el usuario ve que no se pudo contactar con el servidor y que lo intente más tarde

#### Scenario: Sin calendario utilizable
- **WHEN** las credenciales son válidas pero la cuenta no tiene ningún calendario de eventos
- **THEN** no se guarda nada y el usuario ve que no se encontró ningún calendario

#### Scenario: URL sin HTTPS
- **WHEN** un usuario indica una URL que no usa HTTPS
- **THEN** se rechaza con un mensaje en español y no se contacta con el servidor

### Requirement: Las credenciales del calendario nunca se revelan
Las credenciales de una conexión de calendario (el usuario y la contraseña CalDAV) SHALL guardarse cifradas, SHALL usarse solo para leer los calendarios de su propietario y para escribir en ellos los bloques de tiempo que él pide (spec `bloques-de-tiempo`), y no SHALL devolverse en ninguna respuesta de la API ni aparecer en ningún registro. El estado de la conexión SHALL exponer solo el proveedor, la cuenta o el usuario conectado, desde cuándo, y si la conexión necesita volver a conectarse.

#### Scenario: Estado de la conexión
- **WHEN** un usuario con un calendario conectado consulta su configuración
- **THEN** ve el proveedor, la cuenta conectada, desde cuándo y si funciona, pero nunca una contraseña

#### Scenario: Credenciales aisladas entre usuarios
- **WHEN** se leen eventos para un usuario
- **THEN** se usan solo las credenciales de ese usuario, y nunca se leen ni se muestran eventos de otro

### Requirement: Qué se lee de un evento
De cada evento se SHALL leer su título, su inicio y su fin, si dura todo el día, su ubicación y su descripción. Los eventos recurrentes SHALL devolverse como sus ocurrencias concretas dentro del intervalo pedido. Los eventos cancelados y los que el usuario ha rechazado no SHALL devolverse. Los momentos SHALL presentarse en la zona horaria del usuario, y un evento de todo el día SHALL pertenecer al día de calendario en que está anotado, sin desplazarse por la zona horaria. Una lectura SHALL limitarse a un intervalo y a un número máximo de eventos que fija el sistema.

#### Scenario: Evento recurrente
- **WHEN** el usuario tiene una reunión que se repite todos los lunes y se leen los eventos de una semana
- **THEN** se devuelve la ocurrencia de ese lunes con su hora

#### Scenario: Evento de todo el día
- **WHEN** el usuario tiene un evento de todo el día el 14 de noviembre y está en `America/Mexico_City`
- **THEN** el evento pertenece al 14 de noviembre, no al 13 ni al 15

#### Scenario: Evento rechazado o cancelado
- **WHEN** el usuario ha rechazado una invitación o el evento está cancelado
- **THEN** ese evento no se devuelve

### Requirement: Un calendario que deja de responder no rompe nada
Cuando una sincronización recibe que las credenciales dejaron de ser válidas, el sistema SHALL marcar la conexión como necesitada de reconexión y SHALL mostrarlo en Configuración; las conexiones marcadas no SHALL sincronizarse hasta reconectarlas. Cuando el servidor no responde, falla o devuelve algo ilegible, SHALL tratarse como un fallo temporal que no marca la conexión y que queda anotado en cada calendario afectado como una categoría (inalcanzable, error del servidor o respuesta no válida). En ningún caso un fallo SHALL cambiar la copia: el asistente, el briefing y la vista SHALL seguir leyéndola y SHALL decir desde cuándo no está al día. El fallo SHALL registrarse con su causa real, sin el contenido de ningún evento ni de ninguna respuesta.

#### Scenario: Acceso revocado
- **WHEN** el usuario cambió o revocó la contraseña en su servidor CalDAV y se intenta sincronizar
- **THEN** la conexión queda marcada para reconectar, Configuración lo muestra, la copia no cambia y el asistente, el briefing y la vista avisan de que no está al día

#### Scenario: Proveedor caído
- **WHEN** el servidor del calendario no responde durante una sincronización
- **THEN** la conexión no se marca para reconectar, cada calendario anota el fallo como servidor inalcanzable y la copia se mantiene como estaba

#### Scenario: Reconexión
- **WHEN** un usuario con la conexión marcada para reconectar vuelve a conectar su calendario
- **THEN** la marca desaparece y la sincronización se reanuda

### Requirement: Desconectar el calendario CalDAV
El usuario SHALL poder desconectar su calendario desde Configuración. Desconectar SHALL borrar las credenciales guardadas, los calendarios copiados y todos sus eventos, y SHALL completarse en Synap sin depender de ningún servicio externo. Borrar la cuenta de un usuario SHALL borrar su conexión de calendario y su copia. Los recordatorios ya creados a partir de eventos SHALL conservarse.

#### Scenario: Calendario desconectado
- **WHEN** un usuario desconecta su calendario
- **THEN** sus credenciales y la copia de sus calendarios se borran, Configuración lo muestra como no conectado, y el asistente, el briefing y la vista dejan de mostrar eventos

#### Scenario: Recordatorios conservados
- **WHEN** un usuario con recordatorios creados a partir de eventos desconecta su calendario
- **THEN** esos recordatorios siguen pendientes y se entregan en su momento

#### Scenario: Cuenta borrada
- **WHEN** se borra la cuenta de un usuario con un calendario conectado
- **THEN** su conexión de calendario, sus credenciales y su copia de eventos se borran

### Requirement: Una conexión CalDAV por usuario con todos sus calendarios
Un usuario autenticado SHALL poder tener como mucho una conexión de calendario, y SHALL ser una conexión CalDAV. De cada conexión SHALL copiarse cada calendario de eventos de la cuenta (su `calendar-home-set`); si el servidor no deja llegar a la cuenta, el calendario indicado SHALL tratarse como una cuenta de un solo calendario. Conectar otra cuenta u otro servidor cuando ya hay una conexión SHALL reemplazarla, borrando sus credenciales y los calendarios copiados de la anterior con sus eventos. Volver a conectar la misma cuenta (una reconexión) SHALL conservar los calendarios copiados y sus preferencias.

#### Scenario: Primera conexión
- **WHEN** un usuario sin calendario conectado completa la conexión CalDAV
- **THEN** queda conectada su cuenta, Configuración la muestra como conectada y empieza la primera sincronización de todos sus calendarios

#### Scenario: Reemplazo de la conexión
- **WHEN** un usuario con una cuenta CalDAV conectada conecta otra cuenta o servidor
- **THEN** la conexión anterior se elimina con sus credenciales, sus calendarios copiados y sus eventos, y solo queda la nueva

#### Scenario: Reconexión conserva las preferencias
- **WHEN** un usuario vuelve a conectar la misma cuenta
- **THEN** sus calendarios conservan el color propio, la clasificación y si están activos

#### Scenario: Varios calendarios
- **WHEN** la cuenta conectada tiene los calendarios «Casa» y «Montrel»
- **THEN** se copian los dos

#### Scenario: Sin opción de Google
- **WHEN** un usuario intenta iniciar una conexión con Google Calendar
- **THEN** el sistema no ofrece esa opción ni guarda nada

### Requirement: Synap guarda una copia sincronizada de los eventos
El sistema SHALL guardar una copia de los eventos de cada calendario activo de la conexión de un usuario, tal como los da el servidor, y SHALL mantenerla al día trayendo solo lo que cambió desde la sincronización anterior cuando el servidor lo permita. SHALL sincronizar cada 15 minutos las conexiones que no necesitan reconectarse, al conectar, al activar un calendario, cuando el usuario lo pide y antes de construir un briefing. Nunca SHALL haber dos sincronizaciones del mismo usuario a la vez, y un servidor lento no SHALL retrasar la sincronización de otros usuarios. Cada calendario SHALL actualizarse entero o no actualizarse: un fallo a medias SHALL dejar su copia como estaba. Lo que el servidor cambia o borra SHALL prevalecer sobre la copia. La sincronización SHALL ser de solo lectura: nunca SHALL crear, cambiar ni borrar nada en el servidor. Lo único que Synap escribe en el servidor SHALL ser los bloques de tiempo que pide el usuario (spec `bloques-de-tiempo`), que SHALL reflejarse en la copia al momento y nunca a la vez que una sincronización del mismo usuario.

#### Scenario: Evento nuevo en el servidor
- **WHEN** el usuario añade un evento en su servidor CalDAV
- **THEN** aparece en la copia, como tarde, en la siguiente sincronización periódica

#### Scenario: Evento borrado en el servidor
- **WHEN** el usuario borra un evento en su servidor
- **THEN** desaparece de la copia en la siguiente sincronización

#### Scenario: Calendario borrado en el servidor
- **WHEN** un calendario copiado deja de existir en la cuenta
- **THEN** se borra de Synap con sus eventos en la siguiente sincronización

#### Scenario: Sincronización ya en curso
- **WHEN** se pide una sincronización mientras otra del mismo usuario está en marcha
- **THEN** no se lanza una segunda y la que está en curso termina

#### Scenario: El calendario no se modifica
- **WHEN** Synap sincroniza el calendario de un usuario
- **THEN** ningún evento del servidor se crea, se cambia ni se borra

#### Scenario: Bloque reservado entre sincronizaciones
- **WHEN** un usuario reserva un bloque de tiempo y después se sincroniza su calendario
- **THEN** el bloque sigue en la copia una sola vez

### Requirement: El contenido de los eventos no sale de la copia
Los eventos copiados SHALL usarse solo para mostrarlos a su propietario, en la vista, el asistente y el briefing. No SHALL convertirse en notas ni embeberse, y su título, descripción, ubicación o asistentes, y el contenido de un recurso o de una respuesta del servidor, no SHALL aparecer en ningún registro. Un evento o un calendario de otro usuario SHALL tratarse como inexistente.

#### Scenario: Registros sin contenido
- **WHEN** se sincroniza un evento titulado «Cita médica» con una descripción
- **THEN** ningún registro del sistema contiene ese título ni esa descripción

#### Scenario: Calendario ajeno
- **WHEN** un usuario intenta cambiar un calendario de otro usuario
- **THEN** el sistema responde como si no existiera y el calendario no cambia

### Requirement: Calendario desactivado
Desactivar un calendario SHALL dejar de sincronizarlo, SHALL borrar sus eventos copiados y SHALL excluirlo de la vista, el asistente y el briefing. Activarlo de nuevo SHALL copiarlo desde cero.

#### Scenario: Desactivar
- **WHEN** un usuario desactiva el calendario «Cumpleaños»
- **THEN** sus eventos desaparecen de la copia y no aparecen en la vista, el asistente ni el briefing

#### Scenario: Reactivar
- **WHEN** un usuario vuelve a activar «Cumpleaños»
- **THEN** se lanza una sincronización que vuelve a copiar todos sus eventos

### Requirement: Sincronizar bajo demanda
El usuario SHALL poder pedir una sincronización inmediata. Una petición que llega antes de que pase un minuto desde la anterior del mismo usuario SHALL rechazarse con un mensaje en español que diga cuántos segundos faltan.

#### Scenario: Sincronizar ahora
- **WHEN** un usuario pulsa «Sincronizar ahora»
- **THEN** se lanza una sincronización de sus calendarios activos

#### Scenario: Demasiado seguido
- **WHEN** un usuario pide sincronizar 20 segundos después de la petición anterior
- **THEN** se rechaza con un mensaje que dice que espere unos 40 segundos

### Requirement: Consultar eventos de la copia
El sistema SHALL devolver a su propietario los eventos de la copia de sus calendarios activos en un intervalo de como mucho 62 días, como mucho 500, ordenados por inicio, opcionalmente limitados a Personal o a Trabajo. Cada evento SHALL llevar su calendario, su color y su clasificación, y SHALL leerse según «Qué se lee de un evento». La consulta nunca SHALL esperar al servidor CalDAV. Junto a los eventos SHALL devolverse hasta cuándo está al día la copia: la última sincronización correcta del calendario activo más atrasado, si algún calendario falló en su último intento y si la conexión necesita reconectarse. Un intervalo de más de 62 días SHALL rechazarse con un mensaje en español.

#### Scenario: Semana de trabajo
- **WHEN** un usuario pide los eventos de esta semana limitados a Trabajo
- **THEN** recibe solo los de sus calendarios activos clasificados como Trabajo, con su color

#### Scenario: Intervalo demasiado largo
- **WHEN** se piden los eventos de un intervalo de 90 días
- **THEN** el sistema lo rechaza con un mensaje en español

### Requirement: [FRONT] Vista de calendario
La web SHALL ofrecer una sección «Calendario» con los eventos de la copia en vista de día, semana, mes y agenda, en la zona horaria del usuario. La semana SHALL empezar en lunes, y SHALL haber botones para ir al periodo anterior, al siguiente y a hoy. SHALL ofrecer un selector de ámbito («Todos» y cada ámbito no archivado con al menos un calendario ligado) que la web recuerda en ese dispositivo. Con un ámbito elegido, SHALL mostrar solo los eventos de los calendarios ligados a ese ámbito; con «Todos», los de todos los calendarios activos, también los que no tienen ámbito. SHALL mostrar los calendarios con su color y permitir ocultarlos en la vista sin desactivarlos, recordándolo en ese dispositivo. Al pulsar un evento SHALL mostrar su título, su fecha y hora, si se repite, su ubicación, su descripción, su calendario y su ámbito, si lo tiene. SHALL mostrar la hora de la última sincronización, el fallo si lo hay, y un botón «Sincronizar ahora». En pantallas de menos de 768px SHALL abrir en vista agenda, y en las demás en vista semana. Sin calendario conectado SHALL decirlo y enlazar a Configuración.

#### Scenario: Selector de clasificación
- **WHEN** un usuario elige el ámbito «Montrel» en el selector y recarga la página
- **THEN** la vista muestra solo los eventos de los calendarios ligados a «Montrel»

#### Scenario: Todos incluye los calendarios sin ámbito
- **WHEN** un usuario elige «Todos» y tiene un calendario activo sin ámbito
- **THEN** la vista muestra también los eventos de ese calendario

#### Scenario: Calendario oculto
- **WHEN** un usuario oculta «Cumpleaños» en la vista
- **THEN** sus eventos dejan de verse en la vista, pero siguen en el asistente y el briefing

#### Scenario: Móvil
- **WHEN** un usuario abre el calendario en una pantalla de 375px
- **THEN** se abre en vista agenda

#### Scenario: Sin calendario
- **WHEN** un usuario sin calendario conectado abre la sección
- **THEN** ve que no tiene calendario conectado y un enlace a Configuración

### Requirement: Cada calendario tiene preferencias propias y puede ligarse a un ámbito
Cada calendario copiado SHALL tener el nombre y el color que da el servidor, que se actualizan en cada sincronización. También SHALL tener unas preferencias que solo viven en Synap y se conservan mientras el calendario exista:

- un color propio opcional en formato `#RRGGBB`;
- si está activo;
- un ámbito opcional: un elemento raíz del árbol de ámbitos del propio usuario.

Un calendario nuevo SHALL empezar activo y sin ámbito. El color con que se muestra SHALL ser el propio, si no el del servidor, y si no uno fijo de una paleta elegido siempre igual para el mismo calendario. Un color propio vacío SHALL volver al del servidor; uno con otro formato SHALL rechazarse con un mensaje en español. Ligar un calendario a un elemento que no es raíz, que no existe, que es de otro usuario o que está archivado SHALL rechazarse con un mensaje en español. Quitar el ámbito SHALL dejar el calendario sin ámbito.

Cuando un ámbito se archiva, sus calendarios SHALL conservar el vínculo, pero SHALL tratarse como sin ámbito mientras siga archivado. Cuando un ámbito se borra, sus calendarios SHALL quedar sin ámbito. Un calendario ligado no SHALL contar como contenido que impide borrar un ámbito.

#### Scenario: Calendario nuevo
- **WHEN** la sincronización encuentra un calendario que no estaba copiado
- **THEN** se copia activo, sin ámbito y con el color del servidor

#### Scenario: Ligado a un ámbito
- **WHEN** un usuario liga «Montrel» a su ámbito «Montrel» y el servidor después le cambia el nombre
- **THEN** el calendario muestra el nombre nuevo y sigue ligado al ámbito «Montrel»

#### Scenario: Elemento que no es raíz
- **WHEN** un usuario intenta ligar un calendario al elemento «Cliente A», que está dentro de «Montrel»
- **THEN** el sistema lo rechaza con un mensaje en español y el calendario no cambia

#### Scenario: Ámbito borrado
- **WHEN** un usuario borra un ámbito vacío al que estaba ligado un calendario
- **THEN** el borrado se hace y el calendario queda sin ámbito

#### Scenario: Color no válido
- **WHEN** un usuario da a un calendario el color «rojo»
- **THEN** el sistema lo rechaza con un mensaje en español y el color no cambia

### Requirement: Migración de la clasificación Personal o Trabajo
Al desplegar este cambio, cada calendario clasificado como «Personal» o «Trabajo» SHALL quedar ligado al ámbito raíz no archivado de su usuario cuyo nombre coincide con esa palabra, sin distinguir mayúsculas ni acentos. Si no existe, SHALL quedar sin ámbito. Ninguna otra preferencia del calendario SHALL cambiar.

#### Scenario: Existe el ámbito «Trabajo»
- **WHEN** un usuario con el ámbito raíz «Trabajo» tenía el calendario «Montrel» clasificado como Trabajo
- **THEN** tras la migración «Montrel» está ligado al ámbito «Trabajo», con su color y su estado activo intactos

#### Scenario: No existe el ámbito
- **WHEN** un usuario sin ningún ámbito llamado «Personal» tenía un calendario clasificado como Personal
- **THEN** tras la migración ese calendario queda sin ámbito

### Requirement: [FRONT] Hábitos en la vista Calendario
La vista «Calendario» SHALL mostrar los hábitos activos con hora en su franja, con su nombre, su color y si están cumplidos, distinguiéndolos de eventos y tareas sin depender solo del color. No SHALL poder arrastrarse. Con un ámbito elegido no SHALL mostrarse ningún hábito. Si no pueden leerse, los eventos y las tareas SHALL verse igualmente.

#### Scenario: Hábito en su franja
- **WHEN** un usuario con «Gimnasio» de lunes a viernes a las 18:00 durante una hora abre la semana
- **THEN** lo ve de 18:00 a 19:00 esos cinco días, y como cumplido en los que marcó

#### Scenario: Con un ámbito elegido
- **WHEN** ese usuario elige el ámbito «Montrel»
- **THEN** «Gimnasio» deja de verse

#### Scenario: Consulta fallida
- **WHEN** falla la lectura de los hábitos
- **THEN** la vista muestra los eventos y las tareas

### Requirement: [FRONT] Mostrar los hábitos sin hora
La vista SHALL ofrecer «Mostrar hábitos sin hora», apagado al principio y recordado en ese dispositivo. Encendido, los hábitos sin hora SHALL verse como elementos de todo el día en sus días.

#### Scenario: Apagado
- **WHEN** un usuario con «Leer» diario y sin hora abre «Calendario» por primera vez
- **THEN** «Leer» no aparece

#### Scenario: Encendido y recordado
- **WHEN** enciende «Mostrar hábitos sin hora» y recarga la página
- **THEN** «Leer» aparece en la franja de todo el día de cada día

### Requirement: [FRONT] Marcar un hábito desde Calendario
Al pulsar un hábito, la vista SHALL mostrar su nombre, su fecha, su hora si la tiene y si está cumplido, con un enlace a «Hábitos». Si ese día puede marcarse, SHALL permitir marcarlo o desmarcarlo sin recargar la página. Si falla, SHALL decirlo y dejarlo como estaba.

#### Scenario: Marcar
- **WHEN** un usuario pulsa «Gimnasio» de hoy y lo marca
- **THEN** se ve como cumplido en la vista

#### Scenario: Día futuro
- **WHEN** un usuario pulsa «Gimnasio» de la semana que viene
- **THEN** ve sus datos sin la acción de marcar

### Requirement: Los hábitos no se escriben en el calendario externo
Crear, cambiar, marcar o borrar un hábito no SHALL crear, cambiar ni borrar ningún evento en el servidor de calendario del usuario.

#### Scenario: Hábito con hora
- **WHEN** un usuario con un calendario conectado crea un hábito a las 18:00
- **THEN** el hábito se ve en Synap y su calendario externo no cambia
