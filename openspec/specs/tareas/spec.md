# tareas Specification

## Purpose

Convierte lo que el usuario tiene que hacer en tareas concretas dentro de sus ámbitos, con estado, fecha límite, prioridad y una checklist de pasos cuyo progreso se ve de un vistazo, distintas de las notas, que siguen siendo material de consulta.

## Requirements

### Requirement: Una tarea pertenece a un elemento
El sistema SHALL permitir crear una tarea en cualquier elemento no archivado del usuario. Una tarea SHALL tener un título no vacío de 200 caracteres como máximo; una descripción opcional de 10.000 caracteres como máximo; un estado entre «por hacer», «en curso» y «hecha», que por defecto es «por hacer»; una fecha límite opcional, que es un día del calendario sin hora; y una prioridad entre «baja», «media» y «alta», que por defecto es «media». El sistema SHALL rechazar una tarea con título vacío o demasiado largo, descripción demasiado larga, o estado o prioridad fuera de esos valores, con un mensaje en español, sin guardar nada. Una fecha límite pasada SHALL aceptarse.

#### Scenario: Tarea creada
- **WHEN** un usuario crea en «Cálculo» la tarea «Entregar práctica 2» con fecha límite el 15 de diciembre y prioridad alta
- **THEN** queda guardada en «Cálculo» como «por hacer» con esa fecha y esa prioridad

#### Scenario: Valores por defecto
- **WHEN** un usuario crea una tarea indicando solo el título
- **THEN** queda como «por hacer», con prioridad media y sin fecha límite

#### Scenario: Título vacío
- **WHEN** un usuario crea una tarea con un título vacío o solo con espacios
- **THEN** el sistema la rechaza con un mensaje en español y no guarda nada

### Requirement: Editar, mover y borrar tareas
El sistema SHALL permitir cambiar cualquier campo de una tarea, cambiar solo su estado sin enviar el resto, moverla a otro elemento no archivado del mismo usuario y borrarla. Los cambios SHALL validarse igual que la creación. Borrar una tarea SHALL borrar su checklist.

#### Scenario: Cambio de estado
- **WHEN** un usuario pasa una tarea de «por hacer» a «en curso»
- **THEN** la tarea queda «en curso» y el resto de sus campos no cambia

#### Scenario: Tarea movida
- **WHEN** un usuario mueve una tarea de «Web» a «App»
- **THEN** la tarea aparece en «App» con su checklist y deja de aparecer en «Web»

#### Scenario: Tarea borrada
- **WHEN** un usuario borra una tarea con checklist
- **THEN** la tarea y sus ítems dejan de existir

### Requirement: Checklist de una tarea
Una tarea SHALL poder tener una checklist ordenada de como máximo 100 ítems, cada uno con un texto no vacío de 200 caracteres como máximo y una marca de hecho. El sistema SHALL permitir añadir un ítem al final, cambiar su texto, marcarlo y desmarcarlo, borrarlo y reordenar la checklist entera indicando el nuevo orden de todos sus ítems. El sistema SHALL informar del progreso de la checklist como ítems marcados sobre ítems totales. Marcar o desmarcar ítems SHALL NOT cambiar el estado de la tarea, ni cambiar el estado de la tarea SHALL marcar o desmarcar ítems.

#### Scenario: Progreso
- **WHEN** una tarea tiene 5 ítems y el usuario marca 3
- **THEN** el progreso de su checklist es 3/5

#### Scenario: Reordenar
- **WHEN** un usuario arrastra el último ítem a la primera posición
- **THEN** la checklist se guarda y se devuelve en el nuevo orden

#### Scenario: Reordenación incompleta
- **WHEN** se pide reordenar una checklist con una lista que omite alguno de sus ítems o incluye uno ajeno
- **THEN** el sistema lo rechaza y el orden no cambia

#### Scenario: Límite de ítems
- **WHEN** un usuario añade un ítem a una checklist que ya tiene 100
- **THEN** el sistema lo rechaza con un mensaje en español

#### Scenario: Estado independiente
- **WHEN** un usuario marca todos los ítems de una tarea «en curso»
- **THEN** la tarea sigue «en curso» hasta que el usuario la marque como hecha

### Requirement: Las tareas nunca cruzan usuarios
Toda tarea y todo ítem de checklist SHALL ser leído, cambiado o borrado solo por el usuario que los posee. Un identificador de tarea, de ítem o de elemento de otro usuario SHALL tratarse como si no existiera. Borrar un usuario SHALL borrar todas sus tareas.

#### Scenario: Tarea ajena
- **WHEN** un usuario intenta leer, cambiar o borrar una tarea de otro usuario
- **THEN** el sistema responde como si no existiera y la tarea no cambia

#### Scenario: Elemento destino ajeno
- **WHEN** un usuario intenta crear o mover una tarea a un elemento de otro usuario
- **THEN** el sistema lo rechaza como elemento inexistente

### Requirement: [FRONT] Tareas en la página de elemento en lista o tablero
La página de un elemento SHALL mostrar sus tareas directas en una de dos vistas, que el usuario alterna y que la web recuerda en ese dispositivo: una lista agrupada por estado con las hechas al final y plegadas, ordenada dentro de cada estado por fecha límite (sin fecha al final) y luego por prioridad; o un tablero con una columna por estado. Cada tarea SHALL mostrar su título, su prioridad, su fecha límite resaltada si ya pasó y no está hecha, y el progreso de su checklist si tiene. En la lista, el progreso de una tarea con checklist SHALL desplegar sus ítems debajo de la fila, donde el usuario los marca y desmarca sin salir de la página; cada marca SHALL guardarse al momento y actualizar el progreso, y añadir, editar, borrar o reordenar ítems sigue en el detalle de la tarea. En el tablero, arrastrar una tarea a otra columna SHALL cambiar su estado. La página SHALL ofrecer además ver las tareas del elemento y de todos sus descendientes no archivados, indicando en cada una a qué elemento pertenece.

