## ADDED Requirements

### Requirement: Tiempo reservado de un elemento en la semana
El sistema SHALL devolver, junto al tiempo dedicado a un elemento, el reservado en la semana en curso, de lunes a domingo en la zona del usuario. SHALL contar los bloques del elemento y de sus descendientes, y los de las tareas de todos ellos, pasados y futuros, en calendarios activos. Los ratos que coinciden SHALL contar una sola vez. Sin calendario conectado, SHALL indicarse que no se conoce, sin fallar.

#### Scenario: Ratos de varios elementos
- **WHEN** esta semana hay 2 horas reservadas para «Universidad» y una para su hija «Física», a otra hora
- **THEN** «Universidad» tiene 3 horas reservadas esta semana

#### Scenario: Tarea dentro del rato
- **WHEN** «Universidad» tiene reservado de 16:00 a 18:00 y su tarea «Práctica 2», de 16:00 a 17:15
- **THEN** cuentan 2 horas

#### Scenario: Sin calendario
- **WHEN** un usuario sin calendario conectado pide el tiempo de un elemento
- **THEN** recibe el dedicado, y el reservado como desconocido

### Requirement: [FRONT] Tiempo reservado en la página de elemento
La página de un elemento SHALL mostrar los ratos reservados para él, los pasados atenuados, y permitir reservar, mover y quitar con el mismo diálogo y la misma confirmación que en una tarea. Sin calendario conectado, SHALL decirlo y enlazar a Configuración. En un elemento archivado SHALL verse sin la acción de reservar. Si los ratos no pueden leerse, el resto de la página SHALL verse igualmente.

#### Scenario: Reservar desde el elemento
- **WHEN** un usuario abre «Universidad», que tiene ligado el calendario «Clases», y reserva sin cambiar nada
- **THEN** se crea un rato de una hora en «Clases», en el primer hueco libre, y aparece en la página sin recargar

#### Scenario: Solo los suyos
- **WHEN** «Cálculo», hija de «Universidad», tiene un rato reservado y el usuario abre «Universidad»
- **THEN** ese rato no aparece en la lista, pero cuenta en el tiempo reservado de la semana

#### Scenario: Elemento archivado
- **WHEN** un usuario abre un elemento archivado con un rato para mañana
- **THEN** puede verlo, moverlo y quitarlo, pero no reservar otro

### Requirement: [FRONT] Dedicado frente a reservado
La página de un elemento con tiempo reservado esta semana SHALL mostrar lo dedicado esta semana frente a lo reservado. Sin tiempo reservado, o si no se conoce, SHALL mostrar solo lo dedicado.

#### Scenario: Semana a medias
- **WHEN** esta semana un usuario reservó 5 horas para «Universidad» y le ha dedicado 3
- **THEN** su página muestra 3 horas de 5 reservadas esta semana

#### Scenario: Reservado sin empezar
- **WHEN** ha reservado 2 horas y no ha dedicado nada
- **THEN** ve que lleva 0 minutos de 2 horas reservadas

### Requirement: [FRONT] Avisar al borrar un elemento con ratos reservados
Los ratos reservados no SHALL impedir borrar un elemento. Si tiene ratos próximos, la confirmación SHALL avisar de que sus eventos seguirán en el calendario.

#### Scenario: Borrar con un rato próximo
- **WHEN** un usuario borra un elemento vacío que tiene un rato reservado para mañana
- **THEN** la confirmación lo avisa, y al aceptar el elemento se borra y el evento sigue en su calendario
