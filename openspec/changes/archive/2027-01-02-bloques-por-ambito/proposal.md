Seguimiento: SergioIzq/Synap-Workspace#153

## Why

Hoy solo se puede reservar tiempo para una tarea concreta. Quien quiere guardar la tarde del martes para «Universidad», sin saber aún qué hará, tiene que crear el evento fuera de Synap, y entonces «Planificar» lo trata como tiempo ocupado y no coloca ahí ninguna tarea de «Universidad».

## What Changes

- **[BACK]** **Reservar un rato para un elemento** del árbol de ámbitos, sin tarea, con las mismas reglas que un bloque de tarea. Se mueve y se quita igual.
- **[BACK]** «Planificar» **coloca las tareas de ese elemento dentro de sus ratos**, antes que en otros huecos. Para las demás tareas, el rato está ocupado.
- **[BACK]** La búsqueda del primer hueco para una tarea no cuenta como ocupados los ratos de su ámbito.
- **[BACK]** Tiempo reservado esta semana a un elemento con sus descendientes.
- **[FRONT]** Reservar desde la página del elemento y desde «Calendario», y ver esos ratos en ambas y en «Planificar».
- **[FRONT]** Empezar un pomodoro desde un rato reservado, con el elemento puesto.
- **[FRONT]** Lo dedicado esta semana frente a lo reservado, en la página del elemento.

## Scope

- Cualquier elemento no archivado, sea un ámbito raíz o no. Sus ratos valen para sus tareas y las de sus descendientes.
- «Planificar», «Calendario», la página del elemento y el diálogo de reservar o mover.

## Non-goals

- Cambiar qué tareas entran en el plan: una sin fecha límite y «por hacer» sigue fuera, aunque su ámbito tenga un rato reservado.
- Colocar tareas fuera del horario o en la pausa de «Planificar», aunque haya un rato reservado ahí.
- Crear ratos que se repiten desde Synap. Si el usuario los repite en su aplicación de calendario, funcionan en cada repetición.
- Partir una tarea entre varios ratos.
- Proponer ratos por ámbito de forma automática, o fijar objetivos de horas.
- Reservar desde el asistente o Telegram.
- Cambiar el filtro por ámbito de «Hoy», que sigue dependiendo del calendario.

## Capabilities

### New Capabilities

Ninguna.

### Modified Capabilities

- `bloques-de-tiempo`: bloques ligados a un elemento, y qué cuenta como coincidencia.
- `planificacion-del-dia`: los ratos reservados como sitio para las tareas de su elemento, en el plan y en el primer hueco.
- `ambitos`: tiempo reservado en la página de elemento.
- `sesiones-pomodoro`: empezar desde un rato reservado a un elemento.

## Impact

- Repos afectados: `back` y `front`.
- **back:** reconocer otro tipo de bloque, dos rutas nuevas y cambios en el plan, el primer hueco y los totales. Sin migración.
- **front:** diálogo de reservar, «Calendario», «Planificar» y página de elemento.
- El asistente usa el mismo plan, así que también aprovecha los ratos.
- El back se despliega antes que el front. Sin dependencias nuevas.
