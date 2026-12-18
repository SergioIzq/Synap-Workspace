## 1. Backend (back)

- [x] 1.1 Dominio: `Habit` (nombre, icono, color, días de la semana, día de creación, archivado) y `HabitCheck`, con validaciones de nombre, días y ventana de marcado, y tests unitarios
- [x] 1.2 Dominio: `HabitStats.Compute` (racha actual, mejor racha, porcentaje de 30 días) con tests de los escenarios de la spec (hoy pendiente, racha rota, días no programados, recién creado)
- [x] 1.3 Persistencia: configuración EF Core de `habits` y `habit_checks` (clave compuesta, cascada) y migración
- [x] 1.4 Comandos: crear, editar, archivar, restaurar y borrar, con límite de 50 activos y lo ajeno como inexistente
- [x] 1.5 Marcar y desmarcar un día (idempotente, día local del usuario, día programado y dentro de la ventana), devolviendo el hábito con sus estadísticas
- [x] 1.6 Consultas `GET /api/habits` y `GET /api/habits/archived` con estado de hoy, estadísticas y días marcados de 8 semanas
- [x] 1.7 `HabitsController` y tests de integración de la API (alta, marcado, validaciones, aislamiento entre usuarios, archivo y borrado)
- [x] 1.8 «Hoy»: sección de hábitos programados hoy en `TodayView`, omitida con filtro de ámbito, con tests

## 2. Frontend (front)

- [x] 2.1 Modelos y `HabitService` de hábitos; modelo de «Hoy» con la sección de hábitos
- [x] 2.2 `HabitsStore` con carga, alta, edición, archivo, restauración, borrado y marcado que sustituye el hábito con la respuesta
- [x] 2.3 Página `/app/habitos`: tarjetas con estadísticas, cuadrícula de 8 semanas con días marcables, diálogo de alta y edición, archivados, borrado con confirmación y estado vacío
- [x] 2.4 Navegación: «Hábitos» en la barra lateral y en «Más» en móvil, y ruta perezosa
- [x] 2.5 «Hoy»: sección «Hábitos» tras «vencen hoy» con control para marcar y actualización sin recargar
- [x] 2.6 Tests del store, de la cuadrícula y de la sección de «Hoy»; `npm run build` en verde
