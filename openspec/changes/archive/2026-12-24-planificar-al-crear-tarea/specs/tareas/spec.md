## ADDED Requirements

### Requirement: [FRONT] Ofrecer planificar al crear
Los formularios de creación de tareas SHALL mostrar «Planificar al crear» cuando la tarea tiene fecha límite y duración estimada y el usuario tiene algún calendario activo. SHALL estar marcada al principio y recordarse en ese dispositivo. Con ella marcada, al crear la tarea SHALL abrirse el diálogo de reservar con el primer hueco libre, sin escribir nada en el calendario hasta que el usuario confirme. La prioridad no SHALL cambiar el hueco.

#### Scenario: Crear y planificar
- **WHEN** un usuario crea «Preparar la demo», de 90 minutos y para el jueves, con «Planificar al crear» marcada, y su primer hueco es mañana a las 10:00
- **THEN** la tarea queda creada, el diálogo propone mañana de 10:00 a 11:30 y al pulsar «Reservar» se crea el bloque

#### Scenario: Ahora no
- **WHEN** cierra ese diálogo con «Ahora no»
- **THEN** la tarea sigue creada con sus datos y sin tiempo reservado

#### Scenario: Faltan datos
- **WHEN** la tarea no tiene fecha límite o no tiene duración
- **THEN** la opción no aparece y la tarea se crea como siempre

#### Scenario: Sin calendario
- **WHEN** el usuario no tiene ningún calendario activo
- **THEN** la opción no aparece

#### Scenario: Desmarcada
- **WHEN** desmarca la opción, crea la tarea y otro día crea otra con fecha y duración
- **THEN** no se abre ningún diálogo y la opción sigue desmarcada

### Requirement: [FRONT] La tarea no depende de su planificación
Una tarea creada con «Planificar al crear» SHALL conservarse aunque la búsqueda de hueco o la reserva fallen, y reintentar la reserva no SHALL crear otra tarea ni otro bloque. Si la creación falla, no SHALL abrirse el diálogo de reservar.

#### Scenario: Falla la reserva
- **WHEN** la tarea se crea y el servidor del calendario no responde al reservar
- **THEN** la tarea existe, el diálogo sigue abierto con el error y permite reintentar

#### Scenario: Falla la creación
- **WHEN** la creación de la tarea falla
- **THEN** el formulario muestra el error con lo escrito y no se abre el diálogo
