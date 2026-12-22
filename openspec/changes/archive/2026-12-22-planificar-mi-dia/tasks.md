## 1. Backend (back)

- [x] 1.1 Duración estimada en `WorkTask` (crear, editar, quitar y conservar en la siguiente ocurrencia), con tests de los límites, de un valor no múltiplo de 15 y de la repetición
- [x] 1.2 Columna con su migración, y duración en los contratos y lecturas de tareas y de «Hoy»; comprobar con tests que se guarda y se devuelve, y que la migración no cambia las tareas existentes
- [x] 1.3 `DayPlanner`: huecos, pausa, redondeo y colocación, con un test por cada escenario de «Cómo se colocan las tareas»
- [x] 1.4 Consulta de candidatas con su orden, con tests de cada condición, elementos archivados, ámbito y aislamiento entre usuarios
- [x] 1.5 Consulta del plan: día y horas en la zona del usuario, eventos ocupados, tareas ya reservadas y estado del calendario, con tests de cambio de hora, copia atrasada, sin calendario y entradas no válidas
- [x] 1.6 Endpoint `GET /api/plan`, con tests de integración de la respuesta, el ámbito ajeno y el acceso sin sesión
- [ ] 1.7 `dotnet build Synap.slnx` y tests en verde

## 2. Frontend (front)

- [x] 2.1 Duración en modelos y servicio de tareas, y en todos los guardados completos, con un test de que «Para mañana» la conserva
- [x] 2.2 Selector de duración en los formularios de creación y en el detalle, y duración visible en lista, tablero y «Hoy», con tests
- [x] 2.3 «Reservar tiempo» propone la duración estimada, con tests con y sin ella
- [x] 2.4 Modelo, servicio y store del plan: horario recordado, día inicial, ajustes y coincidencias, con tests
- [x] 2.5 Página «Planificar» y botón en «Hoy», con tests de plan, tareas que no caben, sin candidatas, sin calendario y calendario atrasado
- [x] 2.6 Aceptar el plan: reservas en serie, resultado por tarea y reintento, con tests de fallo parcial, respuesta perdida y cambio de calendario antes de reintentar
- [x] 2.7 Revisar a 375px, en escritorio, con teclado y en los dos temas, y `npm run build` en verde

## 3. Comprobación con un calendario real (back)

- [ ] 3.1 Aceptar un plan de varias tareas contra un servidor CalDAV real en un calendario de pruebas, y comprobar que se crean todos los bloques y que los demás eventos no cambian
