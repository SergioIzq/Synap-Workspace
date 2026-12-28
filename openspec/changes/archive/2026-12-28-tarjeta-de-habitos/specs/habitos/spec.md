## MODIFIED Requirements

### Requirement: [FRONT] Página «Hábitos»
La web SHALL ofrecer una página «Hábitos» en `/app/habitos`, en la navegación lateral y en «Más» en móvil. SHALL mostrar cada hábito activo con su icono y color, su frecuencia, su racha actual, su mejor racha, su porcentaje, los días de la semana en curso y un historial de las semanas anteriores. En la semana y en el historial SHALL verse qué días se cumplieron, cuáles se fallaron y cuáles no estaban programados, sin depender solo del color, y SHALL poder marcarse o desmarcarse los días que la API admite. SHALL permitir crear, editar, archivar, restaurar y borrar (con confirmación) un hábito. Sin hábitos, SHALL mostrar un estado vacío que invite a crear el primero.

#### Scenario: Marcar un día pasado desde la cuadrícula
- **WHEN** un usuario pulsa en la semana en curso o en el historial el día de ayer de «Leer», sin marcar
- **THEN** el día queda marcado y la racha y el porcentaje se actualizan sin recargar la página

#### Scenario: Sin hábitos
- **WHEN** un usuario sin hábitos abre `/app/habitos`
- **THEN** ve un estado vacío con la acción para crear su primer hábito

#### Scenario: Acciones del hábito
- **WHEN** un usuario abre el menú de «Leer» y elige borrar
- **THEN** la web pide confirmación antes de borrarlo

## ADDED Requirements

### Requirement: [FRONT] Marcar hoy desde la tarjeta
Cada tarjeta de un hábito activo programado hoy SHALL ofrecer un botón con texto para marcarlo como cumplido hoy y, si ya lo está, SHALL decirlo y permitir desmarcarlo. Si hoy no está programado, SHALL decir que hoy no toca, sin botón.

#### Scenario: Marcar
- **WHEN** un usuario pulsa «Marcar hoy» en «Gimnasio»
- **THEN** la tarjeta dice que está cumplido hoy, y su semana, su racha y su porcentaje se actualizan sin recargar la página

#### Scenario: Desmarcar
- **WHEN** un usuario pulsa el botón de un hábito ya cumplido hoy
- **THEN** hoy vuelve a quedar pendiente

#### Scenario: Hoy no toca
- **WHEN** «Gimnasio» es de lunes, miércoles y viernes y un usuario abre la página un martes
- **THEN** su tarjeta dice que hoy no toca y no ofrece marcarlo

### Requirement: [FRONT] Hábito sin datos todavía
La tarjeta de un hábito sin ningún día programado transcurrido SHALL sustituir la racha, la mejor racha y el porcentaje por una frase que diga que aún no hay datos. Nunca SHALL mostrar un valor vacío o indefinido.

#### Scenario: Recién creado
- **WHEN** un usuario crea un hábito y no lo marca
- **THEN** la tarjeta dice que aún no hay datos y no muestra ningún porcentaje

#### Scenario: Primer día cumplido
- **WHEN** ese usuario lo marca hoy
- **THEN** la tarjeta muestra racha 1, mejor racha 1 y 100 %

### Requirement: [FRONT] Historial desde la creación
El historial de cada tarjeta SHALL estar plegado al abrir la página y mostrar las semanas anteriores a la actual, desde la semana en que se creó el hábito y hasta completar 8 con la actual. Los días anteriores a la creación SHALL quedar en blanco, sin parecer fallados ni no programados. Un hábito creado esta semana no SHALL ofrecer historial.

#### Scenario: Creado esta semana
- **WHEN** un usuario crea hoy «Gimnasio» y mira su tarjeta
- **THEN** ve solo la semana en curso, sin cuadros de semanas anteriores

#### Scenario: Creado hace tres semanas
- **WHEN** un usuario despliega el historial de un hábito creado un miércoles de hace tres semanas
- **THEN** ve tres semanas, y el lunes y el martes de la primera están en blanco

#### Scenario: Hábito antiguo
- **WHEN** un usuario despliega el historial de un hábito creado hace un año
- **THEN** ve las 7 semanas anteriores a la actual
