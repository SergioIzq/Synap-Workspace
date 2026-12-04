# experiencia-movil Specification

## Purpose

Define cómo se comporta la web de Synap en pantallas táctiles y, sobre todo, cuando está instalada como app en el móvil, para que su manejo se parezca al de una app nativa: hojas inferiores, gestos, avisos, confirmaciones, estado de la conexión, teclado y respuesta al tocar.

## Requirements

### Requirement: [FRONT] Diálogos como hojas inferiores en móvil
En pantallas de menos de 768px, los diálogos y paneles de la web SHALL presentarse como hojas que salen desde el borde inferior, ocupan el ancho de la pantalla, respetan la zona segura inferior y muestran un asa en la parte superior. Arrastrar hacia abajo la cabecera de una hoja más de unos 110px, o con un gesto rápido, SHALL cerrarla igual que su botón de cerrar; un arrastre menor SHALL devolverla a su sitio. En pantallas de 768px o más los diálogos SHALL seguir centrados como hasta ahora.

#### Scenario: Diálogo en el teléfono
- **WHEN** un usuario abre un diálogo (por ejemplo, crear un ámbito) en un teléfono de 375px
- **THEN** aparece como hoja inferior a todo el ancho, por encima de la zona segura

#### Scenario: Arrastrar para cerrar
- **WHEN** el usuario arrastra hacia abajo la cabecera de la hoja y la suelta pasado el umbral
- **THEN** la hoja se cierra como si hubiera pulsado su botón de cerrar

#### Scenario: Arrastre corto
- **WHEN** el usuario arrastra la cabecera solo unos pocos píxeles y la suelta
- **THEN** la hoja vuelve a su posición y sigue abierta

#### Scenario: Escritorio sin cambios
- **WHEN** un usuario abre el mismo diálogo en una ventana de 1440px
- **THEN** el diálogo se muestra centrado

### Requirement: [FRONT] El botón Atrás cierra la hoja abierta
En pantallas táctiles, mientras haya una hoja, diálogo o confirmación abierta, el botón o gesto «Atrás» del sistema SHALL cerrar la de más arriba en lugar de salir de la pantalla actual. Cuando no queda ninguna abierta, «Atrás» SHALL navegar como de costumbre. Cerrar una hoja por otro medio SHALL NOT dejar pulsaciones de «Atrás» sin efecto en la pantalla actual.

#### Scenario: Atrás con una hoja abierta
- **WHEN** un usuario de Android tiene abierta una hoja y usa el gesto «Atrás»
- **THEN** la hoja se cierra y sigue en la misma pantalla

#### Scenario: Atrás sin hojas
- **WHEN** el usuario cierra la hoja con su botón y después usa «Atrás»
- **THEN** la app vuelve a la pantalla anterior con esa única pulsación

### Requirement: [FRONT] Confirmaciones como hoja de acciones
En pantallas táctiles, las confirmaciones de la web SHALL mostrarse como hoja de acciones inferior: título y mensaje arriba, la acción principal debajo (en rojo si es destructiva) y «Cancelar» como botón separado al pie. Tocar fuera de la hoja, pulsar Escape o usar «Atrás» SHALL cancelar. En escritorio las confirmaciones SHALL seguir siendo un diálogo centrado.

#### Scenario: Borrar una nota en el móvil
- **WHEN** un usuario elige borrar una nota en el teléfono
- **THEN** aparece una hoja inferior con «Eliminar» en rojo y «Cancelar» aparte, y la nota solo se borra si toca «Eliminar»

#### Scenario: Cancelar tocando fuera
- **WHEN** con la hoja de acciones abierta el usuario toca la zona oscurecida
- **THEN** la hoja se cierra y no se ejecuta la acción

### Requirement: [FRONT] Avisos como snackbar inferior en móvil
En pantallas táctiles, los avisos de la web SHALL mostrarse como una única barra inferior (snackbar) situada por encima de la barra de pestañas, de una o dos líneas, con un icono según el tipo y, cuando el aviso la tenga, su acción (por ejemplo «Deshacer»). Si llega un aviso nuevo SHALL sustituir al actual. Deslizar la snackbar hacia un lado o hacia abajo SHALL descartarla, y mientras se mantiene pulsada SHALL NOT desaparecer. En escritorio los avisos SHALL seguir mostrándose como hasta ahora.

#### Scenario: Aviso de éxito en el móvil
- **WHEN** un usuario guarda una nota en el teléfono
- **THEN** aparece una snackbar de éxito encima de la barra de pestañas, sin tapar ninguna pestaña

#### Scenario: Aviso con acción
- **WHEN** se muestra un aviso que ofrece «Deshacer»
- **THEN** la snackbar muestra el botón «Deshacer» y tocarlo ejecuta la acción

#### Scenario: Descartar deslizando
- **WHEN** el usuario desliza la snackbar hacia un lado
- **THEN** desaparece antes de tiempo

