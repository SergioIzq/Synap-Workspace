## Context

`Habit` guarda sus días en una máscara y sus marcas en `habit_checks`. El plan del día y la búsqueda del primer hueco comparten `PlanClock.Busy`, que solo conoce los eventos de la copia del calendario y la pausa. «Calendario» pinta dos fuentes, eventos y tareas, y la segunda se pide aparte por rango de fechas.

## Goals / Non-Goals

**Goals:**
- Un único punto que decide qué ocupa tiempo.
- Horas de reloj de principio a fin: las 18:00 siguen siendo las 18:00 tras un cambio de hora.

**Non-Goals:**
- Guardar una fila por día programado: las apariciones se calculan, como los fallos.

## Decisions

### D1. Dos columnas opcionales en `habits`

`start_time` (`time`) y `duration_minutes` (`int`), nulas las dos o ninguna. El dominio valida de 15 minutos a 12 horas, como un bloque de tiempo, y que termine el mismo día.

- *Terminar el mismo día:* evita repartir un hábito entre dos fechas en marcas, rachas y calendario.
- *Sin historial de horas:* al cambiar la hora, los días pasados se ven con la nueva. Guardar versiones no aporta nada a la constancia, que es lo que mide un hábito.

### D2. La API da hora local, no instantes UTC

`HabitDto`, `TodayHabitDto` y las apariciones llevan `startTime` («HH:mm») y `durationMinutes`. La web compone la fecha con el día. El servidor solo convierte a UTC para planificar, con `PlanClock.At` y la zona de la petición.

- *Descartado:* devolver UTC. Un hábito no es un instante, y obligaría a fijar la zona en cada consulta.

### D3. `GET /api/habits/occurrences?from=&to=`

Devuelve, por hábito activo y día: `habitId`, `name`, `icon`, `color`, `day`, `startTime`, `durationMinutes`, `done` y `canMark`. Máximo 62 días, como tareas y eventos.

- Incluye los días programados desde la creación y los cumplidos aunque ya no estén programados, igual que la cuadrícula.
- `canMark` sale de la regla de dominio que ya usa el marcado, así que la web no la repite.
- *Descartado:* ampliar `checks` de `GET /api/habits`. Son 8 semanas fijas y el calendario puede ir más atrás.

### D4. Los hábitos entran en `PlanClock.Busy`

Recibe además los hábitos y añade un `BusyTime` por cada uno activo, con hora, programado ese día y sin cumplir. Los dos consumidores, plan y primer hueco, quedan cubiertos, y con ellos el plan que propone el asistente.

- *Cumplido deja de ocupar:* quien fue al gimnasio por la mañana recupera las 18:00.
- Cuentan aunque se planifique un solo ámbito, como los eventos.
- `DayPlanView` gana `Habits` con los que ocupan ese día, para pintarlos y avisar de coincidencias.
- La búsqueda del hueco lee los hábitos una vez y no por semana.

### D5. Tercera fuente en «Calendario»

`CalendarStore` carga las apariciones junto a eventos y tareas; si falla, conserva las últimas. Un hábito con hora es un elemento con franja, no editable; uno sin hora, de todo el día y solo con el interruptor encendido. Al pulsarlo se abre el panel del evento con el estado y la acción de marcar.

- *El interruptor es solo para los que no tienen hora:* un hábito diario sin hora añade siete elementos por semana que no ocupan sitio real.
- Con un ámbito elegido no se muestran, como en «Hoy».

### D6. Línea de tiempo de «Hoy»

`buildDayThread` recibe los hábitos con hora como un tipo más. «Hecho» significa cumplido, no que haya pasado su hora. Se marcan en la sección «Hábitos», que sigue mostrándolos todos y ahora dice su hora.

### D7. Coincidencias al reservar

El diálogo añade a los eventos del rato las apariciones con hora y sin cumplir de ese día. Si esa consulta falla, sigue solo con los eventos.

## Risks / Trade-offs

- [Una PWA con la versión anterior edita un hábito con hora y el `PUT` la borra] → la app se actualiza sola al volver a abrirse, y basta con poner la hora otra vez.
- [El día de hoy sale de la zona guardada del usuario y el calendario usa la del navegador] → es lo que ya hacen el marcado y «Hoy»; `canMark` lo decide el servidor.
- [Se lee el historial entero de marcas para planificar] → aceptable con 50 hábitos por usuario, igual que en «Hoy».
- [Con más de 20 hábitos en un día, «Hoy» no envía todos] → límite actual de cada sección; el resto se ve en «Hábitos».

## Migration Plan

Migración con dos columnas nulas, sin tocar datos. Primero se despliega el back y después el front. Para volver atrás basta con desplegar la versión anterior: las columnas se ignoran.
