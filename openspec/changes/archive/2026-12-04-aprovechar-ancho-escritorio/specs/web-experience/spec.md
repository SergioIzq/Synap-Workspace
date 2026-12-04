## ADDED Requirements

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

## REMOVED Requirements

### Requirement: Settings use the available width
**Reason**: Dependía del ancho de la ventana (1200 px), así que con el menú lateral, zoom o pantallas escaladas Configuración seguía en una columna con espacio de sobra, y no pasaba de dos columnas.
**Migration**: Lo sustituye «[FRONT] Configuración usa el ancho disponible», que decide las columnas por el ancho del contenido y admite tres.
