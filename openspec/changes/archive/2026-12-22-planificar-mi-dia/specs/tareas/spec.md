## ADDED Requirements

### Requirement: Una tarea puede tener una duración estimada
Una tarea SHALL poder tener una duración estimada opcional, de 15 minutos a 12 horas en múltiplos de 15 minutos. SHALL poder indicarse al crear la tarea, cambiarse y quitarse, y SHALL devolverse con la tarea en el detalle y en las listas. El sistema SHALL rechazar cualquier otro valor con un mensaje en español, sin guardar nada. Las tareas existentes SHALL quedar sin duración estimada.

#### Scenario: Duración guardada
- **WHEN** un usuario crea la tarea «Preparar la demo» con una duración estimada de 90 minutos
- **THEN** la tarea se guarda y se devuelve con esa duración

#### Scenario: Duración no válida
- **WHEN** un usuario indica una duración de 20 minutos o de 13 horas
- **THEN** el sistema la rechaza con un mensaje en español y no guarda nada

#### Scenario: Quitar la duración
- **WHEN** un usuario quita la duración estimada de una tarea
- **THEN** la tarea queda sin ella y el resto de sus campos no cambia

### Requirement: [FRONT] Elegir y ver la duración estimada
Los formularios de creación de tareas y el detalle de la tarea SHALL ofrecer un selector de duración estimada con «Sin estimar» por defecto. Las tareas con duración SHALL mostrarla en la lista y el tablero de su elemento y en «Hoy». Cambiar cualquier otro campo o el estado de una tarea desde la web SHALL conservar su duración.

#### Scenario: Crear con duración
- **WHEN** un usuario crea una tarea y elige «1 h 30 min»
- **THEN** la tarea aparece en la lista con esa duración

#### Scenario: Aplazar conserva la duración
- **WHEN** un usuario pulsa «Para mañana» en «Hoy» en una tarea de 45 minutos
- **THEN** la tarea pasa a mañana y conserva los 45 minutos

## MODIFIED Requirements

### Requirement: Completar una tarea que se repite crea la siguiente
Cuando una tarea que se repite pasa a «hecha», el sistema SHALL crear en la misma operación una tarea nueva en el mismo elemento con su título, descripción, prioridad, duración estimada y repetición, la checklist con los mismos textos en el mismo orden y sin marcar, estado «por hacer», y como fecha límite la primera fecha de la repetición posterior a la fecha límite de la completada que no sea anterior al día local del usuario. La tarea completada SHALL perder su repetición y quedar como historial. Volver a abrir la tarea completada no SHALL borrar la ocurrencia creada ni crear otra. Si el elemento está archivado, SHALL crearse igualmente en él.

#### Scenario: Siguiente semana
- **WHEN** un usuario completa el lunes 14 la tarea semanal de los lunes que vencía el 14
- **THEN** existe una tarea nueva igual, por hacer, que vence el lunes 21, y la del 14 queda hecha sin repetición

#### Scenario: Completada con retraso
- **WHEN** un usuario completa el 20 de diciembre una tarea diaria que vencía el 10
- **THEN** la siguiente ocurrencia vence el 20 de diciembre, no el 11

#### Scenario: Checklist sin marcar
- **WHEN** un usuario completa una tarea mensual con tres pasos marcados
- **THEN** la siguiente ocurrencia tiene los tres pasos con los mismos textos, sin marcar

#### Scenario: Reabrir no duplica
- **WHEN** un usuario completa una tarea diaria, la vuelve a poner «por hacer» y la completa otra vez
- **THEN** solo existe una ocurrencia siguiente

#### Scenario: Duración conservada
- **WHEN** un usuario completa una tarea semanal con una duración estimada de 45 minutos
- **THEN** la siguiente ocurrencia tiene también 45 minutos
