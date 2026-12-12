## ADDED Requirements

### Requirement: Una tarea puede repetirse
Una tarea SHALL poder tener una repetición: diaria, semanal en un día de la semana, o mensual en un día del mes del 1 al 28. Una tarea solo SHALL poder repetirse si tiene fecha límite. Crear o editar una tarea con repetición y sin fecha límite SHALL rechazarse con un mensaje en español, igual que una repetición con otro formato. Quitar la fecha límite de una tarea que se repite SHALL quitarle también la repetición. La repetición SHALL devolverse con la tarea, en el detalle y en las listas.

#### Scenario: Tarea semanal
- **WHEN** un usuario crea la tarea «Sacar la basura» con fecha límite el lunes 14 de diciembre y repetición semanal los lunes
- **THEN** la tarea se guarda con esa repetición y la devuelve en su detalle

#### Scenario: Repetición sin fecha
- **WHEN** un usuario crea una tarea con repetición diaria y sin fecha límite
- **THEN** el sistema lo rechaza con un mensaje en español y no crea la tarea

#### Scenario: Día del mes no válido
- **WHEN** un usuario elige una repetición mensual el día 31
- **THEN** el sistema lo rechaza con un mensaje en español

#### Scenario: Quitar la fecha
- **WHEN** un usuario quita la fecha límite de una tarea que se repite
- **THEN** la tarea queda sin fecha y sin repetición

### Requirement: Completar una tarea que se repite crea la siguiente
Cuando una tarea que se repite pasa a «hecha», el sistema SHALL crear en la misma operación una tarea nueva en el mismo elemento con su título, descripción, prioridad y repetición, la checklist con los mismos textos en el mismo orden y sin marcar, estado «por hacer», y como fecha límite la primera fecha de la repetición posterior a la fecha límite de la completada que no sea anterior al día local del usuario. La tarea completada SHALL perder su repetición y quedar como historial. Volver a abrir la tarea completada no SHALL borrar la ocurrencia creada ni crear otra. Si el elemento está archivado, SHALL crearse igualmente en él.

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

### Requirement: [FRONT] Elegir y ver la repetición de una tarea
El formulario de creación de tareas de la página de elemento y el detalle de la tarea SHALL ofrecer un selector «No se repite · Cada día · Cada semana · Cada mes», con el día de la semana o del mes. Por defecto SHALL proponer el día que corresponde a la fecha límite. El selector SHALL estar desactivado mientras no haya fecha límite. Las tareas que se repiten SHALL mostrar un icono de repetición en las listas, el tablero, «Hoy» y la vista Calendario, y su regla en palabras en el detalle («Cada lunes»). Al completar una tarea que se repite, la web SHALL avisar de la fecha de la siguiente ocurrencia y mostrarla sin recargar.

#### Scenario: Selector desactivado sin fecha
- **WHEN** un usuario abre el selector de repetición de una tarea sin fecha límite
- **THEN** el selector está desactivado e indica que primero hay que poner una fecha

#### Scenario: Aviso al completar
- **WHEN** un usuario completa en la lista una tarea que se repite cada mes
- **THEN** la web muestra un aviso con la fecha de la siguiente ocurrencia y la nueva tarea aparece en la lista