### Requirement: [FRONT] Deslizar para borrar en las listas
En pantallas táctiles, deslizar hacia la izquierda una fila de la lista de notas o de la lista de tareas SHALL descubrir detrás un fondo rojo con una papelera. Si al soltar se ha pasado de unos dos quintos del ancho de la fila, SHALL pedirse la misma confirmación que al borrar esa nota o tarea desde su detalle, y al aceptarla se borra igual; si no, la fila SHALL volver a su sitio. Un desplazamiento vertical de la lista SHALL NOT activar el gesto, y el gesto SHALL NOT abrir la fila.

#### Scenario: Deslizar y confirmar
- **WHEN** un usuario desliza una nota hacia la izquierda más allá del umbral y confirma
- **THEN** la nota se borra y su hueco se cierra

#### Scenario: Deslizar y cancelar
- **WHEN** el usuario desliza una tarea más allá del umbral y cancela la confirmación
- **THEN** la tarea no se borra y su fila vuelve a su sitio

#### Scenario: Desplazar la lista
- **WHEN** el usuario desplaza la lista en vertical con el dedo sobre una fila
- **THEN** la lista se desplaza y la fila no se mueve

### Requirement: [FRONT] Arrastrar para recargar en la app instalada
Cuando la web se usa como app instalada (sin barra del navegador) en una pantalla táctil, arrastrar hacia abajo desde el principio del contenido SHALL mostrar un indicador que, al soltar pasado el umbral, recarga los datos de la pantalla actual y permanece visible mientras se recargan. En una pestaña normal del navegador SHALL NOT activarse, para no duplicar el gesto del navegador. La página entera SHALL NOT rebotar ni recargarse por el gesto nativo dentro de la app instalada.

#### Scenario: Recargar notas
- **WHEN** un usuario de la app instalada está al principio de la lista de notas, arrastra hacia abajo y suelta pasado el umbral
- **THEN** ve el indicador girando y la lista se actualiza con los datos del servidor

#### Scenario: Arrastre a mitad de la lista
- **WHEN** el usuario arrastra hacia abajo con la lista desplazada
- **THEN** la lista se desplaza hacia arriba y no se recarga

#### Scenario: Navegador normal
- **WHEN** el usuario usa la web en una pestaña del navegador del móvil
- **THEN** el gesto de recargar es el propio del navegador

### Requirement: [FRONT] Estado sin conexión visible
Mientras el dispositivo no tenga red, la web SHALL mostrar un banner fijo en la parte superior, debajo de la zona segura, que indique en español que no hay conexión y que los cambios no se guardarán hasta recuperarla, y SHALL NOT mostrar además un aviso de error por cada petición que falle por falta de red. Al recuperar la red el banner SHALL desaparecer.

#### Scenario: Se pierde la red
- **WHEN** el teléfono pasa a modo avión con la app abierta y el usuario intenta guardar una nota
- **THEN** ve el banner «Sin conexión» y no una cadena de avisos de error de red

#### Scenario: Vuelve la red
- **WHEN** el dispositivo recupera la conexión
- **THEN** el banner desaparece sin recargar la página

### Requirement: [FRONT] Teclado con «Siguiente» y «Hecho»
En pantallas táctiles, en un formulario con varios campos de texto, la tecla Intro del teclado del sistema SHALL mostrarse como «Siguiente» y llevar al siguiente campo visible; en el último campo SHALL mostrarse como «Hecho» (o «Buscar» en un buscador). Si un desplegable de sugerencias está abierto, Intro SHALL elegir la opción como hasta ahora. En un área de texto de varias líneas Intro SHALL seguir insertando un salto de línea.

#### Scenario: Pasar de campo
- **WHEN** un usuario rellena el primer campo de un formulario de dos campos y pulsa Intro
- **THEN** el foco pasa al segundo campo sin enviar el formulario

#### Scenario: Último campo
- **WHEN** el usuario pulsa Intro en el último campo
- **THEN** la tecla se muestra como «Hecho» y el comportamiento es el del formulario (enviar o cerrar el teclado)

### Requirement: [FRONT] Respuesta táctil de app nativa
En pantallas táctiles la web SHALL dar respuesta visible a cada pulsación de botones, pestañas y filas (una leve reducción mientras se pulsan), SHALL NOT mostrar el resaltado de color del navegador al tocar ni permitir seleccionar por accidente el texto de botones y pestañas, y SHALL vibrar brevemente al mostrar un aviso de éxito, error o advertencia, al pasar el umbral de deslizar para borrar o de arrastrar para recargar, y al cerrar una hoja arrastrándola. Si el dispositivo no admite vibración, todo SHALL funcionar igual sin ella. Con la preferencia del sistema de reducir movimiento, las animaciones de hojas y snackbar SHALL omitirse o acortarse.

#### Scenario: Vibración al guardar
- **WHEN** un usuario de Android guarda una nota y aparece el aviso de éxito
- **THEN** el teléfono vibra brevemente

#### Scenario: Dispositivo sin vibración
- **WHEN** el mismo aviso aparece en un iPhone
- **THEN** el aviso se muestra igual, sin vibración ni error

#### Scenario: Texto de los botones
- **WHEN** el usuario mantiene pulsada una pestaña de la barra inferior
- **THEN** no se selecciona su texto ni aparece el menú contextual del navegador
