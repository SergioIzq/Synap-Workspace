# web-experience Specification

## Purpose

Defines the cross-cutting behavior of the Synap web app that users rely on regardless of feature: usable navigation on any screen size, theme preference, safe handling of destructive actions, feedback on operations, and a consistent language.

## Requirements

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

### Requirement: Theme preference
The web app SHALL let the user choose between light, dark, and system theme, remember the choice on that device, and apply it on load without first showing the other theme.

#### Scenario: Dark theme chosen
- **WHEN** a user selects the dark theme in Settings
- **THEN** the whole app switches to dark colors immediately and stays dark after reloading

#### Scenario: System theme followed
- **WHEN** a user has the system option selected and their operating system switches between light and dark
- **THEN** the app follows the operating system's appearance

### Requirement: Destructive actions require confirmation
La web SHALL pedir confirmación explícita antes de borrar una nota, una tarea, un elemento o un ítem de checklist con texto, de borrar la API key de Groq o de regenerar el token de acceso personal.

#### Scenario: Note deletion confirmed
- **WHEN** un usuario elige borrar una nota y confirma
- **THEN** la nota se borra y el usuario ve una notificación de éxito

#### Scenario: Note deletion cancelled
- **WHEN** un usuario elige borrar una nota y cancela la confirmación
- **THEN** la nota no se borra

#### Scenario: Borrado de tarea cancelado
- **WHEN** un usuario elige borrar una tarea y cancela la confirmación
- **THEN** la tarea no se borra

### Requirement: Operation feedback
The web app SHALL show a brief, non-blocking notification in Spanish after each create, update, delete, or tag operation, and after any unexpected server or network error, including a response that does not come from the API, and SHALL never show the user a raw technical parsing or transport error.

#### Scenario: Successful operation
- **WHEN** a user saves an edited note
- **THEN** a success notification is shown

#### Scenario: Unexpected failure
- **WHEN** a request fails with a server error or the network is unreachable
- **THEN** an error notification in Spanish is shown and the user is not left without feedback

#### Scenario: Response that is not from the API
- **WHEN** a request to the API receives a web page or any other response that is not a valid API response, even with a success status
- **THEN** the app treats it as a failure and shows a Spanish message saying the server could not be reached, never a message such as "Unexpected token '<'"

### Requirement: Unknown routes
The web app SHALL show a "page not found" screen for unknown addresses, with a way back to the notes.

#### Scenario: Unknown address visited
- **WHEN** a user navigates to an address that does not exist in the app
- **THEN** a not-found page is shown with a link back to Notes

### Requirement: Single interface language
All user-visible text in the web app, including messages originating from the backend, SHALL be in Spanish.

#### Scenario: Backend message displayed
- **WHEN** the app displays a message received from the backend or AI service
- **THEN** that message is in Spanish

### Requirement: Recognisable app identity
The web app SHALL present itself as "Synap" with the Synap logo in browser tabs, bookmarks, and when installed on a phone or desktop, in both light and dark browser themes.

#### Scenario: Browser tab
- **WHEN** a user opens the app in a browser
- **THEN** the tab shows the Synap logo and the title "Synap"

#### Scenario: Installed app
- **WHEN** a user adds the app to their home screen on iOS or installs it on Android or desktop
- **THEN** the launcher shows the name "Synap" and the Synap logo, not a framework's default icon

### Requirement: Note summaries show type and age
The notes list SHALL show, for each note, what kind of note it is, how long ago it was created, and its status when it has one, and bookmark notes SHALL show the linked site.

#### Scenario: Different note types are distinguishable
- **WHEN** a user's list contains a text note, a code snippet and a bookmark
- **THEN** each is displayed with its own type indicator, code snippets in a monospaced block, and bookmarks with the site's domain and, when available, its title and preview image

#### Scenario: Relative creation time
- **WHEN** a user views a note created two hours ago
- **THEN** its summary shows the age in Spanish, such as "hace 2 h"

#### Scenario: Status alongside type and age
- **WHEN** a user views a note that carries a status
- **THEN** its summary shows that status in Spanish without displacing its type indicator or its age

### Requirement: [FRONT] Configuración usa el ancho disponible
La página de Configuración SHALL repartir sus secciones en columnas según el ancho que queda para el contenido junto al menú, y no según el ancho de la ventana: una columna cuando ese ancho es menor de unos 720 px, dos columnas a partir de unos 720 px y tres a partir de unos 1200 px, ocupando todo el ancho del contenido y sin desplazamiento horizontal. En móvil (menos de 768 px de ventana) SHALL mostrarse en una sola columna.

#### Scenario: Portátil con pantalla escalada
- **WHEN** un usuario abre Configuración en una ventana de 1100 px de ancho con el menú lateral visible
- **THEN** las secciones se reparten en dos columnas que ocupan todo el ancho del contenido

