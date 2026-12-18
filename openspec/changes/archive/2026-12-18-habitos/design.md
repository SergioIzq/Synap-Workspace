## Context

«Hoy» (`GetTodayQueryHandler`, `TodayView`) ya resuelve el día local del usuario con su zona horaria y reúne secciones de distintas fuentes; la web pinta cada sección y actualiza tras una acción rápida sin recargar. Las tareas recurrentes generan una tarea nueva por repetición y no sirven para medir constancia. No existe ningún concepto de hábito.

## Goals / Non-Goals

**Goals:**
- Un modelo mínimo: hábito y días cumplidos, sin generar filas por día programado.
- Estadísticas calculadas al leer, sin columnas derivadas que mantener.
- Reutilizar la resolución del día local que ya usa «Hoy».

**Non-Goals:**
- Recordatorios, briefing, Telegram y asistente (ver proposal).
- Objetivos numéricos y frecuencias sin días fijos.

## Decisions

### D1. Dos tablas: `habits` y `habit_checks`

`habits`: `id`, `user_id`, `name`, `icon` y `color` opcionales, `days_of_week` (máscara de 7 bits; 127 = diario), `created_on` (día local de creación, `DateOnly`), `archived_at` nullable. `habit_checks`: `habit_id`, `day` (`DateOnly`), clave primaria compuesta y borrado en cascada con el hábito.

- *Diario como máscara completa:* una sola representación de la frecuencia; «diario» es la máscara 127 y la API lo expone como `frequency: daily | weekdays` + `days` para que la web no conozca la máscara.
- *`created_on` como día local:* las reglas «no anterior a su creación» y «desde su creación» se comparan con días locales, no con instantes UTC.
- *Alternativa descartada:* una fila por día programado con estado. Obliga a generarlas con un proceso y a reescribirlas al cambiar la frecuencia; los fallos se deducen de la frecuencia y la ausencia de marca.
- Cambiar la frecuencia no toca `habit_checks` (la spec conserva los días marcados); un día marcado que deja de estar programado no cuenta en rachas ni porcentaje.

### D2. Estadísticas puras en dominio

Una función pura `HabitStats.Compute(daysOfWeek, createdOn, checks, today)` devuelve racha actual, mejor racha y porcentaje de 30 días, recorriendo días programados hacia atrás desde ayer (hoy cuenta solo si está marcado). Se prueba con casos tabulados sin base de datos.

- La consulta carga los checks de cada hábito activo de una vez (`WHERE habit_id = ANY(...)`). La mejor racha necesita todo el historial: `ponytail:` se lee entero; con años de datos por hábito, guardar la mejor racha al marcar.

### D3. API

- `GET /api/habits` → hábitos activos con `{ id, name, icon, color, frequency, days, scheduledToday, doneToday, currentStreak, bestStreak, completionRate (int?), checks: [día] de las últimas 8 semanas }`.
- `GET /api/habits/archived` → los archivados, misma forma.
- `POST /api/habits`, `PUT /api/habits/{id}`, `DELETE /api/habits/{id}`.
- `POST /api/habits/{id}/archive` y `/restore`.
- `PUT /api/habits/{id}/checks/{day}` marca y `DELETE /api/habits/{id}/checks/{day}` desmarca; ambas idempotentes y devuelven el hábito con sus estadísticas para que la web actualice sin otra lectura.
- Errores de validación en español (`HabitErrors`); ajeno o inexistente → 404.

### D4. Sección de hábitos en «Hoy»

`TodayView` gana `Habits: TodaySection<TodayHabitDto>` con `{ id, name, icon, color, doneToday, currentStreak }`, solo los programados hoy y vacía con filtro de ámbito. Marcar desde «Hoy» usa los mismos endpoints de D3.

### D5. Web

- `HabitService` y `HabitsStore` (signals, como el resto) con actualización optimista: el store sustituye el hábito con la respuesta del marcado.
- Página `/app/habitos`: tarjetas con racha, mejor racha, porcentaje y una cuadrícula de 8 semanas (lunes a domingo, CSS grid); los días que la API admite (hoy y 7 anteriores, programados) son botones; los demás, solo lectura. Alta y edición en un diálogo con nombre, icono, color y días (botones de lunes a domingo, con atajo «Todos los días»).
- En «Hoy», la sección «Hábitos» tras «vencen hoy», con un check por hábito.
- Navegación: «Hábitos» en la barra lateral, tras «Ámbitos», y en «Más» en móvil.

### D6. Límites

50 hábitos activos por usuario y nombre de 100 caracteres, validados en el comando de creación y en restaurar.

## Risks / Trade-offs

- [Cambio de zona horaria del usuario] → los días marcados son días locales ya resueltos; cambiar de zona no los mueve, y el «hoy» se recalcula con la zona nueva.
- [Leer todo el historial para la mejor racha] → aceptable con el volumen de un uso personal; marcado con `ponytail:` (D2).
- [Marcar días pasados permite «hacer trampa»] → es una herramienta personal; la ventana de 7 días cubre los olvidos sin reescribir la historia.
