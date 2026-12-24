## 1. Backend (back)

- [x] 1.1 Búsqueda del primer hueco a lo largo de varios días sobre `DayPlanner`, con un test por cada escenario de «Buscar el primer hueco para una duración» y otro de cambio de hora
- [x] 1.2 Consulta del hueco: lectura del calendario por semanas, propio bloque ignorado, fecha límite y estado de la copia, con tests de varias semanas llenas, más de 500 eventos, sin calendario y entradas no válidas
- [ ] 1.3 Endpoint `GET /api/plan/slot`, con tests de integración de la respuesta, los eventos de otro usuario y el acceso sin sesión
- [x] 1.4 El plan del día descarta las tareas con un rato reservado otro día antes de vencer, con tests de los escenarios nuevos y de que los eventos de otros días no se devuelven
- [x] 1.5 Texto del asistente para tareas ya reservadas, que ahora puede ser otro día, con su test
- [ ] 1.6 `dotnet build Synap.slnx` y tests en verde

## 2. Frontend (front)

- [x] 2.1 Horario de «Planificar» en un fichero común y preferencias de fines de semana y de «Planificar al crear», con tests de valores guardados, ausentes y corruptos
- [x] 2.2 Modelo y servicio de la búsqueda de hueco, con tests de los parámetros enviados
- [x] 2.3 «Reservar tiempo» propone el primer hueco libre, dice el horario usado y permite incluir fines de semana, con tests de búsqueda fallida y de respuesta tardía que no pisa lo elegido
- [x] 2.4 Coincidencias en el diálogo: actividad con su hora, reservar o mover igualmente y mover a cuando termine, con un test por escenario, también al mover un bloque
- [x] 2.5 Comprobar el rato al pulsar «Reservar», con tests de una actividad nueva y de consulta fallida
- [x] 2.6 Aviso de que no hay hueco antes de la fecha límite, sin hora elegida, con sus tests
- [x] 2.7 «Planificar al crear» en el formulario de la página de elemento, con tests de cuándo aparece, casilla recordada, «Ahora no» y fallo al reservar
- [x] 2.8 Fecha límite, prioridad y «Planificar al crear» en «Crear › Tarea», y actualización de «Hoy», «Calendario» y «Ámbitos» si es la página abierta, con tests
- [x] 2.9 Texto de «Planificar» para tareas ya reservadas, que ahora puede ser otro día
- [x] 2.10 Revisar a 375px, en escritorio, con teclado y en los dos temas, y `npm run build` y tests en verde

## 3. Comprobación con un calendario real (back)

- [ ] 3.1 Crear y planificar una tarea contra un servidor CalDAV real en un calendario de pruebas, moverla a cuando termina otra actividad, y comprobar que los demás eventos no cambian
