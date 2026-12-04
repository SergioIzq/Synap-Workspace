Seguimiento: SergioIzq/Synap-Workspace#28

## Why

En escritorio cada página se limita a un ancho fijo (entre 736 y 960 px) pegado a la izquierda y deja vacío el resto de la pantalla. Configuración sale apilada en una columna salvo con ventanas de 1200 px o más, cosa que con zoom o pantallas escaladas no ocurre, y el Asistente deja el cuadro de pregunta a media altura con la mitad inferior vacía.

## What Changes

- Configuración reparte sus secciones en columnas según el ancho real que queda junto al menú, no según el ancho de la ventana: una, dos o tres columnas, usando todo el ancho.
- El Asistente ocupa toda la altura: los mensajes se desplazan dentro de su zona y el cuadro de pregunta queda fijo abajo; los mensajes se leen en una columna centrada más ancha que la actual.
- Recordatorios muestra el formulario de nuevo recordatorio a un lado y la lista al otro.
- El detalle de tarea pasa a dos columnas: contenido (título, descripción, checklist) y propiedades (estado, prioridad, fecha límite, recordatorios, mover y borrar).
- El detalle de nota usa el ancho para el contenido y lleva sus datos (elemento, etiquetas, enlace) en una columna lateral.
- La sección Ámbitos y la página de elemento ocupan todo el ancho de la zona de detalle.
- En móvil (menos de 768 px) nada cambia.

## Scope

- Solo disposición en escritorio de las pantallas citadas. Repos afectados: `front`. El repo `back` no cambia.

## Non-goals

- No se rediseñan contenidos, textos ni componentes; no cambia ninguna operación ni la API.
- Notas y Calendario ya usan todo el ancho y no se tocan.
- No cambia la navegación ni el maestro-detalle de Ámbitos.

## Capabilities

### New Capabilities

Ninguna.

### Modified Capabilities

- `web-experience`: el requisito «Settings use the available width» pasa a depender del ancho del contenido y a admitir tres columnas; se añade un requisito para que las páginas de escritorio aprovechen el ancho y la altura disponibles (Asistente, Recordatorios, detalle de tarea, detalle de nota, Ámbitos).

## Impact

- `front`: estilos y plantillas de `settings.page`, `assistant.page`, `reminders.page`, `task-detail.page`, `note-detail.page`, `area.page`, `areas.page` y, si hace falta para la altura del Asistente, `app-shell.component`.
- El detalle de tarea y las páginas de Ámbitos los especifica el change `ambitos-y-tareas`, aún sin archivar; ya están en producción y este change solo cambia su disposición.
