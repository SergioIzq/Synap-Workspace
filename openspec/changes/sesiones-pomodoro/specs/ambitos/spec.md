## MODIFIED Requirements

### Requirement: Borrar un elemento vacío
El sistema SHALL permitir borrar un elemento solo cuando no tiene hijos, archivados o no, ni tareas, ni objetivos, conseguidos o no, ni sesiones de pomodoro; en otro caso SHALL rechazarlo con un mensaje en español que sugiera archivarlo. Al borrar un elemento, las notas que colgaban de él SHALL conservarse sin elemento.

#### Scenario: Elemento con contenido
- **WHEN** un usuario intenta borrar un cliente que tiene proyectos
- **THEN** el sistema lo rechaza indicando que tiene contenido y que puede archivarse

#### Scenario: Elemento con objetivos
- **WHEN** un usuario intenta borrar un elemento sin hijos ni tareas que tiene un objetivo conseguido
- **THEN** el sistema lo rechaza indicando que tiene contenido y que puede archivarse

#### Scenario: Elemento vacío con notas
- **WHEN** un usuario borra un elemento sin hijos, tareas ni objetivos del que cuelga una nota
- **THEN** el elemento desaparece y la nota sigue existiendo sin elemento

#### Scenario: Elemento con tiempo dedicado
- **WHEN** un usuario intenta borrar un elemento sin hijos, tareas ni objetivos en el que hizo un pomodoro
- **THEN** el sistema lo rechaza indicando que tiene contenido y que puede archivarse

## ADDED Requirements

### Requirement: [FRONT] Tiempo dedicado en la página de elemento
La página de un elemento SHALL mostrar el tiempo dedicado esta semana y en total, con el de sus descendientes, y permitir empezar un pomodoro en él si no está archivado. Sin tiempo dedicado, SHALL ofrecer solo empezar. Si el tiempo no puede leerse, el resto de la página SHALL verse igualmente.

#### Scenario: Ámbito con asignaturas
- **WHEN** esta semana un usuario dedicó 2 horas a «Cálculo» y 1 a «Física», y abre «Universidad»
- **THEN** ve 3 horas esta semana

#### Scenario: Mover un elemento
- **WHEN** mueve «Cálculo» a otro ámbito
- **THEN** su tiempo dedicado cuenta en el ámbito nuevo y deja de contar en «Universidad»
