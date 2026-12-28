## ADDED Requirements

### Requirement: Hora y duración de un hábito
Un hábito SHALL poder tener una hora de inicio y una duración, opcionales y siempre juntas, iguales para todos sus días. La duración SHALL ser de 15 minutos a 12 horas y el hábito SHALL terminar el mismo día en que empieza. La hora SHALL ser la del reloj del usuario, también tras un cambio de hora. Añadirla, cambiarla o quitarla SHALL conservar los días marcados y no SHALL afectar a las rachas ni al porcentaje.

#### Scenario: Hábito con hora
- **WHEN** un usuario crea «Gimnasio» de lunes a viernes a las 18:00 durante una hora
- **THEN** el hábito queda de 18:00 a 19:00 todos esos días

#### Scenario: Quitar la hora
- **WHEN** un usuario quita la hora de un hábito con días marcados
- **THEN** el hábito queda sin hora y conserva sus días marcados y su racha

#### Scenario: Solo la hora
- **WHEN** se envía un hábito con hora y sin duración
- **THEN** el sistema lo rechaza con un mensaje de validación en español

#### Scenario: Pasa de medianoche
- **WHEN** un usuario pone un hábito a las 23:30 durante una hora
- **THEN** el sistema lo rechaza con un mensaje de validación en español

#### Scenario: Marcar fuera de su hora
- **WHEN** un usuario marca a las 9:00 un hábito de las 18:00
- **THEN** el día queda cumplido

### Requirement: Consultar los hábitos por fechas
El sistema SHALL devolver a cada usuario, para un intervalo de hasta 62 días, los días de sus hábitos activos: los programados desde su creación y los cumplidos. Cada uno SHALL indicar su hábito, su hora y duración si las tiene, si está cumplido y si puede marcarse. Un intervalo más largo o cuyo fin sea anterior a su inicio SHALL rechazarse con un mensaje en español.

#### Scenario: Semana con días cumplidos
- **WHEN** «Gimnasio» es de lunes, miércoles y viernes, se cumplió el lunes y un usuario consulta esa semana
- **THEN** recibe los tres días, solo el lunes como cumplido

#### Scenario: Antes de crearlo
- **WHEN** un usuario consulta un mes anterior a la creación del hábito
- **THEN** no recibe ningún día de ese hábito

#### Scenario: Día futuro
- **WHEN** el intervalo incluye un día programado de la semana que viene
- **THEN** ese día aparece sin cumplir y sin poder marcarse

#### Scenario: Archivado o ajeno
- **WHEN** hay hábitos archivados o de otro usuario en esas fechas
- **THEN** no aparecen

#### Scenario: Intervalo demasiado largo
- **WHEN** un usuario pide 90 días
- **THEN** el sistema lo rechaza con un mensaje en español

### Requirement: [FRONT] Elegir y ver la hora de un hábito
El diálogo de crear y editar un hábito SHALL permitir añadir una hora con su duración, que al principio SHALL ser de una hora, y quitarla. La tarjeta de un hábito con hora SHALL mostrarla junto a sus días.

#### Scenario: Añadir la hora
- **WHEN** un usuario añade las 18:00 a «Gimnasio» sin tocar la duración y guarda
- **THEN** la tarjeta dice que es de 18:00 a 19:00

#### Scenario: Sin hora
- **WHEN** un usuario crea un hábito sin añadir hora
- **THEN** la tarjeta muestra solo sus días
