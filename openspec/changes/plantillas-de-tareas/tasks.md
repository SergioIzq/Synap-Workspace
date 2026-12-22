## 1. Backend (back)

- [ ] 1.1 Dominio: `TaskTemplate` y su id, con validación de nombre, número de tareas, plazos y cada tarea mediante `WorkTask.Create`, y tests unitarios
- [ ] 1.2 Dominio: construir las tareas de una plantilla para un elemento y una fecha, con tests (antes, mismo día, después, sin plazo, cambio de año, checklist sin marcar)
- [ ] 1.3 Persistencia: configuración EF Core de `task_templates` con `jsonb` y cascada, repositorio y migración `AddTaskTemplates`, con test de ida y vuelta del `jsonb`
- [ ] 1.4 Comandos y consulta: listar, crear con límite de 50, editar y borrar, con tests
- [ ] 1.5 Comando para usar una plantilla: elemento propio y no archivado, fecha válida y todo o nada, con tests
- [ ] 1.6 `TaskTemplatesController` y tests de integración (alta, edición, uso, elemento archivado, aislamiento entre usuarios y cuenta borrada)

## 2. Frontend (front)

- [ ] 2.1 Modelo, `TaskTemplateService` con normalización de campos nulos y cálculo de fechas de la vista previa, con tests
- [ ] 2.2 `TaskTemplatesStore`: cargar, guardar y borrar, y acción de usar en `AreaTasksStore`, con tests
- [ ] 2.3 Página `/app/plantillas`: lista, estado vacío, duplicar y borrar con confirmación, y acceso desde «Ámbitos»
- [ ] 2.4 Editor de plantilla: tareas, pasos, plazos, reordenar con botones, error que conserva lo escrito y aviso de cambios sin guardar
- [ ] 2.5 Diálogo «Desde plantilla» en las tareas de un elemento: plantilla, fecha, vista previa, creación y recarga de tareas y contadores
- [ ] 2.6 Tests del editor y del diálogo, revisión a 375px y con teclado, y `npm run build` en verde
