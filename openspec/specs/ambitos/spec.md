# ambitos Specification

## Purpose

Da estructura a la vida del usuario: ámbitos como «Montrel» o «Universidad» que contienen elementos anidados a cualquier profundidad (clientes, proyectos, años, asignaturas…), de los que cuelgan sus tareas y sus notas, y que la web muestra como un árbol navegable.

## Requirements

### Requirement: Un ámbito es un elemento raíz con niveles sugeridos
El sistema SHALL permitir a un usuario autenticado crear ámbitos, que son elementos sin padre. Cada ámbito SHALL poder definir opcionalmente una lista ordenada de nombres de nivel (como máximo 10, cada uno no vacío y de 40 caracteres como máximo), donde el nivel N nombra el tipo de los elementos que están a N pasos del ámbito. Los niveles SHALL ser solo una sugerencia: nunca SHALL impedir crear un elemento a una profundidad sin nombre de nivel ni con un tipo distinto del sugerido. Los niveles de un ámbito SHALL poder editarse en cualquier momento sin cambiar el tipo de los elementos ya creados.

#### Scenario: Ámbito con niveles
- **WHEN** un usuario crea el ámbito «Universidad» con los niveles «Año», «Cuatrimestre» y «Asignatura»
- **THEN** el ámbito queda guardado como elemento raíz con esos tres niveles en ese orden

#### Scenario: Ámbito sin niveles
- **WHEN** un usuario crea el ámbito «Casa» sin niveles
- **THEN** el ámbito queda guardado y sus hijos se crean sin tipo sugerido

#### Scenario: Demasiados niveles
- **WHEN** un usuario define 11 niveles para un ámbito
- **THEN** el sistema lo rechaza con un mensaje en español que indica el máximo, y no guarda nada

#### Scenario: Editar niveles no cambia lo existente
- **WHEN** un usuario cambia el nivel 1 de «Montrel» de «Cliente» a «Cuenta»
- **THEN** los elementos ya creados conservan el tipo «Cliente» y los nuevos hijos directos del ámbito sugieren «Cuenta»

### Requirement: Elementos anidados a cualquier profundidad
El sistema SHALL permitir crear un elemento como hijo de cualquier elemento no archivado del mismo usuario, sin límite de profundidad. Cada elemento SHALL tener un nombre no vacío de 100 caracteres como máximo, único entre sus hermanos sin distinguir mayúsculas ni acentos; un tipo opcional de 40 caracteres como máximo; un color de una paleta fija y un icono de un conjunto fijo, ambos opcionales. Al crear un hijo, el sistema SHALL proponer como tipo el nombre de nivel del ámbito que corresponde a su profundidad, si existe; el usuario SHALL poder cambiarlo o dejarlo vacío. Un elemento sin color ni icono SHALL mostrarse con los de su ancestro más cercano que los tenga. Los hermanos, incluidos los ámbitos entre sí, SHALL tener un orden manual que el usuario cambia indicando el nuevo orden de todos los hermanos no archivados; el sistema SHALL rechazar una reordenación que omita alguno o incluya un elemento que no sea hermano o sea de otro usuario, sin cambiar nada. Un elemento creado o movido bajo otro padre SHALL quedar al final de sus hermanos, y un elemento archivado SHALL conservar su sitio y recuperarlo al restaurarse.

#### Scenario: Hijo con tipo sugerido
- **WHEN** un usuario crea un hijo directo de «Montrel», cuyo nivel 1 es «Cliente»
- **THEN** el formulario propone «Cliente» como tipo y, si el usuario lo acepta, el elemento se guarda con ese tipo

#### Scenario: Tipo distinto al sugerido
- **WHEN** un usuario crea un hijo directo de «Montrel» con el tipo «Interno»
- **THEN** el elemento se guarda con el tipo «Interno»

#### Scenario: Profundidad sin nivel definido
- **WHEN** un usuario crea un elemento a una profundidad para la que el ámbito no tiene nombre de nivel
- **THEN** el elemento se crea sin tipo sugerido

#### Scenario: Nombre repetido entre hermanos
- **WHEN** un usuario crea un hijo llamado «acme» en un elemento que ya tiene un hijo «ACME»
- **THEN** el sistema lo rechaza con un mensaje en español y no guarda nada

#### Scenario: Color heredado
- **WHEN** un elemento sin color es hijo de un ámbito de color verde
- **THEN** la web lo muestra en verde

#### Scenario: Reordenar hermanos
- **WHEN** un usuario ordena los hijos de «Universidad» como «Primero», «Segundo», «Tercero» y «Cuarto»
- **THEN** el orden se guarda y el árbol y la página de «Universidad» los muestran en ese orden

