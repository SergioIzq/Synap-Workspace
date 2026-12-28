Seguimiento: SergioIzq/Synap-Workspace#141

## Why

Los hábitos solo se ven en su página y en «Hoy». Como no tienen hora, no aparecen en «Calendario» y Synap propone tareas justo cuando el usuario va al gimnasio.

## What Changes

- **[BACK]** Un hábito puede tener **hora y duración**, opcionales y siempre juntas.
- **[BACK]** **Consulta de hábitos por fechas**, con si cada día está cumplido y si se puede marcar.
- **[BACK]** Un hábito con hora y sin cumplir **ocupa tiempo** en «Planificar» y al buscar el primer hueco para una tarea.
- **[FRONT]** Hora y duración en el diálogo del hábito y en su tarjeta.
- **[FRONT]** **«Calendario»** muestra los hábitos con hora en su franja y permite marcarlos. «Mostrar hábitos sin hora», apagado al principio, añade los demás como de todo el día.
- **[FRONT]** La línea de tiempo de **«Hoy»** incluye los hábitos con hora.
- **[FRONT]** «Planificar» los muestra, y «Reservar tiempo» avisa si una tarea coincide con uno.

## Scope

- Una sola hora por hábito, igual todos sus días.
- Las páginas «Hábitos», «Hoy», «Calendario» y «Planificar», y el diálogo de reservar o mover un bloque.

## Non-goals

- Escribir hábitos en el calendario externo del usuario.
- Horas distintas según el día, o cambiar la hora de un solo día.
- Arrastrar hábitos en «Calendario».
- Recordar la hora que tenía un hábito antes de cambiarla.
- Mostrar «Calendario» sin un calendario conectado.
- Avisos por Telegram, briefing, revisión semanal y acciones del asistente.
- Ligar hábitos a ámbitos u objetivos.

## Capabilities

### New Capabilities

Ninguna.

### Modified Capabilities

- `habitos`: hora y duración, y consulta por fechas.
- `vista-hoy`: hábitos con hora en la línea de tiempo.
- `planificacion-del-dia`: los hábitos con hora ocupan tiempo y se ven en el plan.
- `bloques-de-tiempo`: los hábitos cuentan como coincidencia al reservar.
- `calendar-integration`: hábitos en la vista «Calendario».

## Impact

- Repos afectados: `back` y `front`.
- **back:** dos columnas opcionales en `habits` con su migración, una consulta nueva y cambios en las de «Hoy», plan y primer hueco.
- **front:** diálogo y tarjeta de hábitos, «Hoy», «Calendario», «Planificar» y el diálogo de reserva.
- El back se despliega antes que el front. Conviene aplicarlo después de `tarjeta-de-habitos`, que rehace la tarjeta. Sin dependencias nuevas.
