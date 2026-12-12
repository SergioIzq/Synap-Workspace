## MODIFIED Requirements

### Requirement: Tareas con fecha límite en la vista Calendario
El sistema SHALL ofrecer las tareas del usuario con fecha límite dentro de un intervalo de como mucho 62 días, en cualquier estado, excluyendo las de elementos archivados o con un ancestro archivado. La vista «Calendario» de la web SHALL mostrarlas junto a los eventos, cada una como un elemento de día completo en su fecha límite, con el color de su elemento y un estilo que la distinga de un evento; las hechas SHALL mostrarse tachadas y las vencidas no hechas, resaltadas. En la vista las tareas SHALL ser de solo lectura: no se arrastran ni se editan, y pulsar una SHALL abrir su detalle. Con un ámbito elegido en el selector de la vista, SHALL mostrar solo las tareas de elementos de ese ámbito; con «Todos», todas. La vista SHALL ofrecer un interruptor «Mostrar tareas», activo por defecto, que la web recuerda en ese dispositivo.

#### Scenario: Tarea en su día
- **WHEN** un usuario tiene la tarea «Entregar práctica 2» con fecha límite el 15 de diciembre y abre en la vista Calendario la semana que lo incluye
- **THEN** la ve como elemento de día completo el 15 de diciembre, con el color de su elemento

#### Scenario: Selector de ámbito
- **WHEN** un usuario elige el ámbito «Universidad» en la vista Calendario
- **THEN** ve solo las tareas de elementos de «Universidad»

#### Scenario: Abrir la tarea
- **WHEN** un usuario pulsa una tarea en la vista Calendario
- **THEN** se abre su detalle

#### Scenario: Elemento archivado
- **WHEN** una tarea con fecha límite pertenece a un elemento archivado o con un ancestro archivado
- **THEN** no aparece en la vista Calendario

#### Scenario: Interruptor recordado
- **WHEN** un usuario desactiva «Mostrar tareas» y recarga la página
- **THEN** la vista Calendario sigue mostrando solo eventos

#### Scenario: Intervalo demasiado largo
- **WHEN** se piden las tareas con fecha límite en un intervalo de más de 62 días
- **THEN** el sistema lo rechaza con un mensaje en español
