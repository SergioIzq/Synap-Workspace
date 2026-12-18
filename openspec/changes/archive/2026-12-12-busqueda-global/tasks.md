## 1. Backend (back)

- [ ] 1.1 Añadir la migración EF con `unaccent`, `pg_trgm` y el índice GIN sobre el título de las tareas (D2). Verificar que la migración se aplica sobre la base de los tests de integración.
- [ ] 1.2 Añadir la búsqueda a `IWorkTaskReadRepository` y crear `SearchTasksQuery` con su handler (D2). Verificar con tests de integración:
  - sin acentos;
  - pendientes primero;
  - elemento archivado excluido;
  - texto de una letra devuelve vacío;
  - tareas ajenas excluidas.
- [ ] 1.3 Exponer `GET /api/tasks/search?q=` en `TasksController`. Verificar con un test de integración que responde 200 con el elemento y el ámbito de cada resultado.
- [ ] 1.4 Ejecutar los comandos `build` de back de `workspace.yaml` y los tests, y verificar que pasan.

## 2. Frontend (front)

- [x] 2.1 Añadir `TaskService.search`. Verificar con su spec.
- [x] 2.2 Crear `CommandPaletteService` y el componente `command-palette` (D3):
  - grupos;
  - debounce;
  - descarte de respuestas obsoletas;
  - teclado;
  - recientes en `localStorage`.

  Verificar con specs del componente: «Respuesta desordenada», selección con flechas y Enter, y recientes.
- [ ] 2.3 Añadir las acciones de navegación, «Nueva nota» y «Nueva tarea en…» (D4). Verificar a mano que «Nueva nota» abre el compositor.
- [ ] 2.4 Conectar en `app-shell` el atajo Ctrl/Cmd+K, el botón de la cabecera y la entrada «Buscar» de «Más», y borrar los recientes al cerrar sesión. Verificar a mano en escritorio y en 375 px.
- [x] 2.5 Ejecutar `npm run build` y `npm test`, y verificar que pasan.