#### Scenario: Tablero
- **WHEN** un usuario abre «Web» en vista tablero y arrastra una tarea de «por hacer» a «en curso»
- **THEN** la tarea queda en la columna «en curso» y su estado se guarda

#### Scenario: Marcar la checklist desde la lista
- **WHEN** un usuario despliega en la lista la checklist de una tarea con progreso 0/3 y marca un ítem
- **THEN** el ítem queda marcado, se guarda y el progreso de la fila pasa a 1/3 sin salir de la página

#### Scenario: Vista recordada
- **WHEN** un usuario elige la vista tablero y recarga la página
- **THEN** la página sigue en vista tablero

#### Scenario: Tarea vencida
- **WHEN** una tarea «por hacer» tiene una fecha límite anterior a hoy
- **THEN** su fecha se muestra resaltada como vencida

#### Scenario: Tareas del subárbol
- **WHEN** un usuario activa ver las tareas de los descendientes en el cliente «ACME»
- **THEN** ve también las tareas de «Web» y «App», cada una con el nombre de su proyecto

### Requirement: [FRONT] Detalle de una tarea
La web SHALL ofrecer un detalle de tarea, con dirección propia, donde el usuario vea y edite todos sus campos, gestione su checklist (añadir, editar, marcar, borrar y reordenar arrastrando), vea el progreso, vea sus recordatorios pendientes y cree uno nuevo ya ligado a ella, la mueva a otro elemento y la borre.

#### Scenario: Marcar un ítem
- **WHEN** un usuario marca un ítem en el detalle de una tarea con 2 de 4 hechos
- **THEN** el progreso pasa a 3/4 sin recargar la página

#### Scenario: Enlace directo
- **WHEN** un usuario abre la dirección de una de sus tareas
- **THEN** ve su detalle con la ruta de ancestros de su elemento

### Requirement: [FRONT] Sonido al marcar ítems de la checklist
La web SHALL reproducir un sonido corto cuando el usuario marca un ítem de la checklist de una tarea, tanto en el detalle de la tarea como en la checklist desplegada de la lista de tareas. Si con ese ítem quedan marcados todos los ítems de la checklist, SHALL reproducir en su lugar un sonido de «completado» algo más largo. Desmarcar un ítem SHALL NOT reproducir sonido. El sonido SHALL generarse en el navegador, sin descargar ficheros de audio. Configuración > Apariencia SHALL ofrecer un interruptor «Sonido al completar», activado por defecto, cuya elección se recuerda en ese dispositivo; con el interruptor desactivado no suena nada. Si el navegador no puede reproducir audio, marcar el ítem SHALL funcionar igual, sin sonido ni error.

#### Scenario: Marcar un ítem
- **WHEN** una tarea tiene 5 ítems, 2 marcados, y el usuario marca otro
- **THEN** suena el sonido corto y el progreso pasa a 3/5

#### Scenario: Completar la checklist
- **WHEN** una tarea tiene 5 ítems, 4 marcados, y el usuario marca el quinto
- **THEN** suena el sonido de «completado», más largo que el corto, y no suena el corto

#### Scenario: Desmarcar no suena
- **WHEN** el usuario desmarca un ítem marcado
- **THEN** no suena nada

#### Scenario: Sonido desactivado
- **WHEN** el usuario desactiva «Sonido al completar» en Configuración y después marca un ítem
- **THEN** el ítem se marca sin sonido, y el interruptor sigue desactivado tras recargar la página en ese dispositivo

### Requirement: Tareas con fecha límite en la vista Calendario
El sistema SHALL ofrecer las tareas del usuario con fecha límite dentro de un intervalo de como mucho 62 días, en cualquier estado, excluyendo las de elementos archivados o con un ancestro archivado. La vista «Calendario» de la web SHALL mostrarlas junto a los eventos, cada una como un elemento de día completo en su fecha límite, con el color de su elemento y un estilo que la distinga de un evento; las hechas SHALL mostrarse tachadas y las vencidas no hechas, resaltadas. En la vista las tareas SHALL ser de solo lectura: no se arrastran ni se editan, y pulsar una SHALL abrir su detalle. El selector Personal · Trabajo · Ambos SHALL NOT afectar a las tareas. La vista SHALL ofrecer un interruptor «Mostrar tareas», activo por defecto, que la web recuerda en ese dispositivo.

#### Scenario: Tarea en su día
- **WHEN** un usuario tiene la tarea «Entregar práctica 2» con fecha límite el 15 de diciembre y abre en la vista Calendario la semana que lo incluye
- **THEN** la ve como elemento de día completo el 15 de diciembre, con el color de su elemento

#### Scenario: Abrir la tarea
- **WHEN** un usuario pulsa una tarea en la vista Calendario
- **THEN** se abre su detalle

#### Scenario: Elemento archivado
- **WHEN** una tarea con fecha límite pertenece a un elemento archivado o con un ancestro archivado
- **THEN** no aparece en la vista Calendario

#### Scenario: Interruptor recordado
- **WHEN** un usuario desactiva «Mostrar tareas» y recarga la página
- **THEN** la vista Calendario sigue mostrando solo eventos

#### Scenario: Intervalo demasiado largo
- **WHEN** se piden las tareas con fecha límite en un intervalo de más de 62 días
- **THEN** el sistema lo rechaza con un mensaje en español
