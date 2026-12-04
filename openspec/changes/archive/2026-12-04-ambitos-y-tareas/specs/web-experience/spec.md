## MODIFIED Requirements

### Requirement: Navigation adapts to screen size
La web SHALL ofrecer la navegación completa (Notas, Calendario, Ámbitos, Asistente, Ajustes, cerrar sesión) tanto en escritorio como en móvil, sin desplazamiento horizontal a partir de 360px de ancho.

#### Scenario: Mobile navigation
- **WHEN** un usuario autenticado usa la app en una pantalla de menos de 768px
- **THEN** las secciones principales, incluida «Ámbitos», son accesibles desde una barra de navegación inferior que permanece visible y respeta las zonas seguras del dispositivo, y ninguna página requiere desplazamiento horizontal

#### Scenario: Desktop navigation
- **WHEN** un usuario autenticado usa la app en una pantalla de 768px o más
- **THEN** las secciones principales, incluida «Ámbitos», son accesibles desde un panel de navegación lateral con una entrada por sección; el árbol de ámbitos se muestra dentro de la sección «Ámbitos», no en ese panel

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