#### Scenario: Reordenación incompleta o ajena
- **WHEN** se pide reordenar los hijos de un elemento con una lista que omite alguno o incluye un elemento que no es hermano o es de otro usuario
- **THEN** el sistema lo rechaza y el orden no cambia

#### Scenario: Nuevo al final
- **WHEN** un usuario crea un hijo en un elemento que ya tiene tres hijos ordenados
- **THEN** el nuevo hijo aparece el cuarto

### Requirement: Editar y mover elementos
El sistema SHALL permitir cambiar el nombre, el tipo, el color y el icono de un elemento, y moverlo bajo otro elemento no archivado del mismo usuario, de cualquier ámbito, o convertirlo en ámbito. Mover un elemento SHALL llevar consigo todo su subárbol, sus tareas y sus notas. El sistema SHALL rechazar mover un elemento bajo sí mismo o bajo uno de sus descendientes, y cualquier cambio que deje dos hermanos con el mismo nombre.

#### Scenario: Proyecto movido a otro cliente
- **WHEN** un usuario mueve el proyecto «Web» del cliente «ACME» al cliente «Globex»
- **THEN** «Web», sus descendientes, sus tareas y sus notas aparecen bajo «Globex» y ya no bajo «ACME»

#### Scenario: Movimiento cíclico
- **WHEN** un usuario intenta mover «Montrel» bajo uno de sus propios descendientes
- **THEN** el sistema lo rechaza con un mensaje en español y el árbol no cambia

### Requirement: Archivar y restaurar elementos
El sistema SHALL permitir archivar y restaurar cualquier elemento. Archivar un elemento SHALL ocultar del árbol ese elemento y todo su subárbol, y sus tareas SHALL dejar de contar como pendientes en los contadores de sus ancestros; nada SHALL borrarse. Un elemento archivado y su contenido SHALL seguir siendo consultables desde una vista de archivados. Restaurar un elemento SHALL devolverlo, con su subárbol, a su sitio en el árbol. No SHALL poder crearse un elemento ni una tarea dentro de un elemento archivado o de un descendiente suyo.

#### Scenario: Asignatura archivada
- **WHEN** un usuario archiva la asignatura «Cálculo», que tiene 2 tareas por hacer
- **THEN** «Cálculo» desaparece del árbol, el contador de su cuatrimestre baja en 2 y las tareas siguen existiendo

#### Scenario: Restaurar
- **WHEN** un usuario restaura «Cálculo» desde la vista de archivados
- **THEN** vuelve a aparecer bajo su cuatrimestre con sus tareas y el contador vuelve a incluirlas

#### Scenario: Crear dentro de un archivado
- **WHEN** un usuario intenta crear una tarea en un elemento archivado
- **THEN** el sistema lo rechaza con un mensaje en español

### Requirement: Borrar un elemento vacío
El sistema SHALL permitir borrar un elemento solo cuando no tiene hijos, archivados o no, ni tareas, ni objetivos, conseguidos o no, ni sesiones de pomodoro; en otro caso SHALL rechazarlo con un mensaje en español que sugiera archivarlo. Al borrar un elemento, las notas que colgaban de él SHALL conservarse sin elemento.

#### Scenario: Elemento con contenido
- **WHEN** un usuario intenta borrar un cliente que tiene proyectos
- **THEN** el sistema lo rechaza indicando que tiene contenido y que puede archivarse

#### Scenario: Elemento con objetivos
- **WHEN** un usuario intenta borrar un elemento sin hijos ni tareas que tiene un objetivo conseguido
- **THEN** el sistema lo rechaza indicando que tiene contenido y que puede archivarse

#### Scenario: Elemento vacío con notas
- **WHEN** un usuario borra un elemento sin hijos, tareas ni objetivos del que cuelga una nota
- **THEN** el elemento desaparece y la nota sigue existiendo sin elemento

#### Scenario: Elemento con tiempo dedicado
- **WHEN** un usuario intenta borrar un elemento sin hijos, tareas ni objetivos en el que hizo un pomodoro
- **THEN** el sistema lo rechaza indicando que tiene contenido y que puede archivarse

### Requirement: Contadores de pendientes y progreso por elemento
Para cada elemento no archivado, el sistema SHALL informar del número de tareas pendientes (por hacer o en curso) y del número de tareas hechas y totales, contando las del propio elemento y las de todos sus descendientes no archivados. Los contadores SHALL reflejar cualquier cambio de tareas o elementos en cuanto el usuario vuelve a consultar el árbol.

