## 1. Backend (back)

- [x] 1.1 Añadir a `WorkTask.Create` (`Synap.Domain/Tasks/WorkTask.cs`) el parámetro opcional `checklist`, según D1:
  - rechaza con `ChecklistFull` si trae más de `MaxChecklistItems` textos, antes de crear ningún ítem;
  - añade cada texto con `AddItem` en el orden recibido;
  - devuelve el primer error de ítem sin crear la tarea.

  Verificar con tests en `Synap.UnitTests/Domain/WorkTaskTests.cs`: con 3 textos, progreso 0/3 y el orden se conserva; 101 textos → `ChecklistFull`; texto vacío o de 201 caracteres → error de ítem; sin checklist → igual que hoy.
- [x] 1.2 Añadir `IReadOnlyList<string>? Checklist = null` a `CreateTaskCommand` y a su handler (`Synap.Application/Features/Tasks/TaskCommands.cs`), pasándolo a `WorkTask.Create`. Verificar que `dotnet build Synap.slnx -v q -nologo` compila.
- [x] 1.3 Añadir `Checklist` opcional a `CreateTaskRequest` y mapearlo en `TasksController.Create` (`Synap.Api/Controllers/TasksController.cs`). Verificar con tests en `Synap.IntegrationTests/AreasAndTasksApiTests.cs`:
  - el POST con checklist devuelve la tarea con sus ítems sin marcar y en orden;
  - el POST con 101 ítems o con un ítem vacío responde con un error de validación en español, y la tarea no existe después;
  - el POST sin checklist sigue funcionando.
- [x] 1.4 Ejecutar los comandos `build` de back en `workspace.yaml` y los tests unitarios y de integración de tareas, y verificar que todo pasa.

## 2. Frontend (front)

- [x] 2.1 Añadir `checklist?: string[]` a `TaskInput` (`src/app/core/models/task.model.ts`). Verificar en `area-tasks.store.spec.ts` que `create` envía la checklist en el cuerpo del POST.
- [x] 2.2 Ampliar el formulario de `area-tasks.component.ts` según D3:
  - plegado, que se despliega con título escrito;
  - pasos, prioridad (por defecto media) y fecha;
  - al crear, envía los pasos recortados y sin vacíos, y omite la checklist si queda vacía;
  - al crear con éxito, vacía y pliega el formulario;
  - si falla, conserva todo lo escrito.

  Verificar a mano en `ng serve` los escenarios «Crear con pasos», «Solo el título» y «Fallo al crear».
- [x] 2.3 Implementar las teclas de los pasos según D3:
  - Enter inserta un paso debajo y le da el foco (ignorando `isComposing`);
  - pegar varias líneas crea un paso por línea no vacía, hasta 100;
  - Retroceso en un paso vacío lo borra y enfoca el anterior;
  - límite de 100 pasos y `maxlength` de 200.

  Verificar a mano los escenarios «Enter añade un paso», «Pegar varias líneas» y «Pasos vacíos ignorados».
- [x] 2.4 Revisar el formulario en móvil (375 px) y en vista tablero. Verificar que se despliega y se pliega sin desplazamiento horizontal, y que la tarea creada aparece con su progreso en ambas vistas.
- [x] 2.5 Ejecutar `npm run build` y `npm test`, y verificar que compilan y pasan sin errores.
