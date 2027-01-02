# objetivos Specification

## Purpose

Permite al usuario fijar metas dentro de los elementos de sus ámbitos, con una fecha objetivo y un progreso medido por tareas vinculadas o por un valor numérico, para saber cuánto falta para cada una.

## Requirements

### Requirement: Un objetivo pertenece a un elemento
El sistema SHALL permitir crear un objetivo en cualquier elemento no archivado del usuario que no tenga un ancestro archivado. Un objetivo SHALL tener un título no vacío de 200 caracteres como máximo; una descripción opcional de 2.000 caracteres como máximo; una fecha objetivo opcional, que es un día del calendario sin hora y puede ser pasada; y una forma de medir, «por tareas» o «por valor», que se elige al crearlo y no SHALL poder cambiarse después. Un elemento SHALL poder tener como máximo 50 objetivos. El sistema SHALL rechazar lo que incumpla estas reglas con un mensaje en español, sin guardar nada. Mover un elemento SHALL llevar consigo sus objetivos.

#### Scenario: Objetivo creado
- **WHEN** un usuario crea en «Cálculo» el objetivo «Aprobar el parcial», por tareas y con fecha objetivo el 20 de enero
- **THEN** queda guardado en «Cálculo», sin conseguir, con esa fecha y sin tareas vinculadas

#### Scenario: Título vacío
- **WHEN** un usuario crea un objetivo con un título vacío o solo con espacios
- **THEN** el sistema lo rechaza con un mensaje en español y no guarda nada

#### Scenario: Elemento archivado
- **WHEN** un usuario crea un objetivo en un elemento archivado o con un ancestro archivado
- **THEN** el sistema lo rechaza con un mensaje en español

#### Scenario: Límite por elemento
- **WHEN** un usuario crea un objetivo en un elemento que ya tiene 50
- **THEN** el sistema lo rechaza con un mensaje en español que indica el máximo

#### Scenario: Elemento movido
- **WHEN** un usuario mueve «Cálculo» a otro cuatrimestre
- **THEN** sus objetivos siguen en «Cálculo» con el mismo progreso

### Requirement: Progreso por tareas vinculadas
Un objetivo por tareas SHALL tener un conjunto de como máximo 200 tareas vinculadas, que el usuario sustituye entero. Solo SHALL poder añadirse una tarea que pertenezca al elemento del objetivo o a uno de sus descendientes; si alguna no lo cumple, el sistema SHALL rechazar el cambio completo. Una tarea SHALL poder estar vinculada a varios objetivos. El progreso SHALL ser el porcentaje entero, redondeado hacia abajo, de tareas vinculadas hechas sobre vinculadas, y 0 sin ninguna, y SHALL reflejar el estado actual de las tareas. Una tarea ya vinculada que se mueve a otro elemento SHALL seguir vinculada, y una tarea borrada SHALL dejar de contar. La siguiente ocurrencia de una tarea que se repite no SHALL quedar vinculada.

#### Scenario: Progreso
- **WHEN** un objetivo tiene 3 tareas vinculadas y 1 está hecha
- **THEN** su progreso es 33 % y muestra 1 de 3

#### Scenario: Tarea completada
- **WHEN** el usuario completa otra de esas tareas
- **THEN** al volver a consultar el objetivo su progreso es 66 %

#### Scenario: Tarea de un descendiente
- **WHEN** un usuario vincula a un objetivo de «ACME» una tarea de «Web», proyecto de «ACME»
- **THEN** la tarea queda vinculada

#### Scenario: Tarea de otro elemento
- **WHEN** un usuario vincula a un objetivo de «ACME» una tarea válida y otra que no es de «ACME» ni de sus descendientes
- **THEN** el sistema lo rechaza con un mensaje en español y las tareas vinculadas no cambian

#### Scenario: Tarea movida fuera
- **WHEN** una tarea vinculada se mueve a un elemento de otro ámbito y después el usuario vincula otra tarea más
- **THEN** la tarea movida sigue vinculada y contando