#### Scenario: Pendientes agregados
- **WHEN** el proyecto «Web» tiene 2 tareas por hacer y 1 hecha, y el proyecto «App», hermano suyo, 1 en curso
- **THEN** su cliente muestra 3 pendientes y un progreso de 1 de 4

#### Scenario: Tarea completada
- **WHEN** el usuario marca como hecha una tarea pendiente de «Web»
- **THEN** «Web» y todos sus ancestros muestran un pendiente menos

### Requirement: Los ámbitos nunca cruzan usuarios
Todo elemento SHALL ser leído, cambiado, movido, archivado o borrado solo por el usuario que lo posee. Un identificador de elemento de otro usuario SHALL tratarse como si no existiera, también cuando se usa como padre o destino. Borrar un usuario SHALL borrar todos sus elementos.

#### Scenario: Elemento ajeno
- **WHEN** un usuario intenta leer o mover un elemento de otro usuario
- **THEN** el sistema responde como si no existiera y el elemento no cambia

#### Scenario: Padre ajeno
- **WHEN** un usuario crea un elemento indicando como padre un elemento de otro usuario
- **THEN** el sistema lo rechaza como padre inexistente y no guarda nada

#### Scenario: Usuario borrado
- **WHEN** se borra la cuenta de un usuario
- **THEN** se borran todos sus ámbitos y elementos

### Requirement: [FRONT] Árbol de ámbitos
La web SHALL mostrar los ámbitos no archivados del usuario como un árbol desplegable dentro de la sección «Ámbitos», accesible desde la navegación. En pantallas de 768px o más, la sección SHALL presentarse como maestro-detalle: una columna estrecha con el árbol, siempre visible mientras se navega por la sección, y a su derecha la página del elemento seleccionado; sin elemento seleccionado, esa zona SHALL invitar a elegir o crear uno. En pantallas más estrechas, la sección SHALL mostrar solo el árbol y la página de elemento SHALL ocupar la pantalla. Cada nodo SHALL mostrar su icono, su color, su nombre y su número de tareas pendientes cuando es mayor que cero. El árbol SHALL mostrar los hermanos en su orden manual, SHALL recordar en ese dispositivo qué nodos están desplegados, SHALL marcar el elemento abierto y SHALL permitir crear un ámbito y crear un hijo desde cualquier nodo, y reordenar hermanos arrastrando un nodo entre los de su mismo padre.

#### Scenario: Árbol en escritorio
- **WHEN** un usuario con los ámbitos «Montrel» y «Universidad» abre «Ámbitos» en una pantalla de 1280px
- **THEN** ve ambos ámbitos con sus contadores en una columna a la izquierda, puede desplegarlos hasta cualquier profundidad y a la derecha se le invita a elegir un elemento

#### Scenario: Seleccionar en escritorio
- **WHEN** un usuario pulsa «ACME» en el árbol en una pantalla de 1280px
- **THEN** la zona de la derecha muestra la página de «ACME» y el árbol sigue visible con «ACME» marcado

#### Scenario: Despliegue recordado
- **WHEN** un usuario despliega «Montrel» y recarga la página
- **THEN** «Montrel» sigue desplegado

#### Scenario: Móvil
- **WHEN** un usuario abre la web en una pantalla de 375px
- **THEN** llega al árbol desde la navegación inferior y la página no requiere desplazamiento horizontal

### Requirement: [FRONT] Página de elemento
La web SHALL ofrecer una página por elemento con su ruta de ancestros navegable, su nombre, tipo, color e icono; sus hijos no archivados, en su orden manual, como tarjetas que pueden reordenarse arrastrándolas, con nombre, tipo, pendientes y una barra de progreso de tareas hechas sobre totales; sus objetivos (spec `objetivos`), entre los hijos y las tareas; sus tareas (spec `tareas`); y las notas que cuelgan directamente de él, que abren la nota al pulsarlas. Desde la página SHALL poderse editar, mover, archivar o borrar el elemento, y crear un hijo, un objetivo, una tarea o una nota ya asignada a él. En pantallas de 768px o más, la página SHALL mostrarse en la zona de detalle de la sección «Ámbitos», junto al árbol.

#### Scenario: Página de un cliente
- **WHEN** un usuario abre el cliente «ACME», que tiene los proyectos «Web» y «App»
- **THEN** ve la ruta «Montrel › ACME», dos tarjetas con el progreso de cada proyecto, los objetivos de «ACME», las tareas de «ACME» y sus notas

