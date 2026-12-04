## MODIFIED Requirements

### Requirement: Navigation adapts to screen size
La web SHALL ofrecer la navegación completa (Notas, Ámbitos, Asistente, Recordatorios, Calendario, Configuración, cerrar sesión) tanto en escritorio como en móvil, sin desplazamiento horizontal a partir de 360px de ancho.

#### Scenario: Mobile navigation
- **WHEN** un usuario autenticado usa la app en una pantalla de menos de 768px
- **THEN** una barra de pestañas inferior, siempre visible y que respeta las zonas seguras del dispositivo, muestra las pestañas «Notas», «Ámbitos», «Asistente» y «Más» y, en el centro, un botón «+» destacado; la pestaña de la sección actual aparece resaltada, y ninguna página requiere desplazamiento horizontal

#### Scenario: Pestaña «Más»
- **WHEN** un usuario toca «Más» en la barra de pestañas
- **THEN** se abre una hoja inferior con «Recordatorios», «Calendario», «Configuración» y «Cerrar sesión», y tocar una sección lleva a ella y cierra la hoja

#### Scenario: Sección de «Más» activa
- **WHEN** el usuario está en Recordatorios, Calendario o Configuración
- **THEN** la pestaña «Más» aparece resaltada

#### Scenario: Botón «+»
- **WHEN** un usuario toca el botón «+» de la barra de pestañas desde cualquier sección
- **THEN** se abre el formulario para crear una nota, igual que con el atajo «n» en escritorio

#### Scenario: Desktop navigation
- **WHEN** un usuario autenticado usa la app en una pantalla de 768px o más
- **THEN** las secciones principales, incluidas «Calendario» y «Ámbitos», son accesibles desde un panel de navegación lateral con una entrada por sección; el árbol de ámbitos se muestra dentro de la sección «Ámbitos», no en ese panel
