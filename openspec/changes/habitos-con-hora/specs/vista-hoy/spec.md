## MODIFIED Requirements

### Requirement: [FRONT] Línea de tiempo del día
La página «Hoy» SHALL situar los eventos, los recordatorios y los hábitos con hora del día en una línea de tiempo según su hora, con el color de su calendario en los eventos, su título y su hora, y su calendario y su lugar accesibles. SHALL cubrir al menos de 8:00 a 22:00 y ampliarse hasta incluir lo que quede fuera. SHALL señalar la hora actual, avanzar con ella y distinguir lo que ya ha terminado. Un hábito SHALL distinguirse de un evento y verse como hecho solo si está cumplido, no porque haya pasado su hora. Los elementos que se solapan SHALL verse todos, sin taparse. Los de todo el día SHALL mostrarse aparte, sin hora. Un evento que empieza antes o termina después del día SHALL recortarse al día. En móvil SHALL mostrarse como una lista vertical en orden de hora. Con más eventos o recordatorios de los que envía la consulta, SHALL indicar cuántos faltan y enlazar a su página. Si el calendario no se sincroniza, SHALL avisarlo. Sin eventos, recordatorios ni hábitos con hora, la línea SHALL omitirse.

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
- **THEN** ve los eventos, recordatorios y hábitos con hora en una lista vertical por hora, sin desplazamiento horizontal

#### Scenario: Lector de pantalla
- **WHEN** un usuario recorre la línea con un lector de pantalla
- **THEN** oye los eventos, recordatorios y hábitos con hora en orden de hora, cada uno con su hora

#### Scenario: Hábito con hora
- **WHEN** un usuario tiene «Gimnasio» de 18:00 a 19:00 hoy
- **THEN** aparece en la línea en ese rato y se distingue de un evento

#### Scenario: Hábito pasado sin cumplir
- **WHEN** son las 20:00 y no ha marcado «Gimnasio»
- **THEN** aparece en la línea sin verse como hecho, y al marcarlo pasa a verse como hecho sin recargar la página

## ADDED Requirements

### Requirement: Hora de los hábitos en «Hoy»
Cada hábito de la consulta «Hoy» SHALL incluir su hora y su duración si las tiene, y la sección «Hábitos» de la página SHALL mostrar esa hora. Los hábitos con hora SHALL seguir en esa sección, donde se marcan.

#### Scenario: Con hora
- **WHEN** «Gimnasio», a las 18:00, está programado hoy
- **THEN** la sección «Hábitos» lo muestra con su hora y permite marcarlo

#### Scenario: Sin hora
- **WHEN** «Leer» no tiene hora
- **THEN** aparece en la sección «Hábitos» y no en la línea de tiempo
