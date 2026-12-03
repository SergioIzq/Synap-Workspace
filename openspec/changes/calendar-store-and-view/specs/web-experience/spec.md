## MODIFIED Requirements

### Requirement: Navigation adapts to screen size
La web SHALL ofrecer la navegación completa (Notas, Calendario, Asistente, Ajustes, cerrar sesión) tanto en escritorio como en móvil, sin desplazamiento horizontal a partir de 360px de ancho.

#### Scenario: Mobile navigation
- **WHEN** un usuario autenticado usa la app en una pantalla de menos de 768px
- **THEN** las secciones principales, incluida «Calendario», son accesibles desde una barra de navegación inferior que permanece visible y respeta las zonas seguras del dispositivo, y ninguna página requiere desplazamiento horizontal

#### Scenario: Desktop navigation
- **WHEN** un usuario autenticado usa la app en una pantalla de 768px o más
- **THEN** las secciones principales, incluida «Calendario», son accesibles desde un panel de navegación lateral