#### Scenario: Monitor ancho
- **WHEN** un usuario abre Configuración y el contenido junto al menú mide 1300 px
- **THEN** las secciones se reparten en tres columnas sin desplazamiento horizontal

#### Scenario: Móvil
- **WHEN** un usuario abre Configuración en un teléfono de 375 px
- **THEN** las secciones se apilan en una sola columna

### Requirement: [FRONT] Las páginas de escritorio aprovechan el ancho y la altura
En escritorio (ventana de 768 px o más) las páginas SHALL usar el ancho disponible junto al menú en lugar de quedarse en un ancho fijo pegado a un lado, sin que una línea de texto corrido se estire más de lo legible y sin desplazamiento horizontal. En concreto:
- El Asistente SHALL ocupar toda la altura disponible: la conversación se desplaza dentro de su zona y el cuadro de pregunta queda siempre visible abajo; la conversación se lee en una columna centrada.
- Recordatorios SHALL mostrar el formulario de nuevo recordatorio y la lista de recordatorios lado a lado cuando hay espacio para ambos.
- El detalle de tarea SHALL mostrar en una columna el título, la descripción y la checklist, y en otra columna estrecha el estado, la prioridad, la fecha límite, los recordatorios y las acciones de mover y borrar.
- El detalle de nota SHALL mostrar el contenido a lo ancho y sus datos (elemento, etiquetas y enlace) en una columna lateral.
- La sección Ámbitos y la página de elemento SHALL ocupar todo el ancho de la zona de detalle.
En móvil (menos de 768 px) todas estas páginas SHALL seguir mostrándose en una sola columna como hasta ahora.

#### Scenario: Asistente con cuadro de pregunta abajo
- **WHEN** un usuario abre el Asistente en escritorio sin ninguna conversación
- **THEN** el cuadro de pregunta aparece al pie de la zona de contenido y el espacio sobrante queda encima

#### Scenario: Conversación larga
- **WHEN** la conversación del Asistente no cabe en pantalla
- **THEN** se desplaza solo la conversación y el cuadro de pregunta sigue visible abajo

#### Scenario: Recordatorios lado a lado
- **WHEN** un usuario abre Recordatorios en una ventana de 1440 px
- **THEN** ve el formulario de nuevo recordatorio y la lista a la vez, uno junto al otro

#### Scenario: Detalle de tarea en dos columnas
- **WHEN** un usuario abre una tarea en una ventana de 1440 px
- **THEN** ve la descripción y la checklist en la columna principal y el estado, la prioridad, la fecha y los recordatorios en la columna lateral

#### Scenario: Detalle de nota con datos al lado
- **WHEN** un usuario abre una nota en una ventana de 1440 px
- **THEN** el contenido ocupa el ancho principal y el elemento, las etiquetas y el enlace aparecen en una columna lateral

#### Scenario: Página de elemento a todo el ancho
- **WHEN** un usuario abre un elemento en una ventana de 1600 px
- **THEN** sus tareas, hijos y notas ocupan todo el ancho que queda a la derecha del árbol

#### Scenario: Móvil sin cambios
- **WHEN** un usuario abre cualquiera de estas páginas en un teléfono de 375 px
- **THEN** la página se muestra en una sola columna sin desplazamiento horizontal

### Requirement: Keyboard shortcut to create a note
The web app SHALL open the note composer when the user presses "n" while not typing in a field.

#### Scenario: Shortcut from another page
- **WHEN** a signed-in user presses "n" on any app page while no input has focus
- **THEN** the notes page opens with the composer expanded and focused

#### Scenario: Typing is not hijacked
- **WHEN** a user types the letter "n" inside any text field
- **THEN** the letter is typed normally and nothing else happens

### Requirement: Notes list is paginated with visible page controls
The notes list SHALL show one page of notes at a time with visible controls to move between pages and choose the page size (10, 20 or 50, default 20), SHALL state which range of notes is shown out of the total, and SHALL keep the current page, page size and filters (search text, tag, type) in the page address so that reloading, going back or opening the same address shows the same results.

#### Scenario: Moving to another page
- **WHEN** a user with 45 notes is on page 1 with a page size of 20 and selects page 2
- **THEN** notes 21 to 40 replace the previous ones, the list scrolls back to its start, and the list states "Mostrando 21–40 de 45"

#### Scenario: Changing the page size
- **WHEN** a user on page 3 changes the page size to 50
- **THEN** the list shows page 1 with up to 50 notes

#### Scenario: Changing a filter
- **WHEN** a user on page 2 changes the search text, tag or type filter
- **THEN** the list shows page 1 of the new results

#### Scenario: Back button restores the page
- **WHEN** a user on page 3 opens a note and then goes back
- **THEN** the list shows page 3 again with the same filters and page size

#### Scenario: Single page of results
- **WHEN** all of a user's matching notes fit on one page
- **THEN** no page navigation controls are shown

