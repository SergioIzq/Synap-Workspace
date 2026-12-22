# plantillas-tareas Specification

## Purpose

Permite al usuario guardar un conjunto de tareas con sus pasos y sus plazos relativos, y crearlas de una vez en un elemento a partir de una fecha, para no volver a escribir los trabajos que se repiten.

## Requirements

### Requirement: Plantilla de tareas
El sistema SHALL permitir al usuario crear, consultar, editar y borrar plantillas de tareas. Una plantilla SHALL tener un nombre no vacío de 100 caracteres como máximo y una lista ordenada de entre 1 y 50 tareas. Cada tarea de la plantilla SHALL tener un título, una descripción opcional, una prioridad que por defecto es «media» y una checklist opcional, con los mismos límites que una tarea (spec `tareas`), y un plazo opcional: un número entero de días, entre 365 antes y 365 después de la fecha con la que se use la plantilla, donde 0 es ese mismo día. Un usuario SHALL poder tener como máximo 50 plantillas, y dos plantillas SHALL poder llamarse igual. Editar una plantilla SHALL sustituir su nombre y su lista completa. El sistema SHALL rechazar lo que incumpla estas reglas con un mensaje en español que, si el problema está en una tarea, indique cuál, sin guardar nada.

#### Scenario: Plantilla creada
- **WHEN** un usuario crea la plantilla «Viaje» con las tareas «Reservar hotel», 30 días antes y con dos pasos, y «Deshacer la maleta», 1 día después
- **THEN** la plantilla queda guardada con las dos tareas en ese orden, con sus pasos y sus plazos

#### Scenario: Valores por defecto
- **WHEN** un usuario añade a una plantilla una tarea indicando solo el título
- **THEN** la tarea queda con prioridad media, sin plazo, sin descripción y sin checklist

#### Scenario: Plantilla sin tareas
- **WHEN** un usuario guarda una plantilla sin ninguna tarea
- **THEN** el sistema la rechaza con un mensaje en español y no guarda nada

#### Scenario: Una tarea no válida
- **WHEN** un usuario guarda una plantilla cuya tercera tarea tiene el título vacío
- **THEN** el sistema la rechaza indicando que el problema está en la tarea 3 y la plantilla no cambia

#### Scenario: Plazo fuera de límites
- **WHEN** un usuario guarda una tarea con un plazo de 366 días después
- **THEN** el sistema la rechaza con un mensaje en español

#### Scenario: Límite de plantillas
- **WHEN** un usuario con 50 plantillas crea otra
- **THEN** el sistema la rechaza con un mensaje en español

### Requirement: Crear tareas desde una plantilla
El sistema SHALL permitir crear en un elemento del usuario todas las tareas de una de sus plantillas, a partir de una fecha obligatoria que elige el usuario y que puede ser pasada, presente o futura. Cada tarea creada SHALL quedar «por hacer», con el título, la descripción, la prioridad y los pasos sin marcar de la plantilla. Su fecha límite SHALL ser la fecha elegida más o menos los días de su plazo; una tarea sin plazo SHALL crearse sin fecha límite. SHALL crearse todas las tareas o ninguna. Un elemento archivado o con un ancestro archivado SHALL rechazarse. Usar la misma plantilla otra vez SHALL crear tareas nuevas.

Las tareas creadas SHALL ser independientes de la plantilla: editarla o borrarla SHALL NOT cambiarlas, ni cambiar las tareas SHALL modificar la plantilla.

#### Scenario: Fechas calculadas
- **WHEN** un usuario usa «Viaje» en «Lisboa» con fecha 10 de marzo de 2027, y la plantilla tiene «Hacer la maleta» 1 día antes, «Volar» el mismo día y «Comprar guía» sin plazo
- **THEN** se crean en «Lisboa» tres tareas por hacer que vencen el 9 de marzo, el 10 de marzo y sin fecha límite

#### Scenario: Checklist sin marcar
- **WHEN** un usuario usa una plantilla con una tarea de tres pasos
- **THEN** la tarea creada tiene esos tres pasos en el mismo orden y sin marcar

#### Scenario: Plazo ya pasado
- **WHEN** un usuario usa con fecha de mañana una plantilla con una tarea 30 días antes
- **THEN** la tarea se crea con esa fecha límite pasada

