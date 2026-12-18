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
La consulta «Hoy» SHALL aceptar un ámbito opcional. Con un ámbito, SHALL devolver solo las tareas de elementos de ese ámbito y los eventos de calendarios ligados a ese ámbito; los recordatorios, los hábitos y la nota rescatada SHALL omitirse. Un ámbito que no existe, que es de otro usuario o que está archivado SHALL rechazarse como inexistente.

#### Scenario: Solo Montrel
- **WHEN** un usuario filtra «Hoy» por el ámbito «Montrel»
- **THEN** ve solo las tareas de elementos de «Montrel» y los eventos de calendarios ligados a «Montrel»

#### Scenario: Ámbito ajeno
- **WHEN** un usuario filtra «Hoy» por un ámbito de otro usuario
- **THEN** el sistema responde como si el ámbito no existiera

#### Scenario: Hábitos con filtro
- **WHEN** un usuario con hábitos programados hoy filtra «Hoy» por un ámbito
- **THEN** la sección de hábitos no aparece


### Requirement: Acciones rápidas sobre las tareas de «Hoy»
Desde «Hoy», el usuario SHALL poder completar una tarea y pasar su fecha límite al día siguiente de su día local («Para mañana»). Ambas acciones SHALL tener el mismo efecto que hacerlas desde el detalle de la tarea, incluida la cancelación de recordatorios al completar.

#### Scenario: Para mañana
- **WHEN** un usuario pulsa «Para mañana» en una tarea vencida
- **THEN** su fecha límite pasa a ser mañana y deja de aparecer en vencidas

#### Scenario: Completar desde Hoy
- **WHEN** un usuario completa desde «Hoy» una tarea con un recordatorio pendiente
- **THEN** la tarea queda hecha y su recordatorio pendiente se cancela

### Requirement: [FRONT] Página «Hoy» como inicio
La web SHALL ofrecer una página «Hoy» en `/app/hoy`, que SHALL ser el destino de `/app` y de `/` con sesión iniciada, y la primera entrada de la navegación lateral y de la barra inferior en móvil. SHALL mostrar la fecha local y las secciones de la consulta en este orden: vencidas, eventos, vencen hoy, hábitos, en curso, recordatorios y nota rescatada, omitiendo las vacías. Cuando todas están vacías, SHALL mostrar un estado vacío que lo diga. Cada tarea SHALL mostrar su título, su elemento con su color, su prioridad y su progreso de checklist, y abrir su detalle al pulsarla; cada evento, su hora o «todo el día» y su calendario; cada hábito, su icono, su nombre, su racha y un control para marcarlo o desmarcarlo como cumplido hoy. SHALL ofrecer un selector de ámbito («Todos» y cada ámbito no archivado) que la web recuerda en ese dispositivo. Tras una acción rápida o al marcar un hábito, SHALL actualizar la página sin recargarla.

#### Scenario: Abrir la web
- **WHEN** un usuario con sesión iniciada abre `/`
- **THEN** llega a la página «Hoy»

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
