## MODIFIED Requirements

### Requirement: Filtrar «Hoy» por ámbito
La consulta «Hoy» SHALL aceptar un ámbito opcional. Con un ámbito, SHALL devolver solo las tareas y las sesiones de pomodoro de elementos de ese ámbito y los eventos de calendarios ligados a ese ámbito; los recordatorios, los hábitos y la nota rescatada SHALL omitirse. Un ámbito que no existe, que es de otro usuario o que está archivado SHALL rechazarse como inexistente.

#### Scenario: Solo Montrel
- **WHEN** un usuario filtra «Hoy» por el ámbito «Montrel»
- **THEN** ve solo las tareas de elementos de «Montrel» y los eventos de calendarios ligados a «Montrel»

#### Scenario: Ámbito ajeno
- **WHEN** un usuario filtra «Hoy» por un ámbito de otro usuario
- **THEN** el sistema responde como si el ámbito no existiera

#### Scenario: Hábitos con filtro
- **WHEN** un usuario con hábitos programados hoy filtra «Hoy» por un ámbito
- **THEN** la sección de hábitos no aparece

#### Scenario: Sesiones con filtro
- **WHEN** un usuario con sesiones de hoy en «Cálculo» y en «Montrel» filtra «Hoy» por «Universidad», de la que cuelga «Cálculo»
- **THEN** ve solo la de «Cálculo»

### Requirement: [FRONT] Línea de tiempo del día
La página «Hoy» SHALL situar los eventos, los recordatorios, los hábitos con hora y las sesiones de pomodoro terminadas del día en una línea de tiempo según su hora, con el color de su calendario en los eventos, su título y su hora, y su calendario y su lugar accesibles. SHALL cubrir al menos de 8:00 a 22:00 y ampliarse hasta incluir lo que quede fuera. SHALL señalar la hora actual, avanzar con ella y distinguir lo que ya ha terminado. Un hábito SHALL distinguirse de un evento y verse como hecho solo si está cumplido, no porque haya pasado su hora. Una sesión SHALL distinguirse de lo planificado sin depender solo del color, con su tarea o, si no tiene, su elemento, y el tiempo dedicado. Las seguidas de la misma tarea y el mismo elemento, separadas por 30 minutos o menos, SHALL verse como una sola con cuántas son. Los elementos que se solapan SHALL verse todos, sin taparse. Los de todo el día SHALL mostrarse aparte, sin hora. Un evento o una sesión que empieza antes o termina después del día SHALL recortarse al día. En móvil SHALL mostrarse como una lista vertical en orden de hora. Con más eventos o recordatorios de los que envía la consulta, SHALL indicar cuántos faltan y enlazar a su página; con más sesiones, SHALL indicar cuántas faltan. Si el calendario no se sincroniza, SHALL avisarlo. Sin eventos, recordatorios, hábitos con hora ni sesiones, la línea SHALL omitirse.

#### Scenario: Eventos y hora actual
- **WHEN** son las 13:35 y un usuario tiene una reunión de 10:00 a 11:00 y una clase de 16:00 a 18:00
- **THEN** ve la reunión como terminada, la marca de las 13:35 y después la clase

#### Scenario: Eventos solapados
- **WHEN** dos eventos ocurren de 10:00 a 11:00
- **THEN** ambos se ven con su título y su hora

#### Scenario: Evento de madrugada
- **WHEN** un usuario tiene un evento de 6:00 a 7:00
- **THEN** la línea empieza a las 6:00 o antes y el evento aparece en ella

#### Scenario: Evento de todo el día
- **WHEN** un usuario tiene un evento de todo el día
- **THEN** aparece junto a la línea con la indicación «Todo el día»

#### Scenario: Recordatorio
- **WHEN** un usuario tiene un recordatorio a las 17:30
- **THEN** aparece en la línea a esa hora y se distingue de un evento

#### Scenario: Línea en móvil
- **WHEN** un usuario abre «Hoy» en una pantalla de 375px
- **THEN** ve los eventos, recordatorios, hábitos con hora y sesiones en una lista vertical por hora, sin desplazamiento horizontal

#### Scenario: Lector de pantalla
- **WHEN** un usuario recorre la línea con un lector de pantalla
- **THEN** oye los eventos, recordatorios, hábitos con hora y sesiones en orden de hora, cada uno con su hora

#### Scenario: Hábito con hora
- **WHEN** un usuario tiene «Gimnasio» de 18:00 a 19:00 hoy
- **THEN** aparece en la línea en ese rato y se distingue de un evento

#### Scenario: Hábito pasado sin cumplir
- **WHEN** son las 20:00 y no ha marcado «Gimnasio»
- **THEN** aparece en la línea sin verse como hecho, y al marcarlo pasa a verse como hecho sin recargar la página

#### Scenario: Planificado y hecho
- **WHEN** un usuario tenía reservado «Práctica 2» de 10:00 a 11:00 e hizo un pomodoro de 10:20 a 10:45
- **THEN** ve el bloque y la sesión, cada uno a su hora y distinguibles

#### Scenario: Pomodoros seguidos
- **WHEN** hace tres pomodoros completos de «Práctica 2» con descansos de 5 minutos
- **THEN** la línea muestra un solo elemento con tres pomodoros y 1 hora y 15 minutos

#### Scenario: Día solo con sesiones
- **WHEN** un usuario sin eventos, recordatorios ni hábitos con hora termina un pomodoro
- **THEN** la línea aparece con esa sesión sin recargar la página

## ADDED Requirements

### Requirement: Sesiones de hoy en la consulta
La consulta «Hoy» SHALL incluir las sesiones de pomodoro terminadas que coinciden con el día local del usuario, por hora de inicio, cada una con su inicio, su fin, su tiempo dedicado, si fue completa, su tarea si la tiene y su elemento con su color. SHALL seguir el mismo límite de elementos que las demás secciones. No SHALL incluir el pomodoro en marcha.

#### Scenario: Sesiones del día
- **WHEN** un usuario terminó ayer un pomodoro y hoy dos
- **THEN** la consulta devuelve los dos de hoy

#### Scenario: Tarea hecha o elemento archivado
- **WHEN** después de la sesión completa la tarea o archiva su elemento
- **THEN** la sesión sigue apareciendo

### Requirement: [FRONT] Descartar una sesión desde «Hoy»
Al pulsar una sesión en la línea de tiempo, la web SHALL mostrar sus datos, enlazar a su tarea o a su elemento y permitir descartarla, pidiendo confirmación. Si el elemento agrupa varias, SHALL listarlas y permitir descartar cada una.

#### Scenario: Descartar una de un grupo
- **WHEN** un usuario abre un grupo de tres pomodoros y descarta el segundo
- **THEN** la línea muestra dos pomodoros y 50 minutos sin recargar la página