#### Scenario: Elemento archivado
- **WHEN** un usuario usa una plantilla en un elemento archivado
- **THEN** el sistema lo rechaza con un mensaje en español y no crea ninguna tarea

#### Scenario: Plantilla editada después
- **WHEN** un usuario crea tareas desde «Viaje» y después borra la plantilla
- **THEN** las tareas creadas no cambian

### Requirement: Las plantillas nunca cruzan usuarios
Una plantilla SHALL ser leída, usada, cambiada o borrada solo por el usuario que la posee. Un identificador de plantilla o de elemento de otro usuario SHALL tratarse como si no existiera. Borrar un usuario SHALL borrar sus plantillas.

#### Scenario: Plantilla ajena
- **WHEN** un usuario intenta leer, usar, cambiar o borrar una plantilla de otro usuario
- **THEN** el sistema responde como si no existiera y no crea ni cambia nada

#### Scenario: Elemento ajeno
- **WHEN** un usuario usa una plantilla propia en un elemento de otro usuario
- **THEN** el sistema responde que el elemento no existe y no crea ninguna tarea

### Requirement: [FRONT] Página «Plantillas»
La web SHALL ofrecer una página «Plantillas», accesible desde la sección «Ámbitos», con las plantillas del usuario ordenadas por nombre y el número de tareas de cada una. Desde ella SHALL poderse crear, editar, duplicar y borrar una plantilla; borrar SHALL pedir confirmación, y duplicar SHALL abrir una plantilla nueva sin guardar con el mismo contenido. Sin plantillas, la página SHALL explicar para qué sirven y ofrecer crear la primera.

El editor SHALL permitir añadir, quitar y reordenar tareas, también con el teclado, e indicar en cada una su título, descripción, prioridad, pasos y plazo. El plazo SHALL elegirse en palabras: «Sin fecha», «El mismo día», o un número de días «antes» o «después». Si guardar falla, SHALL conservarse todo lo escrito y mostrarse el error. Con cambios sin guardar, cerrar el editor SHALL pedir confirmación.

#### Scenario: Crear una plantilla
- **WHEN** un usuario crea «Asignatura nueva» con dos tareas y guarda
- **THEN** aparece en la lista con «2 tareas»

#### Scenario: Reordenar con el teclado
- **WHEN** un usuario lleva el foco al botón de subir de la segunda tarea y pulsa Enter
- **THEN** la tarea pasa a ser la primera

#### Scenario: Duplicar
- **WHEN** un usuario duplica «Viaje»
- **THEN** se abre el editor con «Viaje (copia)» y las mismas tareas, y no se guarda nada hasta que pulsa guardar

#### Scenario: Fallo al guardar
- **WHEN** falla el guardado de una plantilla
- **THEN** el editor muestra el error y conserva todo lo escrito

#### Scenario: Cerrar con cambios
- **WHEN** un usuario cierra el editor con cambios sin guardar
- **THEN** la web le pide confirmación antes de descartarlos

### Requirement: [FRONT] Usar una plantilla desde un elemento
La sección de tareas de un elemento no archivado SHALL ofrecer «Desde plantilla», que abre un diálogo para elegir una plantilla y una fecha, que por defecto es hoy. El diálogo SHALL mostrar antes de crear cada tarea con la fecha límite que tendrá, y actualizarla al cambiar la fecha; las fechas ya pasadas SHALL distinguirse. Al crear, las tareas SHALL aparecer en la página sin recargar, los contadores del elemento SHALL actualizarse y la web SHALL avisar de cuántas se crearon. Si falla, el diálogo SHALL seguir abierto con el error y lo elegido. Sin plantillas, el diálogo SHALL ofrecer ir a la página «Plantillas».

#### Scenario: Vista previa
- **WHEN** un usuario elige «Viaje» y cambia la fecha del 10 al 12 de marzo
- **THEN** «Hacer la maleta», 1 día antes, pasa de mostrar el 9 de marzo a mostrar el 11

#### Scenario: Tareas creadas
- **WHEN** un usuario crea en «Lisboa» las tres tareas de «Viaje»
- **THEN** aparecen en la página de «Lisboa», sus pendientes suben en 3 y la web avisa de que se han creado 3 tareas

#### Scenario: Sin plantillas
- **WHEN** un usuario sin plantillas pulsa «Desde plantilla»
- **THEN** el diálogo explica que no hay ninguna y enlaza con la página «Plantillas»