#### Scenario: Tarea borrada
- **WHEN** el usuario borra una tarea vinculada sin hacer de un objetivo con 1 de 2 hechas
- **THEN** el objetivo muestra 1 de 1

#### Scenario: Tarea que se repite
- **WHEN** el usuario completa una tarea vinculada que se repite
- **THEN** la completada sigue vinculada y cuenta como hecha, y la ocurrencia nueva no se vincula

### Requirement: Progreso por valor
Un objetivo por valor SHALL tener un valor inicial, que por defecto es 0; un valor actual, que al crearlo es el inicial; un valor meta distinto del inicial; y una unidad opcional de 20 caracteres como máximo. Los valores SHALL admitir negativos y hasta 2 decimales, con un valor absoluto inferior a 1.000.000.000. El usuario SHALL poder cambiar solo el valor actual sin enviar el resto, salvo que el objetivo esté vinculado a un ahorro de Kash. El progreso SHALL ser el porcentaje entero, redondeado hacia abajo, del camino recorrido del inicial a la meta, limitado entre 0 y 100, tanto si la meta es mayor como menor que el inicial.

#### Scenario: Meta creciente
- **WHEN** un objetivo de ahorro va de 0 a 3000 € y el usuario pone el valor actual en 750
- **THEN** su progreso es 25 %

#### Scenario: Meta decreciente
- **WHEN** un objetivo de peso va de 80 a 75 kg y el valor actual es 78
- **THEN** su progreso es 40 %

#### Scenario: Fuera del recorrido
- **WHEN** el valor actual supera la meta o retrocede por detrás del inicial
- **THEN** el valor se guarda y el progreso es 100 % o 0 %, respectivamente

#### Scenario: Meta igual al inicial
- **WHEN** un usuario crea un objetivo por valor cuya meta es igual al valor inicial
- **THEN** el sistema lo rechaza con un mensaje en español

#### Scenario: Operación de la otra forma de medir
- **WHEN** se intenta cambiar el valor de un objetivo por tareas o vincular tareas a uno por valor
- **THEN** el sistema lo rechaza con un mensaje en español y el objetivo no cambia

### Requirement: Conseguir, editar y borrar un objetivo
El usuario SHALL poder marcar un objetivo como conseguido con cualquier progreso, y reabrirlo; el sistema SHALL guardar cuándo se consiguió. Llegar al 100 % no SHALL marcarlo como conseguido, ni bajar del 100 % SHALL reabrirlo. El usuario SHALL poder editar el título, la descripción, la fecha objetivo y, en un objetivo por valor, el inicial, la meta y la unidad, con las mismas validaciones que al crearlo. Mientras esté vinculado a un ahorro de Kash, el inicial, el actual, la meta y la unidad no SHALL poder editarse. Borrar un objetivo SHALL conservar sus tareas.

#### Scenario: Conseguido
- **WHEN** un usuario marca como conseguido un objetivo al 80 %
- **THEN** queda conseguido con la fecha de ese momento y su progreso sigue siendo 80 %

#### Scenario: Llegar al 100 %
- **WHEN** se completa la última tarea vinculada de un objetivo
- **THEN** su progreso es 100 % y sigue sin conseguir hasta que el usuario lo marque

#### Scenario: Reabrir
- **WHEN** un usuario reabre un objetivo conseguido
- **THEN** vuelve a estar sin conseguir y conserva su progreso

#### Scenario: Borrar
- **WHEN** un usuario borra un objetivo con tareas vinculadas
- **THEN** el objetivo deja de existir y las tareas no cambian

#### Scenario: Editar un objetivo vinculado
- **WHEN** un usuario intenta cambiar la meta de un objetivo vinculado a Kash
- **THEN** el sistema lo rechaza con un mensaje en español que indica que se cambia en Kash o desvinculándolo, y sí permite cambiar su título

