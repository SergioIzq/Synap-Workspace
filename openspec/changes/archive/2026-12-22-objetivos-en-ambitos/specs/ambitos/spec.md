## MODIFIED Requirements

### Requirement: Borrar un elemento vacío
El sistema SHALL permitir borrar un elemento solo cuando no tiene hijos, archivados o no, ni tareas, ni objetivos, conseguidos o no; en otro caso SHALL rechazarlo con un mensaje en español que sugiera archivarlo. Al borrar un elemento, las notas que colgaban de él SHALL conservarse sin elemento.

#### Scenario: Elemento con contenido
- **WHEN** un usuario intenta borrar un cliente que tiene proyectos
- **THEN** el sistema lo rechaza indicando que tiene contenido y que puede archivarse

#### Scenario: Elemento con objetivos
- **WHEN** un usuario intenta borrar un elemento sin hijos ni tareas que tiene un objetivo conseguido
- **THEN** el sistema lo rechaza indicando que tiene contenido y que puede archivarse

#### Scenario: Elemento vacío con notas
- **WHEN** un usuario borra un elemento sin hijos, tareas ni objetivos del que cuelga una nota
- **THEN** el elemento desaparece y la nota sigue existiendo sin elemento

### Requirement: [FRONT] Página de elemento
La web SHALL ofrecer una página por elemento con su ruta de ancestros navegable, su nombre, tipo, color e icono; sus hijos no archivados, en su orden manual, como tarjetas que pueden reordenarse arrastrándolas, con nombre, tipo, pendientes y una barra de progreso de tareas hechas sobre totales; sus objetivos (spec `objetivos`), entre los hijos y las tareas; sus tareas (spec `tareas`); y las notas que cuelgan directamente de él, que abren la nota al pulsarlas. Desde la página SHALL poderse editar, mover, archivar o borrar el elemento, y crear un hijo, un objetivo, una tarea o una nota ya asignada a él. En pantallas de 768px o más, la página SHALL mostrarse en la zona de detalle de la sección «Ámbitos», junto al árbol.

#### Scenario: Página de un cliente
- **WHEN** un usuario abre el cliente «ACME», que tiene los proyectos «Web» y «App»
- **THEN** ve la ruta «Montrel › ACME», dos tarjetas con el progreso de cada proyecto, los objetivos de «ACME», las tareas de «ACME» y sus notas

#### Scenario: Nota creada desde un elemento
- **WHEN** un usuario crea una nota desde la página de «Web»
- **THEN** la nota queda asignada a «Web» y aparece en su página

#### Scenario: Elemento inexistente
- **WHEN** un usuario abre la dirección de un elemento que no existe o es de otro usuario
- **THEN** la web muestra que no se encontró, con una forma de volver a los ámbitos
