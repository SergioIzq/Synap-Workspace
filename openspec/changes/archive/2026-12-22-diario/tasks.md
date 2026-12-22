## 1. Backend (back)

- [x] 1.1 Dominio: `JournalEntry` y su id, con validaciones de texto, ánimo y día no futuro, y tests unitarios
- [x] 1.2 Dominio: `JournalRangeWording` con tests tabulados (ayer, día de la semana, semana y mes pasados, mes por nombre, últimos N días, fecha, no entendido y cambio de año)
- [x] 1.3 Persistencia: configuración EF Core de `journal_entries` con índice único y cascada, repositorio y migración
- [x] 1.4 Comandos: guardar un día (crear o sustituir en una sola operación) y borrar, con tests
- [x] 1.5 Consultas: un día, un intervalo de hasta 62 días y búsqueda sin acentos con fragmento, con tests
- [x] 1.6 `JournalController` y tests de integración (alta, sustitución, día futuro y zona horaria, intervalo, búsqueda, separación de las notas, aislamiento entre usuarios y cuenta borrada)
- [x] 1.7 Asistente: herramienta `read_journal` con límites y marca de parcial, acción `journalRead` e instrucciones en `AgentPrompt`, con tests
- [x] 1.8 `ai-service`: el texto de los modelos sin acciones y de las conversaciones acotadas nombra el diario, con su test

## 2. Frontend (front)

- [x] 2.1 Modelo y `JournalService`, con la normalización de campos nulos y su test
- [x] 2.2 `JournalStore`: día, mes, guardar, borrar y buscar, descartando respuestas atrasadas, con tests
- [x] 2.3 Página `/app/diario?dia=`: editor con ánimos, guardar, borrar con confirmación y error que conserva lo escrito
- [x] 2.4 Mes con días escritos y su ánimo, cambio de mes, días futuros deshabilitados, y búsqueda que abre el día
- [x] 2.5 Aviso de cambios sin guardar al cambiar de día, salir de la página o cerrar la pestaña
- [x] 2.6 Navegación: «Diario» en la barra lateral y en «Más», y ruta perezosa
- [x] 2.7 Asistente: mostrar la acción `journalRead` sin enlace, con su test
- [x] 2.8 Tests de la página y del mes, revisión a 375px y con teclado, y `npm run build` en verde