#### Scenario: Requested page no longer exists
- **WHEN** a user opens an address for a page beyond the last one, for example after deleting notes
- **THEN** the list shows the last existing page instead of an empty list

#### Scenario: Page controls on a phone
- **WHEN** a user views a list with many pages on a screen 360px wide
- **THEN** the page controls fit on screen without horizontal scrolling

### Requirement: Every note on the page is fully visible
The notes list SHALL display every note of the current page in full: no note may remain hidden, transparent, clipped or overlapped by another element after the list has loaded or changed, whatever the number of notes, screen size or navigation that led to it.

#### Scenario: Page with many notes
- **WHEN** a user opens a page containing 20 notes of mixed types
- **THEN** all 20 notes are shown completely and none is partially or fully hidden

#### Scenario: List changes while it is being shown
- **WHEN** the list is replaced quickly several times, such as when changing filters or pages in succession, navigating from another section, or after creating a note
- **THEN** once the final list is shown, all of its notes are fully visible

### Requirement: The notes list shows and changes a note's status
The notes list SHALL show each note's status, in Spanish, and SHALL show nothing in its place for a note that carries none. The user SHALL be able to change a note's status, and clear it, from the list itself without opening the note, and the change SHALL be reflected without reloading the page. The note composer SHALL let the user choose a status while capturing a note, leaving it unset by default.

#### Scenario: A marked note shows its status
- **WHEN** a user's list contains notes marked pending, in progress, paused and completed
- **THEN** each shows its own status indicator, labelled in Spanish

#### Scenario: An unmarked note shows no status
- **WHEN** a user's list contains a note carrying no status
- **THEN** no status indicator is shown for it, and the note is otherwise displayed in full as any other

#### Scenario: Changing a status from the list
- **WHEN** a user changes a note's status from the notes list
- **THEN** the status is saved, the note's indicator updates in place, and a brief notification in Spanish confirms it

#### Scenario: Clearing a status from the list
- **WHEN** a user clears the status of a note from the notes list
- **THEN** the note is saved with no status and its indicator disappears

#### Scenario: Choosing a status while capturing
- **WHEN** a user opens the note composer
- **THEN** a status can be chosen but none is preselected, and leaving it alone creates a note with no status

### Requirement: The notes list can be filtered by status
The notes list SHALL offer a status filter allowing one or more statuses to be selected at once, and allowing notes that carry no status to be selected in the same way. With nothing selected, the list SHALL show every note except those marked completed, including notes that carry no status. The selected filter SHALL be reflected in the page address alongside the other filters, so that the view can be reloaded and shared.

#### Scenario: Nothing selected
- **WHEN** a user opens the notes list without choosing a status filter
- **THEN** their notes of every status except completed are shown, and notes carrying no status are shown among them

#### Scenario: Several statuses at once
- **WHEN** a user selects pending and in progress in the status filter
- **THEN** only notes of those two statuses are listed

#### Scenario: Seeing completed notes
- **WHEN** a user selects completed in the status filter
- **THEN** their completed notes are listed

#### Scenario: Seeing notes that are not work
- **WHEN** a user selects the option for notes with no status
- **THEN** only notes carrying no status are listed

#### Scenario: The filter survives a reload
- **WHEN** a user filtering by status reloads the page or opens its address again
- **THEN** the same status filter is applied, together with any search term, tag, type and page

#### Scenario: Status filter combined with the others
- **WHEN** a user filters by status while a search term or tag filter is active
- **THEN** only notes satisfying every filter are listed, and the pagination reflects that count

### Requirement: [FRONT] Botón «Crear» en escritorio
En pantallas de 768px o más, el panel lateral SHALL ofrecer un botón «Crear», disponible desde cualquier sección, con las opciones «Nota» y «Tarea». «Nota» SHALL abrir el mismo formulario que el atajo «n». «Tarea» SHALL pedir el título y el elemento al que pertenece, permitir indicar fecha límite, prioridad y duración, y crearla sin abandonar la página actual. El botón y sus opciones SHALL poder usarse con teclado.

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

#### Scenario: Crear una tarea con fecha y prioridad
- **WHEN** un usuario crea desde «Crear» una tarea para el viernes con prioridad alta
- **THEN** la tarea queda guardada con esa fecha y esa prioridad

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

### Requirement: [FRONT] La página abierta refleja la tarea creada
Tras crear una tarea con «Crear», o reservarle tiempo a continuación, la página abierta SHALL actualizarse si muestra esa tarea o ese tiempo, sin que el usuario la recargue.

#### Scenario: Tarea para hoy
- **WHEN** un usuario en «Hoy» crea desde «Crear» una tarea que vence hoy
- **THEN** la tarea aparece en «Hoy»

#### Scenario: Crear y planificar desde cualquier página
- **WHEN** un usuario en «Calendario» crea desde «Crear» una tarea con fecha límite y duración, y reserva el hueco propuesto
- **THEN** sigue en «Calendario» y ve el bloque a esa hora
