## ADDED Requirements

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

## MODIFIED Requirements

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
