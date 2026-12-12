## 1. Backend (back)

- [ ] 1.1 Sustituir `CalendarScope` por `AreaId?` en `Calendar`, con `SetArea`, según D5. Añadir la migración EF con el paso de datos de D6. Verificar con un test de integración que un calendario `Work` de un usuario con ámbito raíz «Trabajo» queda ligado a él y que uno `Personal` sin ámbito coincidente queda sin ámbito.
- [ ] 1.2 Cambiar `CalendarManagementCommands`, `CalendarQueries` y `CalendarController` para aceptar y devolver `areaId`. Verificar con tests de integración:
  - ligar a un ámbito raíz propio funciona;
  - ligar a un elemento no raíz, a uno ajeno o a uno archivado responde con error de validación en español;
  - `null` quita el ámbito.
- [ ] 1.3 Comprobar que borrar un ámbito con calendarios ligados funciona y los deja sin ámbito, y que archivarlo conserva el vínculo. Verificar con tests de integración de `AreasController`.
- [ ] 1.4 Adaptar `ICalendarReader`/`CalendarReader` al filtro por `AreaId?`, tratando los ámbitos archivados como sin ámbito. Verificar con tests de `CalendarReader` y con `dotnet build`.
- [ ] 1.5 Cambiar la herramienta de calendario del agente (`AgentTools`, `AssistantAgent`) a `area` por nombre, según D7. Verificar con `AgentCalendarToolTests`: ámbito con calendarios, ámbito sin calendarios y ámbito inexistente.
- [ ] 1.6 Agrupar los eventos del briefing por ámbito, con «Otros» al final, en `BriefingMessage`. Verificar con `BriefingMessageTests`: varios ámbitos, un solo grupo sin agrupar, ámbito archivado en «Otros».
- [ ] 1.7 Extraer `IDormantNotePicker` de `BriefingContentService` (D3) sin cambiar el comportamiento. Verificar que `BriefingResurfacingTests` sigue pasando.
- [ ] 1.8 Añadir a `IWorkTaskReadRepository` la lectura de tareas de «Hoy» (D2) con el ámbito raíz de cada tarea. Verificar con tests de integración: vencidas, de hoy (incluida una hecha hoy), en curso, exclusión de archivados y filtro por ámbito.
- [ ] 1.9 Crear `GetTodayQuery`, su handler y `TodayController` (`GET /api/today?areaId=`), según D1. Verificar con tests de integración:
  - el día local en Europe/Madrid a las 00:30;
  - el límite y el total por sección;
  - el ámbito ajeno responde 404;
  - con filtro no hay recordatorios ni nota.
- [ ] 1.10 Ejecutar los comandos `build` de back de `workspace.yaml` y todos los tests, y verificar que pasan.

## 2. Frontend (front)

- [ ] 2.1 Cambiar el modelo y el servicio de calendario a `areaId`. Sustituir el selector Personal/Trabajo de Configuración por un selector de ámbito con «Sin ámbito» y el enlace a Ámbitos cuando no hay ninguno. Verificar con los specs del servicio y a mano en `ng serve`.
- [ ] 2.2 Sustituir en la vista Calendario el selector «Personal · Trabajo · Ambos» por el selector de ámbito recordado por dispositivo, aplicándolo a eventos y tareas. Verificar a mano los escenarios «Selector de ámbito» y «Todos incluye los calendarios sin ámbito».
- [ ] 2.3 Crear `core/models/today.model.ts`, `TodayService` y `TodayStore` (D8) con el ámbito persistido en `localStorage`. Verificar con specs del store que el filtro se envía y se recuerda.
- [ ] 2.4 Crear `features/today/pages/today.page.ts` con las secciones en el orden de la spec, el estado vacío, el selector de ámbito y las acciones «Completar» y «Para mañana». Verificar a mano en escritorio y en 375 px.
- [ ] 2.5 Añadir la ruta `hoy` y cambiar las redirecciones de `''` a `hoy` en `app.routes.ts`. Poner Hoy primero en la navegación lateral y en la barra inferior, y reordenar «Más» (D8). Verificar a mano que `/` abre «Hoy» y la navegación en móvil.
- [ ] 2.6 Ejecutar `npm run build` y `npm test`, y verificar que compilan y pasan.
