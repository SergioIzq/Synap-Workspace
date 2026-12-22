Seguimiento: SergioIzq/Synap-Workspace#74

## Why

Una tarea dice qué hay que hacer y para cuándo, pero no cuándo se va a hacer. Para reservar un rato, el usuario tiene que ir a su aplicación de calendario, crear el evento a mano y acordarse de moverlo allí. Synap ya enseña ese calendario, pero solo lo lee.

## What Changes

- **[BACK]** **Bloque de tiempo**: un evento con el título de la tarea, creado en el calendario CalDAV que elige el usuario y ligado a ella. Se puede mover y quitar.
- **[BACK]** Synap escribe por primera vez en el calendario del usuario, solo cuando él lo pide y solo sobre estos bloques. El resto de eventos sigue siendo intocable.
- **[FRONT]** Sección «Tiempo reservado» en el detalle de la tarea, para reservar, mover y quitar.
- **[FRONT]** En la vista «Calendario», un bloque se distingue de los demás eventos y su panel permite abrir la tarea, moverlo o quitarlo. También se mueve arrastrándolo y se alarga o acorta tirando de su borde.
- **[FRONT]** Configuración deja de decir que Synap nunca escribe en el calendario y explica qué escribe.

## Scope

- Crear, cambiar de hora y borrar bloques en el servidor CalDAV, y reflejarlos al momento en la copia.
- Conflictos con cambios hechos en otra aplicación, calendarios de solo lectura y servidor caído.
- Aviso, sin bloquear, cuando el rato elegido coincide con otro evento.

## Non-goals

- Crear, editar o borrar cualquier otro evento.
- Arrastrar tareas al calendario para reservar, o arrastrar cualquier otro evento.
- Bloques que se repiten, de todo el día o con aviso.
- Proponer huecos libres o planificar automáticamente.
- Reservar desde el asistente, Telegram o «Hoy».
- Cambiar el bloque cuando la tarea se completa, se renombra o se borra.
- Calendarios que no sean CalDAV.

## Capabilities

### New Capabilities

- `bloques-de-tiempo`: reservar tiempo para una tarea en un calendario del usuario, moverlo, quitarlo y verlo desde la tarea y desde la vista «Calendario».

### Modified Capabilities

- `calendar-integration`: las credenciales sirven también para escribir los bloques que pide el usuario; la sincronización sigue siendo de solo lectura.

## Impact

- Repos afectados: `back` y `front`.
- **back:** escritura en el cliente CalDAV (`PUT` y `DELETE`), comandos y consulta de bloques, y el dato del bloque en los eventos de la vista. Sin tablas ni migración.
- **front:** sección y diálogo en el detalle de tarea, panel del evento en «Calendario» y texto de Configuración.
- Dependencia nueva en `front`: `@fullcalendar/interaction`, de la misma versión que el resto de FullCalendar.
- Las conexiones existentes sirven sin volver a conectar, si la contraseña guardada permite escribir.
