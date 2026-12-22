## 1. Backend (back)

- [x] 1.1 Dominio: reglas de un bloque (duración, futuro, 365 días, 20 próximos) y formato del `UID` con su lectura, con tests, incluido un `UID` ajeno o mal formado
- [x] 1.2 Armado del `.ics`: crear y cambiar de hora conservando el resto del evento, y detectar los que se repiten o duran todo el día, con tests
- [x] 1.3 Cliente CalDAV: `PUT` y `DELETE` condicionados con su propio resultado, con tests de `201`, `204`, `401`, `403`, `404`, `412`, `5xx`, tiempo agotado y redirección a otro host
- [x] 1.4 Servicio de escritura: candado con reintento, relectura tras escribir, actualización de la copia y sincronización si el resultado es dudoso, con tests
- [x] 1.5 Comandos de reservar, mover y quitar, y consulta de los bloques de una tarea, con tests de propiedad, tarea hecha, elemento archivado y reserva repetida
- [x] 1.6 Dato del bloque en los eventos de la vista, sin cambios para el asistente, el briefing ni «Hoy», con tests
- [x] 1.7 Endpoints, tests de integración (alta, cambio, borrado, evento que no es un bloque, aislamiento entre usuarios) y test de que los registros no llevan títulos

## 2. Frontend (front)

- [x] 2.1 Modelos y servicio de bloques, y cálculo de la hora propuesta, la duración y el calendario preseleccionado, con tests
- [x] 2.2 Diálogo de reservar y mover, con aviso de coincidencia y error que conserva lo elegido, con tests
- [x] 2.3 Sección «Tiempo reservado» en el detalle de la tarea y aviso al borrar una tarea con bloques próximos, con tests
- [x] 2.4 Vista «Calendario»: aspecto de los bloques y acciones en el panel del evento, con tests
- [x] 2.5 Arrastrar y cambiar la duración de un bloque en «Calendario», con vuelta atrás si falla y sin afectar a los demás eventos, con tests
- [x] 2.6 Texto de Configuración sobre lo que Synap escribe
- [x] 2.7 Revisión a 375px, en escritorio y con teclado, y `npm run build` en verde

## 3. Comprobación con un calendario real (back)

- [ ] 3.1 Reservar, mover y quitar un bloque contra un servidor CalDAV real en un calendario de pruebas, y comprobar que los demás eventos no cambian