#### Scenario: Nota creada desde un elemento
- **WHEN** un usuario crea una nota desde la página de «Web»
- **THEN** la nota queda asignada a «Web» y aparece en su página

#### Scenario: Elemento inexistente
- **WHEN** un usuario abre la dirección de un elemento que no existe o es de otro usuario
- **THEN** la web muestra que no se encontró, con una forma de volver a los ámbitos

### Requirement: [FRONT] Tiempo dedicado en la página de elemento
La página de un elemento SHALL mostrar el tiempo dedicado esta semana y en total, con el de sus descendientes, y permitir empezar un pomodoro en él si no está archivado. Sin tiempo dedicado, SHALL ofrecer solo empezar. Si el tiempo no puede leerse, el resto de la página SHALL verse igualmente.

#### Scenario: Ámbito con asignaturas
- **WHEN** esta semana un usuario dedicó 2 horas a «Cálculo» y 1 a «Física», y abre «Universidad»
- **THEN** ve 3 horas esta semana

#### Scenario: Mover un elemento
- **WHEN** mueve «Cálculo» a otro ámbito
- **THEN** su tiempo dedicado cuenta en el ámbito nuevo y deja de contar en «Universidad»

### Requirement: Tiempo reservado de un elemento en la semana
El sistema SHALL devolver, junto al tiempo dedicado a un elemento, el reservado en la semana en curso, de lunes a domingo en la zona del usuario. SHALL contar los bloques del elemento y de sus descendientes, y los de las tareas de todos ellos, pasados y futuros, en calendarios activos. Los ratos que coinciden SHALL contar una sola vez. Sin calendario conectado, SHALL indicarse que no se conoce, sin fallar.

#### Scenario: Ratos de varios elementos
- **WHEN** esta semana hay 2 horas reservadas para «Universidad» y una para su hija «Física», a otra hora
- **THEN** «Universidad» tiene 3 horas reservadas esta semana

#### Scenario: Tarea dentro del rato
- **WHEN** «Universidad» tiene reservado de 16:00 a 18:00 y su tarea «Práctica 2», de 16:00 a 17:15
- **THEN** cuentan 2 horas

#### Scenario: Sin calendario
- **WHEN** un usuario sin calendario conectado pide el tiempo de un elemento
- **THEN** recibe el dedicado, y el reservado como desconocido

### Requirement: [FRONT] Tiempo reservado en la página de elemento
La página de un elemento SHALL mostrar los ratos reservados para él, los pasados atenuados, y permitir reservar, mover y quitar con el mismo diálogo y la misma confirmación que en una tarea. Sin calendario conectado, SHALL decirlo y enlazar a Configuración. En un elemento archivado SHALL verse sin la acción de reservar. Si los ratos no pueden leerse, el resto de la página SHALL verse igualmente.

#### Scenario: Reservar desde el elemento
- **WHEN** un usuario abre «Universidad», que tiene ligado el calendario «Clases», y reserva sin cambiar nada
- **THEN** se crea un rato de una hora en «Clases», en el primer hueco libre, y aparece en la página sin recargar

#### Scenario: Solo los suyos
- **WHEN** «Cálculo», hija de «Universidad», tiene un rato reservado y el usuario abre «Universidad»
- **THEN** ese rato no aparece en la lista, pero cuenta en el tiempo reservado de la semana

#### Scenario: Elemento archivado
- **WHEN** un usuario abre un elemento archivado con un rato para mañana
- **THEN** puede verlo, moverlo y quitarlo, pero no reservar otro

### Requirement: [FRONT] Dedicado frente a reservado
La página de un elemento con tiempo reservado esta semana SHALL mostrar lo dedicado esta semana frente a lo reservado. Sin tiempo reservado, o si no se conoce, SHALL mostrar solo lo dedicado.

#### Scenario: Semana a medias
- **WHEN** esta semana un usuario reservó 5 horas para «Universidad» y le ha dedicado 3
- **THEN** su página muestra 3 horas de 5 reservadas esta semana

#### Scenario: Reservado sin empezar
- **WHEN** ha reservado 2 horas y no ha dedicado nada
- **THEN** ve que lleva 0 minutos de 2 horas reservadas

### Requirement: [FRONT] Avisar al borrar un elemento con ratos reservados
Los ratos reservados no SHALL impedir borrar un elemento. Si tiene ratos próximos, la confirmación SHALL avisar de que sus eventos seguirán en el calendario.

#### Scenario: Borrar con un rato próximo
- **WHEN** un usuario borra un elemento vacío que tiene un rato reservado para mañana
- **THEN** la confirmación lo avisa, y al aceptar el elemento se borra y el evento sigue en su calendario
