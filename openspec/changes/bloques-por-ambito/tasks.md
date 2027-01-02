## 1. Backend (back)

- [ ] 1.1 Reconocer y formar el `UID` de un bloque de elemento; verificar con tests unitarios de ida y vuelta, de un bloque de tarea y de textos que se le parecen
- [ ] 1.2 Escritura y lectura de bloques por dueño, tarea o elemento (D2); verificar con los tests actuales de bloques de tarea en verde y uno por operación con un bloque de elemento
- [ ] 1.3 Listar y reservar en `/api/areas/{id}/blocks`, y mover y quitar por la ruta actual; verificar con tests de integración de cada escenario, incluidos elemento archivado, ajeno y borrado, respuesta perdida y máximo de bloques
- [ ] 1.4 `areaBlock` en los eventos de «Calendario» y en los del plan (D3); verificar con tests de elemento archivado, borrado y ajeno, y de que un bloque de tarea no cambia
- [ ] 1.5 `DayPlanner` con ratos preferidos y ocupados por duración (D4); verificar con tests unitarios de ratos seguidos, tarea que no cabe dentro, evento dentro y mismos resultados que hoy sin ratos
- [ ] 1.6 Plan del día con los ratos de elementos; verificar con un test por escenario, incluidos la repetición y el elemento archivado, y con los del asistente en verde
- [ ] 1.7 Elemento opcional en la búsqueda del primer hueco (D5); verificar con tests de tarea del ámbito, de otro ámbito, al mover un rato y de elemento ajeno
- [ ] 1.8 Tiempo reservado de la semana en los totales de un elemento (D6); verificar con tests de unión de ratos, límite de semana en la zona del usuario, descendientes, calendario desactivado y sin calendario
- [ ] 1.9 Comprobar el conjunto: `dotnet build Synap.slnx` y todos los tests, incluidos los de integración, en verde

## 2. Frontend (front)

- [ ] 2.1 Modelos y servicio de bloques de elemento; verificar con tests de una API sin los campos nuevos
- [ ] 2.2 Diálogo de reservar y mover con una tarea o un elemento como destino; verificar con tests de ambos, sin elemento elegido, error del servidor y los actuales en verde
- [ ] 2.3 Coincidencias que ignoran los ratos del propio ámbito (D7); verificar con tests de elemento, ancestro y otro ámbito, al abrir y al confirmar
- [ ] 2.4 «Tiempo reservado» en la página de elemento y aviso al borrar; verificar con tests de archivado, sin calendario y lectura fallida
- [ ] 2.5 Dedicado frente a reservado en la página de elemento; verificar con tests de sin reservar, sin dedicar y desconocido
- [ ] 2.6 «Calendario»: reservar, distinguir los ratos, su panel y arrastrarlos; verificar con tests del panel de cada tipo, de un elemento archivado y de soltar con fallo
- [ ] 2.7 Empezar un pomodoro desde un rato de un elemento; verificar con tests de elemento puesto, sin tarea y archivado
- [ ] 2.8 Ratos en «Planificar» y sus coincidencias; verificar con tests de tarea dentro, tarea de otro ámbito y rato sin tareas
- [ ] 2.9 Revisar a 375px, en escritorio, con teclado, con lector de pantalla y en los dos temas, y `npm run build` y tests en verde

## Workflow follow-up

- Desplegar el back antes que el front.
- Al archivar, ampliar el propósito de la spec `bloques-de-tiempo`.