### Requirement: Consultar los objetivos de un elemento
El sistema SHALL devolver los objetivos de un elemento del usuario, también si está archivado, sin los de sus descendientes. Los no conseguidos SHALL ir primero, por fecha objetivo y los que no tienen fecha al final; después los conseguidos, del más reciente al más antiguo. Cada uno SHALL incluir su progreso y, si es por tareas, sus tareas vinculadas con su título, estado y elemento.

#### Scenario: Orden
- **WHEN** un elemento tiene un objetivo sin fecha, uno para enero, uno para marzo y uno conseguido
- **THEN** se devuelven en el orden enero, marzo, sin fecha y conseguido

#### Scenario: Objetivos de un hijo
- **WHEN** un usuario consulta los objetivos de «ACME» y solo su proyecto «Web» tiene
- **THEN** la lista está vacía

### Requirement: Los objetivos nunca cruzan usuarios
Todo objetivo SHALL ser leído, cambiado o borrado solo por el usuario dueño de su elemento. Un identificador de objetivo, elemento o tarea de otro usuario SHALL tratarse como si no existiera. Borrar un usuario SHALL borrar todos sus objetivos.

#### Scenario: Objetivo ajeno
- **WHEN** un usuario intenta cambiar o borrar un objetivo de otro usuario
- **THEN** el sistema responde como si no existiera y el objetivo no cambia

#### Scenario: Tarea ajena
- **WHEN** un usuario intenta vincular a su objetivo una tarea de otro usuario
- **THEN** el sistema lo rechaza igual que con una tarea inexistente y no vincula nada

### Requirement: [FRONT] Sección «Objetivos» en la página de elemento
La página de elemento SHALL mostrar una sección «Objetivos» con cada objetivo sin conseguir: título, descripción, barra y porcentaje de progreso, detalle de la medida (tareas hechas de vinculadas, o valor actual, meta y unidad) y fecha objetivo, resaltada si ya pasó. Los conseguidos SHALL ir al final, plegados. Desde la sección SHALL poderse crear, editar, conseguir, reabrir y borrar objetivos, este último con confirmación; actualizar el valor actual sin abrir el formulario; y elegir las tareas vinculadas entre las del elemento y sus descendientes, conservando las ya vinculadas que estén fuera. Con progreso del 100 % sin conseguir, SHALL invitar a marcarlo como conseguido. Cambiar el estado de una tarea en la misma página SHALL actualizar el progreso sin recargar. En un elemento archivado no SHALL ofrecerse crear objetivos. La sección SHALL poder usarse con teclado y a 375px de ancho sin desplazamiento horizontal.

#### Scenario: Actualizar el valor
- **WHEN** un usuario cambia en la tarjeta el valor actual de 750 a 1500 en un objetivo de 0 a 3000 €
- **THEN** la barra pasa al 50 % sin recargar la página

#### Scenario: Completar una tarea vinculada
- **WHEN** un usuario marca como hecha, en la lista de la página, una tarea vinculada a un objetivo con 1 de 2 hechas
- **THEN** el objetivo pasa a 2 de 2 sin recargar y la web invita a marcarlo como conseguido

#### Scenario: Fecha pasada
- **WHEN** un objetivo sin conseguir tiene una fecha objetivo anterior a hoy
- **THEN** su fecha se muestra resaltada como vencida

#### Scenario: Sin objetivos
- **WHEN** un usuario abre un elemento no archivado sin objetivos
- **THEN** la sección lo indica en una línea y ofrece crear uno

#### Scenario: Fallo al guardar
- **WHEN** falla el guardado de un objetivo nuevo
- **THEN** la web muestra el error y conserva lo escrito en el formulario

