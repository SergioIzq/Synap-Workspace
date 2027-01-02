## 1. Backend (back)

- [ ] 1.1 `FocusSession` con sus reglas de empezar, pausar, seguir y terminar y su estado según la hora; verificar con tests unitarios de cada fila de la tabla de D2, pausa olvidada, menos de 5 minutos y duración fuera de rango
- [ ] 1.2 Tabla `focus_sessions`, migración y repositorio con el filtro de estado en SQL; verificar con un test de integración que compara el filtro con el dominio en cada estado
- [ ] 1.3 Empezar con bloqueo por usuario e identificador repetible, y consultar el que está en marcha; verificar con tests de integración de dos peticiones a la vez, respuesta perdida, tarea hecha, elemento archivado y datos de otro usuario
- [ ] 1.4 Pausar, seguir, terminar y descartar en la API; verificar con un test por escenario de sus requisitos, incluida una sesión ajena
- [ ] 1.5 Totales de tarea y de elemento con descendientes; verificar con tests de archivados, interrumpidos, pomodoro en marcha, semana en la zona del usuario y elemento movido
- [ ] 1.6 Borrado de tarea, elemento y usuario según D1 y D5; verificar con tests de integración de los tres y de una tarea movida
- [ ] 1.7 Sesiones en la consulta «Hoy» con filtro por ámbito; verificar con tests de medianoche, límite de la sección, elemento archivado y ámbito padre
- [ ] 1.8 Descuento del tiempo hecho y pomodoro en curso como ocupado en el plan y en el primer hueco; verificar con un test por escenario y con los tests actuales del plan en verde
- [ ] 1.9 Comprobar el conjunto: `dotnet build Synap.slnx` y todos los tests, incluidos los de integración, en verde

## 2. Frontend (front)

- [ ] 2.1 Modelo y servicio de sesiones, y preferencias del ciclo; verificar con tests de valores fuera de rango, sin almacenamiento y de una API sin los campos nuevos
- [ ] 2.2 `FocusStore` con cuenta derivada del final, refresco al volver a la pestaña y conflicto con otro en marcha; verificar con tests de recarga, pestaña suspendida, pausa desde otro dispositivo y petición fallida
- [ ] 2.3 Diálogo de empezar con elemento, tarea opcional, duración y ajustes del ciclo; verificar con tests de cada origen, cambio de elemento y error del servidor
- [ ] 2.4 Temporizador en el armazón de la web y título de la pestaña; verificar con tests de sus acciones y de la confirmación al descartar
- [ ] 2.5 Aviso al terminar y descansos; verificar con tests de sonido desactivado, final con la web cerrada, descanso largo, serie reiniciada y marcar la tarea como hecha
- [ ] 2.6 Acción de empezar en «Hoy», en el detalle de la tarea y en el panel de un bloque en «Calendario»; verificar con tests de tarea hecha y de pomodoro ya en marcha
- [ ] 2.7 Sesiones agrupadas en la línea de «Hoy», con su detalle y descartar; verificar con tests de agrupación, solape con un bloque, día solo con sesiones y descarte de una del grupo
- [ ] 2.8 Tiempo dedicado en el detalle de la tarea y en la página de elemento; verificar con tests de estimación superada, sin tiempo y de totales que no responden
- [ ] 2.9 Tiempo ya hecho en «Planificar»; verificar con tests de tarea colocada, que no cabe y sin estimación
- [ ] 2.10 Revisar a 375px, en escritorio, con teclado, con lector de pantalla y en los dos temas, y `npm run build` y tests en verde

## Workflow follow-up

- No empezar hasta que `habitos-con-hora` esté archivado.
- Desplegar el back antes que el front.
