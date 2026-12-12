## 1. Backend (back)

- [ ] 1.1 Añadir `Recurrence.NextOnOrAfter(DateOnly after, DateOnly today)` (D2). Verificar con tests unitarios:
  - diaria;
  - semanal en el mismo día;
  - mensual del 28;
  - completada con retraso, que salta a hoy.
- [ ] 1.2 Añadir `Recurrence?` a `WorkTask`, con validación en `Create`/`Edit` (exige fecha límite; quitar la fecha quita la repetición), y la migración EF. Verificar con tests unitarios en `WorkTaskTests` los escenarios «Repetición sin fecha» y «Quitar la fecha».
- [ ] 1.3 Hacer que completar una tarea con repetición devuelva la siguiente ocurrencia (D3), con la checklist copiada sin marcar, y que la completada pierda la repetición. Verificar con tests unitarios «Siguiente semana», «Checklist sin marcar» y «Reabrir no duplica».
- [ ] 1.4 Persistir la siguiente ocurrencia en los handlers de editar y de cambiar estado, en la misma unidad de trabajo que la cancelación de recordatorios. Exponer `recurrence` y `nextOccurrence` en los DTOs y en `TasksController` (D4). Verificar con tests de integración que el `PATCH /status` crea la tarea siguiente y la devuelve.
- [ ] 1.5 Ejecutar los comandos `build` de back de `workspace.yaml` y los tests de tareas, y verificar que pasan.

## 2. Frontend (front)

- [ ] 2.1 Añadir `recurrence` al modelo de tarea y `nextOccurrence` a la respuesta de cambio de estado. Verificar con specs de `TaskService`.
- [ ] 2.2 Crear el componente `recurrence-picker` (D5) y usarlo en `task-quick-create` y en `task-detail`. Debe quedar desactivado sin fecha y proponer el día de la fecha límite. Verificar a mano «Selector desactivado sin fecha».
- [ ] 2.3 Mostrar el icono de repetición en lista, tablero y vista Calendario, y la regla en palabras en el detalle. Verificar a mano en escritorio y en 375 px.
- [ ] 2.4 Al completar una tarea que se repite, mostrar el aviso con la fecha siguiente e insertar la nueva ocurrencia en el store del elemento. Verificar a mano «Aviso al completar».
- [ ] 2.5 Ejecutar `npm run build` y `npm test`, y verificar que pasan.
