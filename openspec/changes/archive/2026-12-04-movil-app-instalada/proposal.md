Seguimiento: SergioIzq/Synap-Workspace#48

## Why

Synap se usa sobre todo como app instalada (PWA) en el móvil, pero en ese uso sigue comportándose como una web de escritorio estrechada: seis pestañas apretadas abajo, diálogos y confirmaciones centrados, avisos arriba lejos del pulgar, sin gestos y sin aviso cuando no hay red. En Kash ya resolvimos lo mismo y el resultado se siente como una app nativa; toca llevar ese manejo a Synap.

## What Changes

- **Barra de pestañas inferior rediseñada**: cuatro secciones principales, un botón central «+» para capturar una nota y una pestaña «Más» con el resto de secciones y «Cerrar sesión». Sustituye a la barra actual de seis enlaces.
- **Diálogos como hojas inferiores** en móvil, que se cierran arrastrando la cabecera hacia abajo; el botón o gesto «Atrás» de Android cierra la hoja abierta en lugar de salir de la pantalla.
- **Confirmaciones como hoja de acciones** (acción destructiva en rojo, «Cancelar» aparte, al alcance del pulgar).
- **Avisos como snackbar inferior** sobre la barra de pestañas, una a la vez, con acción opcional («Deshacer»), deslizable para descartarla.
- **Deslizar para borrar** filas en la lista de notas y en la lista de tareas, que abre la confirmación.
- **Arrastrar para recargar** en la app instalada, donde el navegador no ofrece el gesto.
- **Banner «Sin conexión»** en lugar de un aviso de error por petición fallida.
- **Teclado**: Intro muestra «Siguiente» y salta al siguiente campo; en el último, «Hecho».
- **Respuesta táctil**: vibración breve al confirmar o fallar una operación (donde el dispositivo la admita), pulsación visible, sin resaltado azul ni selección accidental de texto en controles y sin rebote de la página entera.

## Capabilities

### New Capabilities
- `experiencia-movil`: comportamiento de la web en pantallas táctiles y como app instalada (hojas, gestos, avisos, confirmaciones, conexión, teclado y respuesta táctil). Todo `[FRONT]`.

### Modified Capabilities
- `web-experience`: el requisito «Navigation adapts to screen size» cambia la navegación móvil a cuatro pestañas, «+» y «Más».

## Scope

- Solo pantallas táctiles (puntero grueso) o de menos de 768 px; el escritorio no cambia.
- Arrastrar para recargar solo en la app instalada (modo `standalone`).
- Repos afectados (`workspace.yaml`): **`front`**. El back no cambia.

## Non-goals

- Notificaciones push web (los recordatorios siguen por Telegram).
- Funcionamiento sin conexión ni cola de cambios pendientes: el banner solo informa.
- Búsqueda global, atajos o la guía de usuario de Kash.
- Rediseñar páginas concretas más allá de lo que exigen estas piezas comunes.

## Impact

- `front`: shell (`app-shell.component.ts`), `app.html` (avisos y confirmaciones), `styles.scss`, servicios nuevos de capa (gestos, Atrás, teclado, vibración, conexión) y una directiva de deslizar para borrar aplicada a las listas de notas y tareas. Kash-Frontend sirve de referencia (`mobile-ux.service.ts`, `swipe-eliminar.directive.ts`, `app.pull-to-refresh.ts`, `hoja-acciones`, `snackbar`, `sin-conexion`, `_mobile.scss`), adaptado a las convenciones de Synap.
- Sin dependencias nuevas ni cambios de API.
