## 1. Backend (back)

- [x] 1.1 Dominio: `GoalId` y `Goal` con sus validaciones (título, descripción, valores, unidad, forma de medir fija), conseguir y reabrir, con tests unitarios
- [x] 1.2 Dominio: `GoalProgress` por tareas y por valor, con tests tabulados de los escenarios de la spec (meta decreciente, fuera del recorrido, sin tareas, redondeo)
- [x] 1.3 Persistencia: configuración EF Core de `goals` y `goal_tasks` con sus cascadas, repositorio de escritura y migración
- [x] 1.4 Comandos: crear (elemento escribible y límite de 50), editar, cambiar valor, conseguir, reabrir y borrar, con tests
- [x] 1.5 Sustituir las tareas vinculadas en el alta y la edición, comprobando solo las que se añaden, con tests
- [x] 1.6 Consulta de los objetivos de un elemento con progreso, tareas vinculadas y orden
- [x] 1.7 Borrar un elemento: los objetivos cuentan como contenido y el mensaje los nombra
- [x] 1.8 `GoalsController`, con las rutas de objetivos del elemento incluidas, con tests de integración (alta, valor, tareas de descendiente y ajenas, tarea movida, borrada y repetida, orden, aislamiento entre usuarios, borrado del elemento)

## 2. Frontend (front)

- [x] 2.1 Modelo y `GoalService`, con la normalización de campos nulos y su test
- [x] 2.2 `AreaGoalsStore`: carga, alta, edición, valor, tareas, conseguir, reabrir y borrar, con tests
- [x] 2.3 Diálogo de alta y edición: forma de medir solo al crear, valores o tareas según la medida, y lo escrito se conserva si falla
- [x] 2.4 Sección «Objetivos» en la página de elemento: tarjetas con progreso y fecha, valor editable en la tarjeta, invitación al 100 %, conseguidos plegados, borrado con confirmación y estado vacío
- [x] 2.5 Recargar los objetivos por tareas cuando cambia una tarea en la misma página
- [x] 2.6 Tests de la sección y del diálogo, revisión a 375px y con teclado, y `npm run build` en verde
