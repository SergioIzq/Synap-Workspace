Seguimiento: SergioIzq/Synap-Workspace#70

## Why

Synap organiza tareas con fecha y notas, pero no lo que se repite sin fin y se mide por constancia: hacer ejercicio, leer, meditar. Las tareas recurrentes no sirven para eso: cada repetición es una tarea nueva, no hay racha ni porcentaje, y saltarse un día deja una tarea vencida en vez de una racha rota. El usuario necesita marcar cada día si lo cumplió y ver cómo lo lleva, desde la misma página de inicio donde ya planifica el día.

## What Changes

- **[BACK]** **Hábitos** por usuario: nombre, icono y color opcionales, y una frecuencia diaria o por días concretos de la semana. Se crean, editan, archivan (conservando el historial) y borran.
- **[BACK]** **Marcar el día**: el usuario marca o desmarca un hábito como cumplido en un día programado, hoy o en los 7 días anteriores, según su zona horaria. Nunca en el futuro.
- **[BACK]** **Estadísticas** de cada hábito: racha actual, mejor racha y porcentaje de cumplimiento de los últimos 30 días, contando solo los días programados desde que se creó.
- **[BACK]** La consulta «Hoy» gana una sección con los hábitos programados para hoy, cada uno marcado o no y con su racha.
- **[FRONT]** Página «Hábitos» en `/app/habitos`: lista con racha, porcentaje y las últimas semanas en una cuadrícula que permite marcar días pasados; alta, edición, archivo y borrado.
- **[FRONT]** La página «Hoy» muestra la sección «Hábitos» con un control para marcar cada uno sin salir de ella.

## Scope

- Entidades de hábito y de día cumplido, con migración.
- API de hábitos, marcado y estadísticas, y sección de hábitos en «Hoy».
- Página «Hábitos», entrada en la navegación y sección en «Hoy».

## Non-goals

- Recordatorios o avisos por Telegram de hábitos, y su aparición en el briefing.
- Hábitos con objetivo numérico (vasos de agua, minutos) o varias veces al día.
- Frecuencias como «3 veces por semana» sin días fijos, o cada N días.
- Hábitos ligados a ámbitos o elementos, y filtrar los hábitos por ámbito en «Hoy».
- Marcar desde el bot de Telegram o el asistente.

## Capabilities

### New Capabilities

- `habitos`: qué es un hábito y su frecuencia, marcar y desmarcar días, estadísticas (rachas y porcentaje), archivo y borrado, y la página «Hábitos».

### Modified Capabilities

- `vista-hoy`: la consulta «Hoy» incluye los hábitos programados para hoy y la página los muestra con un control para marcarlos.

## Impact

- Repos afectados: `back` y `front`.
- **back:** dominio `Habits` (hábito y día cumplido), configuración EF Core y migración; comandos y consultas de hábitos con su controlador; `GetTodayQueryHandler` y `TodayView` ganan la sección de hábitos.
- **front:** servicio, modelos y store de hábitos, página `/app/habitos` con su entrada en la navegación, y sección en la página «Hoy».
- Sin dependencias nuevas.
