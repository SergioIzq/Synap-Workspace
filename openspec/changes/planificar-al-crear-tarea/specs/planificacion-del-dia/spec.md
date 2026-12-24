## ADDED Requirements

### Requirement: Buscar el primer hueco para una duración
El sistema SHALL devolver a cada usuario el primer rato libre donde quepa entera una duración de 15 minutos a 12 horas, desde el momento indicado, o desde ahora si no indica ninguno o ya ha pasado, y hasta 60 días después de hoy. SHALL usar un horario, una pausa opcional y la zona horaria del usuario, con las mismas reglas de ocupación y de cuarto de hora en punto que el plan del día. Los sábados y domingos solo SHALL usarse si se pide. Un rato no SHALL repartirse entre dos días.

#### Scenario: Primer día con sitio
- **WHEN** un usuario busca 90 minutos con un horario de 9:00 a 19:00, hoy no le queda ningún hueco de esa duración y mañana está libre desde las 10:00
- **THEN** recibe mañana de 10:00 a 11:30

#### Scenario: Desde el final de una actividad
- **WHEN** busca una hora a partir de las 11:00 y tiene otra actividad de 11:00 a 12:30
- **THEN** recibe de 12:30 a 13:30

#### Scenario: No cabe en lo que queda del día
- **WHEN** busca dos horas a partir de las 18:00 con un horario que acaba a las 19:00
- **THEN** recibe el primer hueco del siguiente día laborable

#### Scenario: Fin de semana
- **WHEN** busca un viernes a las 20:00 sin pedir fines de semana
- **THEN** el hueco es el lunes o después

#### Scenario: Fin de semana incluido
- **WHEN** busca un viernes a las 20:00 pidiendo fines de semana y el sábado está libre
- **THEN** el hueco es el sábado al empezar su horario

#### Scenario: Sin sitio en 60 días
- **WHEN** la duración pedida no cabe en ningún día de los próximos 60
- **THEN** la respuesta dice que no hay hueco, sin error

#### Scenario: Entradas no válidas
- **WHEN** se busca una duración de 5 minutos o con un horario que acaba antes de empezar
- **THEN** el sistema lo rechaza con un mensaje en español

### Requirement: Hueco respecto a la fecha límite
Si se indica una fecha límite, la respuesta SHALL decir si el hueco encontrado es posterior a ella. El propio día límite SHALL contar como a tiempo, hasta el final del horario.

#### Scenario: El mismo día límite
- **WHEN** la tarea vence el jueves y el primer hueco es el jueves de 17:00 a 18:00
- **THEN** la respuesta indica que llega a tiempo

#### Scenario: Nada antes de la fecha límite
- **WHEN** la tarea vence el jueves y el primer hueco es el viernes a las 9:00
- **THEN** la respuesta devuelve ese hueco indicando que es posterior a la fecha límite

### Requirement: La búsqueda de hueco solo lee
Buscar un hueco no SHALL cambiar ninguna tarea, escribir en el calendario ni usar un modelo de IA. SHALL usar la copia de eventos de Synap, sin esperar al servidor de calendario, e indicar desde cuándo no se sincroniza. Al buscar para un bloque que se mueve, ese mismo bloque no SHALL contar como ocupado.

#### Scenario: Servidor caído
- **WHEN** el servidor CalDAV no responde
- **THEN** la búsqueda usa la copia e indica la última sincronización correcta

#### Scenario: Mover un bloque
- **WHEN** se busca sitio para mover un bloque de 10:00 a 11:00 y el resto de la mañana está libre
- **THEN** el rato de 10:00 a 11:00 cuenta como libre

## MODIFIED Requirements

### Requirement: Proponer el plan de un día
El sistema SHALL ofrecer a cada usuario una propuesta de plan para hoy o para mañana, en su zona horaria, a partir de un horario con inicio y fin, una pausa opcional y un ámbito opcional. La propuesta SHALL contener las tareas colocadas, cada una con su inicio, su fin y si su duración es estimada o supuesta; los eventos del día; las candidatas que no caben; y cuántas quedan fuera por tener ya tiempo reservado. Con los mismos datos y a la misma hora SHALL dar siempre el mismo resultado. Calcularla no SHALL cambiar ninguna tarea, escribir en el calendario, usar un modelo de IA ni necesitar una clave de Groq. SHALL rechazarse con un mensaje en español otro día, un horario cuyo fin no sea posterior a su inicio y una pausa que no quede dentro del horario. Un ámbito inexistente, ajeno, archivado o que no es raíz SHALL rechazarse como inexistente.

#### Scenario: Plan de mañana
- **WHEN** un usuario pide el plan de mañana de 9:00 a 14:00, tiene una reunión de 10:00 a 11:00 y dos tareas candidatas de una hora
- **THEN** la propuesta coloca la primera de 9:00 a 10:00 y la segunda de 11:00 a 12:00

#### Scenario: Sin clave de Groq
- **WHEN** un usuario sin clave de Groq pide el plan de hoy
- **THEN** recibe la propuesta igual que cualquier otro

#### Scenario: Nada se guarda
- **WHEN** un usuario pide un plan y no lo acepta
- **THEN** su calendario y sus tareas siguen como estaban

#### Scenario: Día no admitido
- **WHEN** se pide el plan de ayer o de dentro de tres días
- **THEN** el sistema lo rechaza con un mensaje en español

#### Scenario: Ámbito ajeno
- **WHEN** un usuario pide el plan con un ámbito de otro usuario
- **THEN** el sistema responde como si el ámbito no existiera

### Requirement: Qué tareas entran en el plan
SHALL ser candidatas las tareas no hechas del usuario, de elementos sin archivar ni ancestros archivados, que cumplan alguna de estas condiciones respecto al día planificado: su fecha límite es ese día o anterior, están «en curso», o vencen en los 7 días siguientes. Con un ámbito, SHALL contar solo las de ese ámbito. Una tarea con un bloque sin terminar en ese día no SHALL ser candidata. Tampoco SHALL serlo la que tiene un bloque sin terminar cualquier otro día si acaba, como tarde, en su fecha límite.

Las candidatas SHALL ordenarse así:
1. Las que vencen ese día o antes, después las demás «en curso» y por último el resto.
2. Dentro de cada grupo, por prioridad de alta a baja.
3. A igual prioridad, por fecha límite, de la más antigua a la más lejana y sin fecha al final.
4. A igual fecha, la creada antes.

#### Scenario: Urgencia antes que prioridad
- **WHEN** una tarea de prioridad media vence hoy y otra de prioridad alta vence en 5 días
- **THEN** el plan de hoy coloca primero la que vence hoy

#### Scenario: Tarea lejana o sin fecha
- **WHEN** una tarea «por hacer» no tiene fecha límite o vence dentro de 20 días
- **THEN** no entra en el plan

#### Scenario: Ya tiene tiempo reservado
- **WHEN** una tarea que vence hoy tiene un bloque para esta tarde
- **THEN** no se vuelve a colocar y cuenta entre las que ya tienen tiempo reservado

#### Scenario: Bloque ya pasado
- **WHEN** una tarea sin hacer que vence hoy tuvo un bloque que terminó hace una hora
- **THEN** vuelve a ser candidata para el plan de hoy

#### Scenario: Reservada para otro día a tiempo
- **WHEN** una tarea que vence el viernes tiene un bloque el jueves y el usuario pide el plan del miércoles
- **THEN** no se coloca y cuenta entre las que ya tienen tiempo reservado

#### Scenario: Reservada después de vencer
- **WHEN** una tarea que vence hoy tiene su único bloque pasado mañana
- **THEN** sigue siendo candidata para el plan de hoy
