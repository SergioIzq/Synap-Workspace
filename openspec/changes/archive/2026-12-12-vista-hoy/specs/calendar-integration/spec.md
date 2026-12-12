## ADDED Requirements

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

## REMOVED Requirements

### Requirement: Cada calendario tiene preferencias propias y una clasificación Personal o Trabajo
**Reason**: La clasificación Personal o Trabajo era una taxonomía paralela a los ámbitos. La sustituye el vínculo de cada calendario con un ámbito.
**Migration**: Ver «Migración de la clasificación Personal o Trabajo». La API de calendarios deja de aceptar y devolver `scope` y pasa a usar `areaId`.

## MODIFIED Requirements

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
