# habitos Specification

## Purpose

Permite al usuario seguir hábitos que se repiten (diarios o en días concretos de la semana), marcar cada día si los cumplió y ver su constancia con rachas y porcentaje de cumplimiento, en la API y en la web.

## Requirements

### Requirement: Crear y editar un hábito
El usuario SHALL poder crear un hábito con un nombre obligatorio de hasta 100 caracteres, un icono y un color opcionales y una frecuencia: diaria, o un conjunto no vacío de días de la semana. SHALL poder cambiar después cualquiera de esos datos; cambiar la frecuencia SHALL conservar los días ya marcados. Un usuario SHALL poder tener como mucho 50 hábitos activos. Los hábitos de un usuario SHALL ser invisibles para los demás: un hábito ajeno SHALL tratarse como inexistente.

#### Scenario: Hábito diario
- **WHEN** un usuario crea el hábito «Leer» con frecuencia diaria
- **THEN** el hábito queda programado todos los días

#### Scenario: Días concretos
- **WHEN** un usuario crea el hábito «Gimnasio» para lunes, miércoles y viernes
- **THEN** el hábito queda programado solo esos días

#### Scenario: Sin días
- **WHEN** un usuario crea un hábito por días de la semana sin elegir ninguno
- **THEN** el sistema lo rechaza con un mensaje de validación en español

#### Scenario: Hábito ajeno
- **WHEN** un usuario intenta editar un hábito de otro usuario
- **THEN** el sistema responde como si el hábito no existiera

### Requirement: Marcar y desmarcar un día
El usuario SHALL poder marcar un hábito como cumplido en un día y desmarcarlo. El día SHALL ser hoy o uno de los 7 días anteriores, según la zona horaria del usuario, y SHALL ser un día programado para ese hábito y no anterior a su creación. Marcar un día ya marcado o desmarcar uno sin marcar SHALL no cambiar nada y no ser un error. Un hábito archivado SHALL no admitir marcas.

#### Scenario: Marcar hoy
- **WHEN** un usuario marca «Leer» como cumplido hoy
- **THEN** hoy queda marcado para «Leer»

#### Scenario: Olvidó marcarlo ayer
- **WHEN** un usuario marca «Leer» como cumplido ayer
- **THEN** ayer queda marcado y la racha lo cuenta

#### Scenario: Día futuro o demasiado antiguo
- **WHEN** un usuario intenta marcar un hábito mañana o hace 10 días
- **THEN** el sistema lo rechaza con un mensaje de validación en español

#### Scenario: Día no programado
- **WHEN** un usuario intenta marcar «Gimnasio» (lunes, miércoles y viernes) un martes
- **THEN** el sistema lo rechaza con un mensaje de validación en español

#### Scenario: Según la zona del usuario
- **WHEN** un usuario en Europe/Madrid marca un hábito a las 00:30 hora local del 13 de diciembre
- **THEN** el día marcado es el 13 de diciembre

### Requirement: Rachas y porcentaje de cumplimiento
Para cada hábito, el sistema SHALL calcular, contando solo los días programados desde su creación:

- la racha actual: los días programados consecutivos cumplidos que terminan en el último día programado ya cumplido, siempre que entre ese día y hoy no haya ningún día programado pasado sin cumplir (hoy sin marcar no rompe la racha);
- la mejor racha de toda su historia;
- el porcentaje de cumplimiento de los últimos 30 días: días programados cumplidos entre días programados transcurridos en ese periodo, sin contar hoy si aún no está marcado, redondeado al entero.

Un hábito sin ningún día programado transcurrido SHALL mostrar racha 0 y porcentaje vacío.

#### Scenario: Racha con hoy pendiente
- **WHEN** un usuario cumplió «Leer» los últimos 5 días y aún no lo ha marcado hoy
- **THEN** su racha actual es 5

#### Scenario: Racha rota
- **WHEN** un usuario cumplió «Leer» hace 3 y 2 días, no ayer, y hoy sí
- **THEN** su racha actual es 1 y su mejor racha es al menos 2

#### Scenario: Días no programados no rompen la racha
- **WHEN** «Gimnasio» es de lunes, miércoles y viernes y el usuario lo cumplió el lunes, el miércoles y el viernes, y hoy es domingo
- **THEN** su racha actual es 3

#### Scenario: Porcentaje
- **WHEN** en los últimos 30 días un hábito tuvo 12 días programados transcurridos y el usuario cumplió 9
- **THEN** su porcentaje de cumplimiento es 75

#### Scenario: Recién creado
- **WHEN** un usuario crea hoy un hábito y no lo marca
- **THEN** su racha actual es 0 y su porcentaje aparece vacío

### Requirement: Consultar los hábitos
El sistema SHALL devolver los hábitos activos del usuario en el orden en que los creó, cada uno con su frecuencia, si está programado hoy, si está cumplido hoy, sus estadísticas y los días marcados de las últimas 8 semanas. Los hábitos archivados SHALL consultarse aparte, con su historial.

#### Scenario: Lista con estado de hoy
- **WHEN** un usuario con «Leer» cumplido hoy y «Gimnasio» sin cumplir consulta sus hábitos un lunes
- **THEN** recibe los dos, «Leer» marcado hoy y «Gimnasio» programado y sin marcar

### Requirement: Archivar y borrar un hábito
El usuario SHALL poder archivar un hábito, que deja de aparecer en la lista y en «Hoy» pero conserva sus días marcados, y SHALL poder restaurarlo. Borrar un hábito SHALL eliminarlo con todo su historial de forma definitiva.

#### Scenario: Archivar
- **WHEN** un usuario archiva «Meditar»
- **THEN** «Meditar» deja de aparecer en su lista y en «Hoy», y al restaurarlo conserva sus días marcados

#### Scenario: Borrar
- **WHEN** un usuario borra «Meditar»
- **THEN** el hábito y todos sus días marcados desaparecen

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
