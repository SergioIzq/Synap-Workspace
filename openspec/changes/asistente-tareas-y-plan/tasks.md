## 1. Frontend (front)

- [ ] 1.1 Tipos de acción de tarea creada, tareas consultadas y plan propuesto en la conversación, con tests de textos, enlaces y conservación al recargar
- [ ] 1.2 «Planificar» se abre en el día y el ámbito que indique su dirección, con tests de valores ausentes, no válidos y de un ámbito ajeno
- [ ] 1.3 Revisar a 375px, en escritorio, con teclado y en los dos temas, y `npm run build` en verde

## 2. Backend (back)

- [ ] 2.1 Buscar un ámbito o elemento por nombre: único, varios, ninguno, archivado y ajeno, con tests de cada caso
- [ ] 2.2 `list_tasks` con su consulta, con tests de periodo, vencidas, ámbito con sus elementos, palabras del título, tope con total y aislamiento entre usuarios
- [ ] 2.3 `create_task`, con tests de cada campo, sin elemento, elemento dudoso, fecha que no es un día, valores no válidos y llamada repetida
- [ ] 2.4 `propose_plan`, con tests de hoy, mañana, horario indicado, sin candidatas, sin calendario, copia atrasada y de que no se escribe nada
- [ ] 2.5 Tipo tarea en la comprobación de afirmaciones, con tests de una tarea anunciada y no creada, y creada y anunciada
- [ ] 2.6 Instrucciones del asistente y textos de conversaciones acotadas y de modelos sin acciones, en el back y en el servicio de IA, con sus tests
- [ ] 2.7 Medir los tokens añadidos por petición y ajustarlos al tope del diseño
- [ ] 2.8 `dotnet build Synap.slnx` y tests del back y del servicio de IA en verde

## 3. Comprobación con Groq real (back)

- [ ] 3.1 Con una clave real y el modelo por defecto, probar consultas, creaciones, planes y frases ambiguas entre nota, tarea y recordatorio, y anotar los fallos
