Seguimiento: SergioIzq/Synap-Workspace#147

## Why

Synap sabe qué piensa hacer el usuario, pero no a qué dedica el tiempo de verdad: una tarea de dos horas con 50 minutos hechos se vuelve a planificar entera. Un pomodoro ligado a un ámbito y, si se quiere, a una tarea registra ese tiempo mientras ayuda a concentrarse.

## What Changes

- **[BACK]** **Sesiones de pomodoro**: empezar, pausar, seguir, terminar y descartar, con elemento obligatorio y tarea opcional. Solo una en marcha por usuario.
- **[BACK]** **Tiempo dedicado** a una tarea y a un elemento con sus descendientes.
- **[BACK]** «Planificar» **descuenta lo ya hecho** de la duración estimada y no coloca nada sobre el pomodoro en marcha.
- **[BACK]** Un elemento con sesiones no se borra: se archiva.
- **[FRONT]** **Temporizador** visible en toda la web, con descansos y aviso al terminar. Se empieza desde «Hoy», desde una tarea o desde un bloque reservado.
- **[FRONT]** Las sesiones hechas aparecen en la línea de tiempo de **«Hoy»**, distintas de lo planificado.
- **[FRONT]** Tiempo dedicado en el detalle de la tarea y en la página del elemento.

## Scope

- Ciclo de 25 minutos, con descanso de 5 y uno de 15 cada 4 pomodoros, configurable y recordado en el dispositivo.
- Las páginas «Hoy», «Planificar», «Calendario» (empezar desde un bloque), tarea y elemento.

## Non-goals

- Reservar ratos futuros para un ámbito sin tarea: irá en el change `bloques-por-ambito`.
- Escribir las sesiones en el calendario externo del usuario.
- Avisos con la web cerrada, por Telegram o push.
- Registrar o corregir sesiones a mano; solo se pueden descartar.
- Estadísticas, rachas u objetivos de tiempo.
- Cambiar la duración que propone «Reservar tiempo».
- Acciones del asistente, briefing y revisión semanal.

## Capabilities

### New Capabilities

- `sesiones-pomodoro`: el ciclo de vida de un pomodoro, su temporizador y el tiempo dedicado que resulta.

### Modified Capabilities

- `vista-hoy`: sesiones del día en la consulta, con filtro por ámbito, y en la línea de tiempo.
- `planificacion-del-dia`: descuento del tiempo hecho y pomodoro en marcha como tiempo ocupado.
- `ambitos`: un elemento con sesiones no puede borrarse, y su página muestra el tiempo dedicado.
- `tareas`: tiempo dedicado en el detalle y qué pasa con las sesiones al mover o borrar la tarea.

## Impact

- Repos afectados: `back` y `front`.
- **back:** tabla `focus_sessions` con su migración, una API nueva y cambios en «Hoy», plan, primer hueco y borrado de elementos.
- **front:** temporizador en el armazón de la web y cambios en las páginas citadas.
- El back se despliega antes que el front. Sin dependencias nuevas.
- **Orden:** se implementa y archiva después de `habitos-con-hora`, que modifica los mismos requisitos de `vista-hoy` y `planificacion-del-dia`. Estos deltas parten de los suyos.