### Requirement: Vincular un objetivo a un ahorro de Kash
Un usuario con Kash conectado SHALL poder crear un objetivo por valor a partir de uno de sus objetivos de ahorro de Kash, o vincular uno por valor sin conseguir que ya tenga. Al vincular, el valor inicial SHALL ser 0, el actual lo ahorrado, la meta el importe objetivo y la unidad «€». Al crearlo desde Kash, el título y la fecha SHALL proponerse con los de Kash y poder cambiarse. Un objetivo por tareas no SHALL poder vincularse. Si el ahorro no existe o sus valores no cumplen las reglas de un objetivo por valor, el sistema SHALL rechazarlo con un mensaje en español sin cambiar nada. Vincular no SHALL cambiar nada en Kash.

#### Scenario: Crear desde Kash
- **WHEN** un usuario crea en «Viaje a Japón» un objetivo desde su ahorro «Japón», con 750 € de 3.000 €
- **THEN** el objetivo queda vinculado, con progreso del 25 %

#### Scenario: Vincular uno existente
- **WHEN** un usuario vincula un objetivo por valor que tenía 500 de 2.000 al ahorro «Japón»
- **THEN** pasa a 750 € de 3.000 € y conserva su título, su descripción y su fecha

#### Scenario: Objetivo por tareas
- **WHEN** un usuario intenta vincular un objetivo por tareas
- **THEN** el sistema lo rechaza y el objetivo no cambia

### Requirement: Actualizar los objetivos vinculados
El sistema SHALL guardar de cada objetivo vinculado el último valor actual y la última meta leídos de Kash y cuándo se leyeron, y SHALL actualizar los no conseguidos de un elemento cuando el usuario lo abre. Actualizar no SHALL cambiar el título, la descripción ni la fecha, ni marcar el objetivo como conseguido. Los conseguidos SHALL conservar su último valor. Si Kash no responde o hay que reconectar, SHALL conservarse el último valor.

#### Scenario: Aportación en Kash
- **WHEN** el usuario aporta 750 € más al ahorro en Kash y abre el elemento en Synap
- **THEN** el objetivo pasa a 1.500 € de 3.000 €, 50 %

#### Scenario: Kash caído
- **WHEN** el usuario abre el elemento y Kash no responde
- **THEN** ve el último progreso y cuándo se actualizó

#### Scenario: Meta alcanzada
- **WHEN** lo ahorrado llega a la meta
- **THEN** el progreso es 100 % y el objetivo sigue sin conseguir hasta que el usuario lo marque

### Requirement: Desvincular y vínculos rotos
El usuario SHALL poder desvincular un objetivo, que SHALL quedar como uno por valor editable con sus últimos valores. Si el ahorro ya no existe en Kash, el objetivo SHALL conservar su último valor e indicarlo. Un fallo al leer Kash no SHALL tratarse como un ahorro borrado. Desconectar Kash SHALL conservar los vínculos sin actualizarlos. Borrar el objetivo en Synap no SHALL afectar a Kash.

#### Scenario: Desvincular
- **WHEN** un usuario desvincula un objetivo con 1.500 € de 3.000 €
- **THEN** conserva esos valores y puede editarlos

#### Scenario: Ahorro borrado en Kash
- **WHEN** Kash responde bien y el ahorro vinculado ya no está
- **THEN** el objetivo conserva su valor e indica que el ahorro ya no existe

### Requirement: [FRONT] Objetivos vinculados en la página de elemento
Con Kash conectado, el formulario de un objetivo por valor SHALL ofrecer elegir un ahorro de Kash. La tarjeta de un objetivo vinculado SHALL indicar que viene de Kash y cuándo se actualizó, no SHALL ofrecer cambiar el valor y SHALL permitir desvincularlo. La página SHALL mostrar el último progreso sin esperar a Kash y refrescarlo cuando llegue el nuevo.

#### Scenario: Refresco sin espera
- **WHEN** un usuario abre un elemento con un objetivo vinculado
- **THEN** ve el progreso guardado al momento y, cuando Kash responde, el actualizado sin recargar

#### Scenario: Sin Kash conectado
- **WHEN** un usuario sin Kash crea un objetivo por valor
- **THEN** el formulario es el de siempre
