## ADDED Requirements

### Requirement: [FRONT] La página abierta refleja la tarea creada
Tras crear una tarea con «Crear», o reservarle tiempo a continuación, la página abierta SHALL actualizarse si muestra esa tarea o ese tiempo, sin que el usuario la recargue.

#### Scenario: Tarea para hoy
- **WHEN** un usuario en «Hoy» crea desde «Crear» una tarea que vence hoy
- **THEN** la tarea aparece en «Hoy»

#### Scenario: Crear y planificar desde cualquier página
- **WHEN** un usuario en «Calendario» crea desde «Crear» una tarea con fecha límite y duración, y reserva el hueco propuesto
- **THEN** sigue en «Calendario» y ve el bloque a esa hora

## MODIFIED Requirements

### Requirement: [FRONT] Botón «Crear» en escritorio
En pantallas de 768px o más, el panel lateral SHALL ofrecer un botón «Crear», disponible desde cualquier sección, con las opciones «Nota» y «Tarea». «Nota» SHALL abrir el mismo formulario que el atajo «n». «Tarea» SHALL pedir el título y el elemento al que pertenece, permitir indicar fecha límite, prioridad y duración, y crearla sin abandonar la página actual. El botón y sus opciones SHALL poder usarse con teclado.

#### Scenario: Crear una nota
- **WHEN** un usuario pulsa «Crear» y elige «Nota» desde Calendario
- **THEN** se abre el formulario para crear una nota

#### Scenario: Crear una tarea
- **WHEN** un usuario en «Hábitos» pulsa «Crear», elige «Tarea», escribe «Pedir cita», elige el elemento «Casa» y confirma
- **THEN** la tarea queda creada en «Casa», ve una notificación de éxito y sigue en «Hábitos»

#### Scenario: Sin ámbitos
- **WHEN** un usuario que no tiene ningún ámbito elige «Tarea»
- **THEN** se le explica que necesita un ámbito y se le ofrece ir a crearlo

#### Scenario: Error al crear
- **WHEN** la creación de la tarea falla
- **THEN** el usuario ve el error y conserva lo que había escrito

#### Scenario: Crear una tarea con fecha y prioridad
- **WHEN** un usuario crea desde «Crear» una tarea para el viernes con prioridad alta
- **THEN** la tarea queda guardada con esa fecha y esa prioridad
