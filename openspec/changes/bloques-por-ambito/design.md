## Context

Un bloque de tiempo no tiene tabla: es un evento del calendario del usuario, reconocido por su `UID` (`synap-task-<tarea>-<reserva>`). `TimeBlockCalendar` es el único camino de escritura y solo usa la tarea para el `UID`, el título y el límite de 20. `DayPlanner.Place` coloca duraciones entre ratos ocupados, iguales para todas, y `PlanClock.Busy` cuenta cualquier evento con hora.

## Goals / Non-Goals

**Goals:**
- Reutilizar la escritura, los conflictos y los fallos de los bloques de tarea sin duplicarlos.
- Que el plan siga siendo determinista y sin IA.

**Non-Goals:**
- Guardar estos ratos en la base de datos de Synap.
- Cambiar los bloques de tarea que ya existen.

## Decisions

### D1. El vínculo va en el `UID`, con su propio prefijo

`synap-area-<elemento>-<reserva>`. Un evento es bloque de tarea, bloque de elemento o evento normal. El vínculo solo vale si el elemento es del usuario. Así sobrevive a mover el evento fuera y a reconectar la cuenta, como el de tarea.

- *Descartado:* una tabla de ratos. Habría dos fuentes de verdad en cuanto el usuario mueva el evento en su móvil.
- *Descartado:* una tarea oculta por ámbito. Ensuciaría listas, contadores y progreso.

### D2. Una sola escritura para los dos tipos

`NewTimeBlock` lleva el prefijo del dueño ya formado en lugar de la tarea. `ListByTaskAsync` pasa a buscar por ese prefijo, y `GetBlockAsync` acepta también un bloque cuyo elemento es del usuario. Mover y quitar no cambian de ruta: `PUT` y `DELETE /api/calendar/blocks/{eventId}`.

Rutas nuevas:
- `GET /api/areas/{id}/blocks`: los del propio elemento, no los de sus descendientes.
- `POST /api/areas/{id}/blocks`, con el mismo cuerpo que en una tarea.

### D3. Qué ve la web en un evento

El bloque de un evento lleva `taskId` o `areaId`, nunca los dos. Los de elemento añaden si admite empezar un pomodoro, que es que no esté archivado. Los eventos del plan llevan el elemento al que están reservados. Una web antigua frente a un back nuevo no debe recibir un bloque sin tarea que no sabe abrir: el de elemento viaja en un campo aparte, `areaBlock`, y ella lo ve como un evento normal.

### D4. Colocar dentro del rato

Los ratos reservados a un elemento salen de la lista de ocupados común. Para cada candidata, en el orden de siempre:

1. **Propios:** los del elemento de la tarea o de uno de sus ancestros.
2. **Ajenos:** el resto, que se suman a los ocupados.
3. Se busca el primer hueco que quede entero dentro de los propios.
4. Si no cabe, se busca en todo el horario, con los propios como libres.

Lo demás ocupa igual en los dos pasos: eventos, hábitos, pausa, pomodoro en marcha y tareas ya colocadas. Dos ratos propios seguidos cuentan como uno, porque se buscan huecos en su unión. `DayPlanner` recibe por cada duración sus ratos preferidos y sus ocupados, y sigue sin conocer tareas ni ámbitos.

El paso 4 permite que una tarea empiece en un rato propio y acabe fuera. Es mejor que dejarla sin colocar, y el tiempo sigue siendo de su ámbito.

- *Descartado:* colocar primero todas las tareas de los ratos y después el resto. Rompe el orden por urgencia entre tareas del mismo rato y el hueco común.
- *Descartado:* permitir los ratos fuera del horario. El usuario pide un horario, también al asistente, y espera que se respete.

Un rato de un elemento ajeno, archivado o borrado no es propio de ninguna candidata, así que ocupa tiempo sin ninguna regla especial.

### D5. Primer hueco

`GET` del primer hueco acepta el elemento de la tarea. Sus ratos propios no cuentan como ocupados, pero no se prefieren: el usuario pide el primero. Al reservar o mover un rato de un elemento no se envía, y todos ocupan.

### D6. Tiempo reservado de la semana

Los totales de un elemento añaden los segundos reservados esta semana. Salen de los eventos de la copia entre el lunes y el domingo de la zona del usuario: los bloques del elemento o de un descendiente, y los de sus tareas. Se suma la **unión** de los ratos, recortada a la semana, porque aceptar un plan crea bloques de tarea dentro del rato del ámbito. Sin calendario conectado, el campo es nulo.

### D7. Un diálogo de reservar

`TimeBlockDialogComponent` pasa a recibir un destino, tarea o elemento. Desde «Calendario» se abre sin destino y muestra antes el selector de elemento. La coincidencia ignora los ratos del elemento de la tarea y de sus ancestros, que la web conoce por el árbol ya cargado. «Planificar» usa la misma función.

## Risks / Trade-offs

- [En el calendario externo se ven dos eventos a la vez: el rato y la tarea de dentro] → es lo que el usuario acepta al reservar las dos cosas; la web no lo señala como coincidencia.
- [Un rato puede quedar vacío porque sus tareas no son candidatas] → la página del plan lo muestra sin tareas. Ampliar las candidatas es otra decisión.
- [Archivar o renombrar el elemento no cambia sus eventos] → igual que con las tareas.
- [El plan hace dos búsquedas por tarea] → son decenas de tareas y ratos en memoria.

## Migration Plan

Sin migración de datos. Primero el back y después el front, que trata como vacíos los campos que falten. Al volver atrás, los ratos reservados quedan en el calendario como eventos normales.

Al archivar hay que ampliar a mano el propósito de la spec `bloques-de-tiempo`, que solo habla de tareas.
