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
La web SHALL ofrecer una página «Hábitos» en `/app/habitos`, en la navegación lateral y en «Más» en móvil. SHALL mostrar cada hábito activo con su icono y color, su frecuencia, su racha actual, su mejor racha, su porcentaje y una cuadrícula de las últimas semanas en la que se ve qué días se cumplieron, cuáles se fallaron y cuáles no estaban programados, y en la que se pueden marcar o desmarcar los días que la API admite. SHALL permitir crear, editar, archivar, restaurar y borrar (con confirmación) un hábito. Sin hábitos, SHALL mostrar un estado vacío que invite a crear el primero.

#### Scenario: Marcar un día pasado desde la cuadrícula
- **WHEN** un usuario pulsa en la cuadrícula el día de ayer de «Leer», sin marcar
- **THEN** el día queda marcado y la racha y el porcentaje se actualizan sin recargar la página

#### Scenario: Sin hábitos
- **WHEN** un usuario sin hábitos abre `/app/habitos`
- **THEN** ve un estado vacío con la acción para crear su primer hábito
