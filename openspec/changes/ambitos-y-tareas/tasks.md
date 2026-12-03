## 1. Backend (back)

- [x] 1.1 Dominio `Area`: creación de ámbito y de hijo, niveles (≤10, ≤40 caracteres), nombre, tipo, color e icono de conjuntos cerrados, renombrar, archivar/restaurar; verificar con tests unitarios de validación en `Synap.UnitTests`
- [x] 1.2 Dominio `WorkTask` y `ChecklistItem`: campos, valores por defecto, cambio de estado, checklist (≤100 ítems, ≤200 caracteres) con reordenación que rechaza conjuntos incompletos o ajenos; verificar con tests unitarios
- [ ] 1.3 Persistencia: configuraciones EF y migración `AddAreasAndTasks` (tablas `areas`, `tasks`, `task_checklist_items`; `reminders.task_id` con CHECK nota-o-tarea; `notes.area_id`; índices de D1 y D3); verificar aplicando la migración sobre una base limpia y con `dotnet build`
- [ ] 1.4 Repositorios y consulta del árbol con contadores agregados por subárbol excluyendo archivados (CTE recursiva) y detección de ciclos al mover; verificar con test de integración con un árbol de tres niveles
- [ ] 1.5 Comandos y consultas de elementos: crear, editar, mover (incluido a raíz), archivar, restaurar, borrar solo si está vacío desligando notas, listar archivados; verificar con tests de integración de cada escenario de `ambitos`
- [ ] 1.6 Comandos y consultas de tareas: crear, editar, cambiar estado, mover, borrar, listar por elemento con opción de descendientes; operaciones de checklist; verificar con tests de integración de los escenarios de `tareas`
- [ ] 1.7 Completar una tarea cancela sus recordatorios pendientes en la misma unidad de trabajo; verificar con test de integración (puntual y recurrente, y que reabrir no los restaura)
- [ ] 1.8 Recordatorios: aceptar `taskId` al crear/editar, rechazar nota y tarea a la vez y tareas ajenas, devolver título de tarea en el listado; verificar con tests de integración
- [x] 1.9 `ReminderMessage`: título de la tarea, ruta de ancestros y enlace a `/tareas/{id}` con los mismos botones; verificar con test unitario del texto compuesto
- [ ] 1.10 Notas: asignar/quitar elemento sin tocar `updated_at`, devolver elemento y nombre con la nota, filtro por elemento en búsqueda y listado; verificar con tests de integración
- [ ] 1.11 Controladores REST de D6 filtrados por usuario (404 para ids ajenos) y mensajes de error en español; verificar con tests de integración de aislamiento entre dos usuarios y en `Synap.Api.http`
- [ ] 1.12 Borrado de usuario elimina elementos, tareas y checklists; verificar con test de integración
- [ ] 1.13 Listado de tareas por fecha límite (`GET /api/tasks?dueFrom=&dueTo=`, ≤62 días) con nombre y color efectivo del elemento, excluyendo elementos archivados o con ancestro archivado (D9); verificar con tests de integración de intervalo, límite de 62 días, archivados y aislamiento entre dos usuarios
- [ ] 1.14 Build y tests del repo en verde (`dotnet build Synap.slnx -v q -nologo` y suite de tests)

## 2. Frontend (front)

- [ ] 2.1 Modelos y servicios HTTP de elementos, tareas y checklist; verificar con tests unitarios de los servicios
- [ ] 2.2 `AreasStore`: carga del árbol, construcción jerárquica desde la lista plana, expandidos persistidos en `localStorage`, refresco tras mutaciones; verificar con tests del store
- [ ] 2.3 Árbol lateral en el layout de escritorio con icono, color heredado, nombre y pendientes, nodo activo y acciones de crear ámbito/hijo; verificar a 1280px que se despliega a cualquier profundidad y recuerda el estado tras recargar
- [ ] 2.4 Navegación: entrada «Ámbitos» en la barra inferior móvil y página `/ambitos`; verificar a 375px sin desplazamiento horizontal
- [ ] 2.5 Diálogos de crear/editar ámbito (con niveles) y elemento (tipo sugerido según profundidad, color, icono), mover con selector que excluye el propio subárbol, archivar, restaurar desde vista de archivados y borrar con confirmación; verificar manualmente cada flujo y el mensaje de «tiene contenido»
- [ ] 2.6 Página `/ambitos/:id`: ruta de ancestros, tarjetas de hijos con pendientes y barra de progreso, notas del elemento y crear nota asignada; verificar con un cliente con dos proyectos y con un id inexistente
- [ ] 2.7 Tareas en la página de elemento: vista lista y tablero alternables y recordadas, orden por fecha límite y prioridad, vencidas resaltadas, arrastre entre columnas que cambia el estado, opción de incluir descendientes; verificar manualmente y con test del ordenamiento
- [ ] 2.8 Detalle `/tareas/:id`: edición de campos, checklist con añadir/editar/marcar/borrar/reordenar arrastrando y progreso, mover y borrar con confirmación; verificar que marcar un ítem actualiza el progreso sin recargar
- [ ] 2.9 Recordatorios desde una tarea (título propuesto), lista de pendientes en la tarea, título y enlace de tarea en la sección «Recordatorios», y aviso de recordatorios cancelados al completar; verificar creando dos recordatorios en una tarea y completándola
- [ ] 2.10 Selector de elemento en compositor y detalle de nota con búsqueda por nombre y ruta, y ruta enlazada en el detalle; verificar asignando y quitando el elemento de una nota
- [ ] 2.11 Tareas en la vista Calendario: fuente de tareas en `CalendarStore` por intervalo visible, elementos de día completo de solo lectura con color del elemento, hechas tachadas y vencidas resaltadas, clic a `/tareas/:id`, interruptor «Mostrar tareas» en `localStorage` ajeno al selector Personal · Trabajo · Ambos; verificar con test del store y del componente, y a 375px en agenda sin desplazamiento horizontal
- [ ] 2.12 Build del repo en verde (`npm run build`) y tests (`npm test`)
