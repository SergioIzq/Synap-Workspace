# tareas Specification

## Purpose

Convierte lo que el usuario tiene que hacer en tareas concretas dentro de sus ámbitos, con estado, fecha límite, prioridad y una checklist de pasos cuyo progreso se ve de un vistazo, distintas de las notas, que siguen siendo material de consulta.

## Requirements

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
El sistema SHALL ofrecer las tareas del usuario con fecha límite dentro de un intervalo de como mucho 62 días, en cualquier estado, excluyendo las de elementos archivados o con un ancestro archivado. La vista «Calendario» de la web SHALL mostrarlas junto a los eventos, cada una como un elemento de día completo en su fecha límite, con el color de su elemento y un estilo que la distinga de un evento; las hechas SHALL mostrarse tachadas y las vencidas no hechas, resaltadas. En la vista las tareas SHALL ser de solo lectura: no se arrastran ni se editan, y pulsar una SHALL abrir su detalle. Con un ámbito elegido en el selector de la vista, SHALL mostrar solo las tareas de elementos de ese ámbito; con «Todos», todas. La vista SHALL ofrecer un interruptor «Mostrar tareas», activo por defecto, que la web recuerda en ese dispositivo.

#### Scenario: Tarea en su día
- **WHEN** un usuario tiene la tarea «Entregar práctica 2» con fecha límite el 15 de diciembre y abre en la vista Calendario la semana que lo incluye
- **THEN** la ve como elemento de día completo el 15 de diciembre, con el color de su elemento

#### Scenario: Selector de ámbito
- **WHEN** un usuario elige el ámbito «Universidad» en la vista Calendario
- **THEN** ve solo las tareas de elementos de «Universidad»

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

### Requirement: [FRONT] Elegir y ver la repetición de una tarea
El formulario de creación de tareas de la página de elemento y el detalle de la tarea SHALL ofrecer un selector «No se repite · Cada día · Cada semana · Cada mes», con el día de la semana o del mes. Por defecto SHALL proponer el día que corresponde a la fecha límite. El selector SHALL estar desactivado mientras no haya fecha límite. Las tareas que se repiten SHALL mostrar un icono de repetición en las listas, el tablero, «Hoy» y la vista Calendario, y su regla en palabras en el detalle («Cada lunes»). Al completar una tarea que se repite, la web SHALL avisar de la fecha de la siguiente ocurrencia y mostrarla sin recargar.

#### Scenario: Selector desactivado sin fecha
- **WHEN** un usuario abre el selector de repetición de una tarea sin fecha límite
- **THEN** el selector está desactivado e indica que primero hay que poner una fecha

#### Scenario: Aviso al completar
- **WHEN** un usuario completa en la lista una tarea que se repite cada mes
- **THEN** la web muestra un aviso con la fecha de la siguiente ocurrencia y la nueva tarea aparece en la lista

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

### Requirement: Las sesiones sobreviven a la tarea
Borrar una tarea SHALL conservar sus sesiones de pomodoro, sin tarea y en su elemento. Mover una tarea a otro elemento SHALL dejar las ya hechas en el elemento en que se hicieron. Completarla no SHALL cambiar ninguna sesión ni terminar el pomodoro en marcha. La siguiente ocurrencia de una tarea que se repite SHALL empezar sin tiempo dedicado.

#### Scenario: Tarea borrada
- **WHEN** un usuario borra una tarea de «Cálculo» con 50 minutos dedicados
- **THEN** «Cálculo» conserva esos 50 minutos

#### Scenario: Tarea movida
- **WHEN** mueve a «Física» una tarea con 25 minutos hechos en «Cálculo»
- **THEN** la tarea conserva sus 25 minutos, que siguen contando en «Cálculo» y no en «Física»

#### Scenario: Tarea que se repite
- **WHEN** completa una tarea semanal con 50 minutos dedicados
- **THEN** la siguiente ocurrencia tiene 0 minutos

### Requirement: [FRONT] Tiempo dedicado en el detalle de la tarea
El detalle de una tarea SHALL mostrar su tiempo dedicado, junto a su duración estimada si la tiene, y sus pomodoros completos. Si supera la estimación, SHALL indicarlo sin depender solo del color. Si no está hecha, SHALL permitir empezar un pomodoro. Al terminar uno de esa tarea, SHALL actualizarse sin recargar la página.

#### Scenario: Frente a la estimación
- **WHEN** un usuario abre una tarea de 2 horas con tres pomodoros completos de 25 minutos
- **THEN** ve 1 hora y 15 minutos de 2 horas y 3 pomodoros

#### Scenario: Sin estimación
- **WHEN** la tarea no tiene duración estimada
- **THEN** ve solo el tiempo dedicado

#### Scenario: Tarea hecha
- **WHEN** la tarea está hecha
- **THEN** ve su tiempo dedicado sin la acción de empezar
