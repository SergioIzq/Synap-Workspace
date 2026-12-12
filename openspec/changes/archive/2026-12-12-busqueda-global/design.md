## Context

- `GET /api/notes/search` ya hace búsqueda de texto completo en español, insensible a acentos y paginada.
- El árbol de ámbitos ya vive en el front, en `AreasStore`, que carga el shell.
- `app-shell.component.ts` tiene un `@HostListener('document:keydown')` para el atajo «n».
- Las tareas no tienen búsqueda.

## Goals / Non-Goals

**Goals:**
- Responder a cada pulsación de forma fluida, con menos de 300 ms de servidor en datos personales normales.

**Non-Goals:**
- Un endpoint de búsqueda unificado en el back (ver D1).

## Decisions

### D1. Tres fuentes compuestas en el front, no un endpoint `/api/search`

La paleta lanza en paralelo la búsqueda de notas y la nueva de tareas, y filtra los ámbitos en memoria. Cada grupo se pinta según llega.

Alternativa descartada: `/api/search` agregado en el back. Ahorra una petición, pero acopla dos búsquedas con rankings distintos y obliga a duplicar la de notas. Con dos peticiones paralelas la latencia es la de la más lenta, la misma que con una agregada.

### D2. Búsqueda de tareas con `unaccent` + `ILIKE` y un índice trigram

Las tareas son textos cortos y su número por usuario es pequeño (cientos). Se usa:

- `unaccent(lower(title)) LIKE '%' || unaccent(lower(@q)) || '%'`, y lo mismo sobre `description`;
- un índice GIN `pg_trgm` sobre `unaccent(lower(title))`.

Orden: `status = done`, después coincidencia en título, y después `updated_at desc`. Las tareas se filtran por usuario con la CTE de ancestros que ya usan las otras consultas de tareas.

Alternativa descartada: `tsvector` en español como en notas. El stemming sobra con títulos de pocas palabras y falla con prefijos («inf» no encuentra «informe»), que en una paleta es lo habitual.

Las extensiones `unaccent` y `pg_trgm`: si no están habilitadas en la base, la migración las crea con `CREATE EXTENSION IF NOT EXISTS`, igual que se hizo con `vector`.

### D3. Componente `command-palette` en `shared/components`, abierto por un servicio

- `CommandPaletteService` expone `open()`. El shell lo llama desde el atajo, el botón y la hoja «Más».
- Ctrl/Cmd+K se intercepta con `preventDefault` aunque haya un campo enfocado, a diferencia de «n».
- En escritorio la paleta es un `p-dialog` modal centrado; en móvil, la hoja a pantalla completa ya usada en `experiencia-movil`.
- Debounce de 150 ms. Las respuestas obsoletas se descartan con `switchMap`.
- Los recientes son un array de como mucho 8 `{tipo, id, título}` en `localStorage` por usuario. Se borran al cerrar sesión, igual que las conversaciones del asistente.

### D4. Acciones

Las acciones son una lista estática: navegación a cada sección, «Nueva nota» (abre el compositor como el atajo «n») y «Nueva tarea en <elemento>» por cada elemento que coincide. Se filtran por el texto como los ámbitos.

## Risks / Trade-offs

- [Ctrl+K es en algunos navegadores el atajo de la barra de búsqueda] → `preventDefault` lo anula solo con la app enfocada, que es lo esperado en apps web.
- [El árbol de ámbitos en memoria puede no estar cargado al abrir la paleta en frío] → La paleta llama a `AreasStore.ensureLoaded()`; el grupo de ámbitos aparece cuando llega.

## Migration Plan

Migración EF aditiva: extensiones e índice. Rollback: borrar el índice.
