# vista-hoy Specification

## Purpose
Reúne en una sola página de inicio lo que toca en el día local del usuario: tareas vencidas, de hoy y en curso, eventos, recordatorios y una nota rescatada, con filtro por ámbito y acciones rápidas para despachar las tareas sin salir de ella.

## Requirements

### Requirement: Lo que toca hoy en una sola consulta
El sistema SHALL ofrecer a cada usuario una consulta «Hoy» resuelta en su zona horaria, con su día local como referencia, que devuelva en secciones separadas:

- sus tareas vencidas: no hechas, con fecha límite anterior a hoy, de la más antigua a la más reciente;
- las tareas que vencen hoy, incluidas las que se completaron hoy, marcadas como hechas;
- las tareas «en curso» sin fecha límite o con fecha posterior a hoy;
- los eventos de hoy de sus calendarios activos, leídos de la copia de Synap y ordenados como en el briefing;
- sus recordatorios pendientes con vencimiento dentro del día local;
- sus hábitos activos programados para hoy, en el orden en que los creó, cada uno con si está cumplido hoy y su racha actual (spec `habitos`);
- como mucho una nota dormida rescatada, elegida con los mismos criterios que el briefing.

Las tareas de elementos archivados o con un ancestro archivado no SHALL aparecer. Cada tarea SHALL incluir su elemento, con su color, y el ámbito al que pertenece. Cada sección SHALL limitarse a un número máximo de elementos que fija el sistema e indicar el total cuando muestra solo algunos. La consulta SHALL responder aunque el servidor de calendario no responda, indicando desde cuándo no se sincroniza.

#### Scenario: Tareas vencidas y de hoy
- **WHEN** un usuario tiene una tarea no hecha que venció ayer, otra que vence hoy y otra que vence mañana
- **THEN** la consulta devuelve la de ayer en vencidas, la de hoy en «vencen hoy» y no devuelve la de mañana

#### Scenario: Tarea completada hoy
- **WHEN** un usuario completa hoy una tarea que vence hoy
- **THEN** sigue apareciendo en «vencen hoy», marcada como hecha

#### Scenario: Día según la zona del usuario
- **WHEN** un usuario en Europe/Madrid consulta «Hoy» a las 00:30 hora local del 13 de diciembre
- **THEN** las tareas que vencen el 13 de diciembre aparecen en «vencen hoy»

#### Scenario: Elemento archivado
- **WHEN** una tarea vencida pertenece a un elemento cuyo ámbito está archivado
- **THEN** no aparece en la consulta

#### Scenario: Calendario sin conexión
- **WHEN** el servidor CalDAV del usuario no responde
- **THEN** la consulta devuelve los eventos de la copia e indica la hora de la última sincronización correcta

#### Scenario: Hábitos de hoy
- **WHEN** un usuario tiene «Leer» diario, ya cumplido hoy, y «Gimnasio» de lunes, miércoles y viernes, y hoy es martes
- **THEN** la sección de hábitos devuelve «Leer» marcado como cumplido y no devuelve «Gimnasio»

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

### Requirement: Acciones rápidas sobre las tareas de «Hoy»
Desde «Hoy», el usuario SHALL poder completar una tarea y pasar su fecha límite al día siguiente de su día local («Para mañana»). Ambas acciones SHALL tener el mismo efecto que hacerlas desde el detalle de la tarea, incluida la cancelación de recordatorios al completar.

#### Scenario: Para mañana
- **WHEN** un usuario pulsa «Para mañana» en una tarea vencida
- **THEN** su fecha límite pasa a ser mañana y deja de aparecer en vencidas

#### Scenario: Completar desde Hoy
- **WHEN** un usuario completa desde «Hoy» una tarea con un recordatorio pendiente
- **THEN** la tarea queda hecha y su recordatorio pendiente se cancela

