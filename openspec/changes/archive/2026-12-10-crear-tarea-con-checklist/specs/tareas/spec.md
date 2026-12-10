## MODIFIED Requirements

### Requirement: Una tarea pertenece a un elemento
El sistema SHALL permitir crear una tarea en cualquier elemento no archivado del usuario. Una tarea SHALL tener un título no vacío de 200 caracteres como máximo; una descripción opcional de 10.000 caracteres como máximo; un estado entre «por hacer», «en curso» y «hecha», que por defecto es «por hacer»; una fecha límite opcional, que es un día del calendario sin hora; y una prioridad entre «baja», «media» y «alta», que por defecto es «media». Al crearla, el usuario SHALL poder indicar además, de forma opcional, los textos de su checklist inicial: cada texto se guarda como un ítem sin marcar y en el orden indicado, con las mismas reglas que la «Checklist de una tarea» (como máximo 100 ítems, cada uno con un texto no vacío de 200 caracteres como máximo). El sistema SHALL rechazar una tarea con título vacío o demasiado largo, descripción demasiado larga, estado o prioridad fuera de esos valores, o con una checklist inicial que incumpla esas reglas, con un mensaje en español, sin guardar nada: ni la tarea ni ninguno de sus ítems. Una fecha límite pasada SHALL aceptarse.

#### Scenario: Tarea creada
- **WHEN** un usuario crea en «Cálculo» la tarea «Entregar práctica 2» con fecha límite el 15 de diciembre y prioridad alta
- **THEN** queda guardada en «Cálculo» como «por hacer» con esa fecha y esa prioridad

#### Scenario: Valores por defecto
- **WHEN** un usuario crea una tarea indicando solo el título
- **THEN** queda como «por hacer», con prioridad media, sin fecha límite y sin checklist

#### Scenario: Título vacío
- **WHEN** un usuario crea una tarea con un título vacío o solo con espacios
- **THEN** el sistema la rechaza con un mensaje en español y no guarda nada

#### Scenario: Tarea creada con su checklist
- **WHEN** un usuario crea la tarea «Preparar viaje» con la checklist «reservar hotel», «sacar billetes» y «hacer maleta»
- **THEN** la tarea queda guardada con esos tres ítems sin marcar, en ese orden, y el progreso de su checklist es 0/3

#### Scenario: Checklist inicial demasiado larga
- **WHEN** un usuario crea una tarea con 101 ítems en su checklist inicial
- **THEN** el sistema la rechaza con un mensaje en español y no guarda ni la tarea ni ningún ítem

#### Scenario: Ítem inicial no válido
- **WHEN** un usuario crea una tarea cuya checklist inicial incluye un ítem vacío o de más de 200 caracteres
- **THEN** el sistema la rechaza con un mensaje en español y no guarda ni la tarea ni ningún ítem

## ADDED Requirements

### Requirement: [FRONT] Crear una tarea completa desde la página de elemento
La página de un elemento SHALL ofrecer un formulario de creación de tareas que, con solo el título, crea la tarea con los valores por defecto. Al escribir un título, el formulario SHALL ampliarse para indicar también los pasos de la checklist, la prioridad y la fecha límite, y crear la tarea con todo ello de una vez. Ese formulario SHALL ofrecerse tanto en la vista lista como en la vista tablero, y en escritorio y en móvil.

En los pasos:
- Pulsar Enter en un paso SHALL añadir un paso nuevo justo debajo y llevar el foco a él.
- Pegar un texto de varias líneas en un paso SHALL crear un paso por cada línea no vacía.
- Los pasos vacíos o con solo espacios SHALL ignorarse al crear la tarea.
- El formulario SHALL impedir escribir más de 100 pasos o un paso de más de 200 caracteres.

Pulsar Enter en el título SHALL crear la tarea. Al crearla, el formulario SHALL vaciarse y plegarse, y la tarea SHALL aparecer en la vista con el progreso de su checklist. Si la creación falla, SHALL conservarse todo lo escrito.

#### Scenario: Crear con pasos
- **WHEN** un usuario escribe en «Web» el título «Publicar versión», añade los pasos «subir tag» y «avisar al equipo», elige prioridad alta y pulsa crear
- **THEN** la tarea aparece en «Web» con prioridad alta y progreso 0/2, y el formulario queda vacío y plegado

#### Scenario: Solo el título
- **WHEN** un usuario escribe un título y pulsa Enter sin tocar el resto
- **THEN** la tarea se crea como «por hacer», con prioridad media, sin fecha y sin checklist

#### Scenario: Enter añade un paso
- **WHEN** un usuario escribe «reservar hotel» en un paso y pulsa Enter
- **THEN** aparece un paso vacío debajo con el foco y la tarea todavía no se crea

#### Scenario: Pegar varias líneas
- **WHEN** un usuario pega en un paso un texto con tres líneas no vacías y una en blanco
- **THEN** el formulario muestra tres pasos, uno por línea

#### Scenario: Pasos vacíos ignorados
- **WHEN** un usuario crea una tarea con los pasos «comprar», uno vacío y «montar»
- **THEN** la tarea se crea con dos ítems, «comprar» y «montar»

#### Scenario: Fallo al crear
- **WHEN** la creación de la tarea falla
- **THEN** el formulario muestra el error y conserva el título, los pasos, la prioridad y la fecha escritos
