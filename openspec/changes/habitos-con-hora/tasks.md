## 1. Backend (back)

- [ ] 1.1 Hora y duración en `Habit` con sus reglas y mensajes en español, con tests de solo una de las dos, límites de duración y un hábito que pasa de medianoche
- [ ] 1.2 Columnas y migración, y los dos campos en el alta, la edición y las respuestas de hábitos, con tests de crear, cambiar y quitar la hora conservando las marcas
- [ ] 1.3 Consulta `GET /api/habits/occurrences`, con un test por escenario de «Consultar los hábitos por fechas»
- [ ] 1.4 Hora y duración en los hábitos de «Hoy», con su test
- [ ] 1.5 Hábitos como tiempo ocupado en el plan del día y en el primer hueco, y su lista en la respuesta del plan, con tests de cumplido, no programado, archivado, plan de un ámbito, varias semanas y cambio de hora
- [ ] 1.6 Tests de integración de los campos nuevos, de las apariciones y de los hábitos de otro usuario, y corregir en `HabitsApiTests` la comprobación de `completionRate`, que espera un nulo que la API omite
- [ ] 1.7 `dotnet build Synap.slnx` y tests en verde

## 2. Frontend (front)

- [ ] 2.1 Campos nuevos y apariciones en el modelo y el servicio de hábitos, con tests de una respuesta sin ellos
- [ ] 2.2 Hora y duración en el diálogo, y hora en la tarjeta, con tests de añadirla, quitarla y del error del servidor
- [ ] 2.3 Hábitos en la línea de tiempo de «Hoy» y su hora en la sección «Hábitos», con tests de cumplido, pasado sin cumplir y día solo con hábitos
- [ ] 2.4 Hábitos en «Calendario»: carga por rango, franja, interruptor recordado y filtro de ámbito, con tests de cada caso y de consulta fallida
- [ ] 2.5 Panel del hábito en «Calendario» con marcar y desmarcar, con tests de un día que no se puede marcar y de fallo al guardar
- [ ] 2.6 Hábitos en «Planificar» y en el aviso de coincidencia, con sus tests
- [ ] 2.7 Hábitos como coincidencia en «Reservar tiempo», también al confirmar, con tests de mover a cuando termine y de consulta fallida
- [ ] 2.8 Revisar a 375px, en escritorio, con teclado y en los dos temas, y `npm run build` y tests en verde