### Requirement: [FRONT] Página «Hoy» como inicio
La web SHALL ofrecer una página «Hoy» en `/app/hoy`, que SHALL ser el destino de `/app` y de `/` con sesión iniciada, y la primera entrada de la navegación lateral y de la barra inferior en móvil. SHALL mostrar la fecha local y una frase que resuma lo que queda: eventos por terminar, tareas de vencidas y de «vencen hoy» sin hacer, y cuántas de ellas han vencido. SHALL mostrar los eventos y los recordatorios en una línea de tiempo del día (requisito «Línea de tiempo del día») y, debajo, las tareas en el orden vencidas, vencen hoy y en curso, seguidas de los hábitos y la nota rescatada, omitiendo las secciones vacías. En escritorio, los hábitos y la nota rescatada SHALL ir en una segunda columna junto a las tareas cuando haya espacio; si no hay ninguna tarea, SHALL ocupar su lugar. Cuando todas están vacías, SHALL mostrar un estado vacío que lo diga. Cada tarea SHALL mostrar su título, su elemento con su color, su prioridad cuando es alta y su progreso de checklist, y abrir su detalle al pulsarla; cada evento, su hora o «todo el día» y su calendario; cada hábito, su icono, su nombre, su racha y un control para marcarlo o desmarcarlo como cumplido hoy. SHALL ofrecer un selector de ámbito («Todos» y cada ámbito no archivado) que la web recuerda en ese dispositivo. Tras una acción rápida o al marcar un hábito, SHALL actualizar la página sin recargarla.

#### Scenario: Abrir la web
- **WHEN** un usuario con sesión iniciada abre `/`
- **THEN** llega a la página «Hoy»

#### Scenario: Resumen del día
- **WHEN** a un usuario le quedan dos eventos, tiene dos tareas vencidas y dos que vencen hoy sin hacer
- **THEN** la página dice que le quedan dos eventos y cuatro tareas, y que dos han vencido

#### Scenario: Dos columnas en escritorio
- **WHEN** un usuario con tareas y hábitos abre «Hoy» en una ventana de 1440px
- **THEN** ve las tareas y los hábitos uno junto a otro

#### Scenario: Día sin nada
- **WHEN** un usuario no tiene tareas, eventos, hábitos ni recordatorios para hoy
- **THEN** la página muestra un estado vacío que dice que no hay nada pendiente para hoy

#### Scenario: Filtro recordado
- **WHEN** un usuario elige el ámbito «Universidad» y recarga la página
- **THEN** la página sigue filtrada por «Universidad»

#### Scenario: Móvil
- **WHEN** un usuario abre la web instalada en una pantalla de 375px
- **THEN** «Hoy» es la primera pestaña de la barra inferior y se abre al iniciar

#### Scenario: Marcar un hábito desde Hoy
- **WHEN** un usuario marca «Leer» en la sección de hábitos de «Hoy»
- **THEN** «Leer» aparece cumplido y su racha se actualiza sin recargar la página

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

### Requirement: [FRONT] Sección «Dinero» en «Hoy»
Con Kash conectado y sin filtro por ámbito, «Hoy» SHALL mostrar los avisos de Kash (spec `conexion-kash`) en una sección «Dinero»: primero las cuentas que quedarán en negativo, después los cargos de hoy y mañana, los presupuestos superados y las subidas de precio, con un enlace para abrir Kash. La sección SHALL cargarse sin retrasar el resto de la página. Sin conexión o sin avisos no SHALL mostrarse. Si Kash no responde, SHALL decirlo en una línea; si hay que reconectar, SHALL enlazar a Configuración. El riesgo no SHALL indicarse solo con el color.

#### Scenario: Cargo de mañana
- **WHEN** un usuario conectado abre «Hoy» y mañana se cobra el seguro
- **THEN** ve el cargo en «Dinero» con su importe y que es mañana

#### Scenario: Sin avisos
- **WHEN** Kash no tiene nada que avisar
- **THEN** «Hoy» no muestra la sección

#### Scenario: Kash lento
- **WHEN** Kash tarda en responder
- **THEN** las tareas, los eventos y los hábitos se ven y se usan sin esperar

#### Scenario: Con un ámbito elegido
- **WHEN** el usuario filtra «Hoy» por «Montrel»
- **THEN** la sección «Dinero» no aparece

### Requirement: Hora de los hábitos en «Hoy»
Cada hábito de la consulta «Hoy» SHALL incluir su hora y su duración si las tiene, y la sección «Hábitos» de la página SHALL mostrar esa hora. Los hábitos con hora SHALL seguir en esa sección, donde se marcan.

#### Scenario: Con hora
- **WHEN** «Gimnasio», a las 18:00, está programado hoy
- **THEN** la sección «Hábitos» lo muestra con su hora y permite marcarlo

#### Scenario: Sin hora
- **WHEN** «Leer» no tiene hora
- **THEN** aparece en la sección «Hábitos» y no en la línea de tiempo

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
