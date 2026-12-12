Seguimiento: SergioIzq/Synap-Workspace#68

## Why

Para encontrar algo en Synap hay que saber antes dónde está: la búsqueda solo cubre notas, y las tareas y los elementos solo se encuentran navegando por el árbol de ámbitos. Con cada vez más tareas y elementos, ir a algo concreto cuesta varios clics. Una paleta de búsqueda global, que es el patrón habitual de las apps de productividad, lo resuelve con un atajo.

## What Changes

- **[BACK]** Búsqueda de tareas del usuario por título y descripción, sin distinguir mayúsculas ni acentos, que excluye las de elementos archivados. Las no hechas van antes que las hechas.
- **[FRONT]** Paleta de búsqueda global:
  - Se abre con Ctrl+K (Cmd+K en macOS) desde cualquier página, con un botón de búsqueda en la cabecera y, en móvil, desde la hoja «Más».
  - Agrupa resultados de notas (búsqueda existente), tareas (nueva) y ámbitos o elementos (árbol ya cargado en el front).
  - Ofrece acciones: ir a cada sección, «Nueva nota» y «Nueva tarea en…».
  - Se maneja entero con teclado: flechas, Enter y Escape.
- **[FRONT]** Los resultados recientes elegidos se recuerdan en el dispositivo y se muestran con la paleta vacía.

## Scope

- Endpoint de búsqueda de tareas.
- Componente de paleta en el shell de la web, con su atajo y su botón.

## Non-goals

- Búsqueda semántica en la paleta: para eso está el asistente.
- Buscar en eventos del calendario, recordatorios o el contenido de la checklist.
- Atajos de teclado globales aparte de Ctrl+K y una ayuda de atajos. Eso es del change futuro `atajos-de-teclado`, anunciado en #59, que deberá respetar Ctrl+K.

## Capabilities

### New Capabilities

- `busqueda-global`: búsqueda de tareas y la paleta de búsqueda global de la web.

### Modified Capabilities

Ninguna. La búsqueda de notas se reutiliza sin cambiar su contrato.

## Impact

- Repos afectados: **back** y **front**.
- **back:**
  - `SearchTasksQuery` en `Features/Tasks`.
  - `GET /api/tasks/search?q=&limit=` en `TasksController`.
  - Índice de búsqueda sobre `work_tasks`.
- **front:**
  - Nuevo `shared/components/command-palette`.
  - `app-shell.component.ts` (atajo, botón y entrada en «Más»).
  - `TaskService.search`.
