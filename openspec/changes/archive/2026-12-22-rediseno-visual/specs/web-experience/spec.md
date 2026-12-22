## MODIFIED Requirements

### Requirement: Navigation adapts to screen size
La web SHALL ofrecer la navegación completa (Hoy, Calendario, Hábitos, Diario, Notas, Asistente, Bandeja, Ámbitos, Recordatorios, Revisión semanal, Configuración, cerrar sesión) tanto en escritorio como en móvil, sin desplazamiento horizontal a partir de 360px de ancho.

#### Scenario: Mobile navigation
- **WHEN** un usuario autenticado usa la app en una pantalla de menos de 768px
- **THEN** una barra de pestañas inferior, siempre visible y que respeta las zonas seguras del dispositivo, muestra las pestañas «Hoy», «Notas», «Ámbitos», «Asistente» y «Más» y, en el centro, un botón «+» destacado; la pestaña de la sección actual aparece resaltada, y ninguna página requiere desplazamiento horizontal

#### Scenario: Pestaña «Más»
- **WHEN** un usuario toca «Más» en la barra de pestañas
- **THEN** se abre una hoja inferior con «Buscar», las secciones que no tienen pestaña agrupadas como en escritorio, «Configuración» y «Cerrar sesión», y tocar una sección lleva a ella y cierra la hoja

#### Scenario: Sección de «Más» activa
- **WHEN** el usuario está en una sección que no tiene pestaña propia, como Calendario, Diario o Configuración
- **THEN** la pestaña «Más» aparece resaltada

#### Scenario: Botón «+»
- **WHEN** un usuario toca el botón «+» de la barra de pestañas desde cualquier sección
- **THEN** se abre el formulario para crear una nota, igual que con el atajo «n» en escritorio

#### Scenario: Desktop navigation
- **WHEN** un usuario autenticado usa la app en una pantalla de 768px o más
- **THEN** las secciones principales, incluidas «Calendario» y «Ámbitos», son accesibles desde un panel de navegación lateral con una entrada por sección, repartidas en tres grupos con su nombre visible: «Mi día» (Hoy, Calendario, Hábitos y Diario), «Lo que sé» (Notas y Asistente) y «Organizar» (Bandeja, Ámbitos, Recordatorios y Revisión semanal); Configuración y cerrar sesión quedan al pie, la sección actual aparece resaltada y el árbol de ámbitos se muestra dentro de la sección «Ámbitos», no en ese panel

#### Scenario: Ventana baja
- **WHEN** el panel lateral no cabe en la altura de la ventana
- **THEN** se desplaza por sí solo y todas sus entradas siguen siendo accesibles

## ADDED Requirements

### Requirement: [FRONT] Botón «Crear» en escritorio
En pantallas de 768px o más, el panel lateral SHALL ofrecer un botón «Crear», disponible desde cualquier sección, con las opciones «Nota» y «Tarea». «Nota» SHALL abrir el mismo formulario que el atajo «n». «Tarea» SHALL pedir el título y el elemento al que pertenece, y crearla sin abandonar la página actual. El botón y sus opciones SHALL poder usarse con teclado.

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

### Requirement: [FRONT] Textos legibles en los dos temas
En tema claro y en tema oscuro, todo texto que informe o identifique un control SHALL tener un contraste de al menos 4,5:1 con su fondo, o de 3:1 si es texto grande. Los iconos, bordes y casillas necesarios para entender o usar un control SHALL tener al menos 3:1. Quedan fuera los controles deshabilitados y lo puramente decorativo. Esto incluye el texto teñido con el color de un ámbito y el texto escrito sobre el color de un evento, con cualquier color de la paleta.

#### Scenario: Árbol de ámbitos en tema claro
- **WHEN** un usuario con el tema claro abre «Ámbitos»
- **THEN** lee el nombre y el número de pendientes de cada nodo del árbol

#### Scenario: Menú lateral en tema claro
- **WHEN** un usuario con el tema claro mira el panel lateral
- **THEN** «Buscar» y «Cerrar sesión» se leen con el mismo contraste mínimo que el resto

#### Scenario: Ámbito de color claro
- **WHEN** una tarea pertenece a un ámbito de color ámbar y el tema es claro
- **THEN** el nombre del elemento, teñido con ese color, cumple el contraste mínimo

### Requirement: [FRONT] Cabecera de página común
Todas las secciones con sesión iniciada SHALL empezar con la misma cabecera: el título de la página como encabezado principal, alineado siempre en la misma posición, un texto de apoyo opcional y, a su derecha en escritorio, las acciones de la página. En móvil las acciones SHALL pasar debajo del título si no caben. Cada página SHALL tener un único encabezado principal.

#### Scenario: Cambiar de sección
- **WHEN** un usuario pasa de «Notas» a «Hábitos» y a «Recordatorios» en escritorio
- **THEN** el título aparece en el mismo sitio y con el mismo tamaño en las tres

#### Scenario: Cabecera en móvil
- **WHEN** un usuario abre una página con acciones en una pantalla de 375px
- **THEN** el título y las acciones se ven completos sin desplazamiento horizontal

### Requirement: [FRONT] El color identifica el ámbito
Donde la web muestre una tarea junto al nombre de su elemento SHALL usar el color efectivo de ese elemento, el propio o el heredado, para su nombre o su marca, y en «Hoy» también para la casilla de completar. Un elemento sin color SHALL usar un color neutro. El color SHALL NOT ser la única forma de saber a qué ámbito pertenece algo: su nombre SHALL estar siempre visible o accesible.

#### Scenario: Tareas de ámbitos distintos
- **WHEN** «Hoy» muestra una tarea de «Trabajo», de color índigo, y otra de «Casa», de color verde
- **THEN** la casilla y el nombre del elemento de cada una llevan su color, y el nombre se lee en ambas

#### Scenario: Elemento sin color
- **WHEN** ni un elemento ni sus ancestros tienen color
- **THEN** sus tareas se muestran con un color neutro

### Requirement: [FRONT] Notas en mosaico
La lista de notas SHALL repartir las notas de la página en varias columnas cuando el ancho lo permite, y en una sola en móvil, con cada nota a su altura natural. El texto, el código y los enlaces SHALL distinguirse por el aspecto de su tarjeta además de por su indicador de tipo. En escritorio, la búsqueda y los filtros SHALL ocupar una sola fila cuando el ancho lo permita, y SHALL indicarse cuántos filtros de estado y etiqueta hay activos. El orden de lectura y de tabulación SHALL coincidir con el visual, columna a columna.

#### Scenario: Escritorio
- **WHEN** un usuario con 20 notas de varios tipos abre «Notas» en una ventana de 1440px
- **THEN** las ve en varias columnas, todas completas y sin que ninguna tape a otra

#### Scenario: Móvil
- **WHEN** un usuario abre «Notas» en una pantalla de 375px
- **THEN** las ve en una sola columna sin desplazamiento horizontal

#### Scenario: Filtros activos
- **WHEN** un usuario tiene un filtro de estado y una etiqueta aplicados
- **THEN** ve que hay dos filtros activos sin tener que abrirlos
