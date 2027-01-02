## Context

Los bloques de tiempo viven en el calendario externo y exigen una tarea, así que no sirven para registrar lo hecho (ver proposal.md, «Why»). El plan y el primer hueco comparten `PlanClock.Busy`, y `GetDayPlanQueryHandler.Minutes` decide cuánto dura cada tarea. «Hoy» monta su línea en `buildDayThread`, que `habitos-con-hora` ya amplió con un tercer tipo. El único trabajo periódico del servidor pasa cada minuto y es para recordatorios.

## Goals / Non-Goals

**Goals:**
- Que un pomodoro termine a su hora sin depender de ninguna web abierta ni de un trabajo en segundo plano.
- Un solo cálculo de «tiempo dedicado» para tarea, elemento, «Hoy» y plan.

**Non-Goals:**
- Sincronización en vivo entre dispositivos: se refresca al volver a la pestaña.
- Historial de pausas.

## Decisions

### D1. Tabla `focus_sessions`, una fila por pomodoro

| Columna | Contenido |
|---|---|
| `id` | Lo elige el cliente, para que repetir la petición no duplique |
| `user_id` | FK con borrado en cascada |
| `area_id` | Obligatoria, FK con borrado en cascada (ver D5) |
| `task_id` | Opcional, FK que pasa a nulo al borrar la tarea |
| `started_at`, `ends_at` | Instantes UTC; `ends_at` es el final previsto o el real |
| `planned_minutes` | Duración pedida |
| `paused_at` | Solo en pausa |
| `worked_seconds` | Lo que valdrá la sesión si llega a `ends_at` |

Índices por `(user_id, started_at)`, `task_id` y `area_id`. El elemento se copia al empezar: mover la tarea no reescribe el pasado.

- *Descartado:* una fila por serie con varios pomodoros. Impide cambiar de tarea entre uno y otro, y obliga a una tabla hija para la línea de tiempo.
- *Descartado:* guardarlo como eventos del calendario. Ver Context.

### D2. El final se calcula, no se ejecuta

Cada acción deja escrita la fila como si nadie volviera a tocarla:

| Acción | `ends_at` | `worked_seconds` | `paused_at` |
|---|---|---|---|
| Empezar | inicio + duración | duración entera | nulo |
| Pausar | ahora | lo trabajado | ahora |
| Seguir | ahora + lo que falta | duración entera | nulo |
| Terminar | ahora | lo trabajado | nulo |

Con eso, el estado es una función pura de la fila y la hora:
- **En marcha:** sin pausa y `ends_at` futuro.
- **En pausa:** `paused_at` hace 30 minutos o menos.
- **Terminada:** lo demás. Cuenta si `worked_seconds` es al menos 300, y es completa si iguala la duración.

Cumplir la hora, cerrar la web u olvidar una pausa no necesitan ninguna escritura. Terminar con menos de 5 minutos borra la fila. Una pausa olvidada con menos de 5 minutos deja una fila que ninguna consulta cuenta.

- *Descartado:* un trabajo que cierre sesiones. Añade retraso y un estado intermedio que todas las consultas tendrían que tratar.
- *Descartado:* cerrar al leer. Haría que las consultas escribieran.

La regla vive en `FocusSession`, y su filtro equivalente para SQL, en un único sitio junto al repositorio, con tests que comparan ambos.

### D3. Un solo pomodoro a la vez, con bloqueo

Empezar abre una transacción, toma un `pg_advisory_xact_lock` propio del usuario, comprueba que no hay otro en marcha o en pausa e inserta. Un índice único parcial no sirve, porque «en marcha» depende de la hora actual. Si ya hay uno, responde conflicto; si es el mismo `id`, devuelve el existente. Un `id` de otro usuario se responde como conflicto genérico, sin revelar nada.

### D4. API

- `POST /api/focus-sessions` con `id`, `areaId` o `taskId`, y `minutes`. Si llegan los dos, manda la tarea.
- `GET /api/focus-sessions/current`
- `POST /api/focus-sessions/{id}/pause`, `/resume` y `/finish`
- `DELETE /api/focus-sessions/{id}`
- `GET /api/focus-sessions/totals?taskId=` o `?areaId=`, con la zona horaria del navegador

El pomodoro en marcha viaja con `remainingSeconds`, no solo con `ends_at`: la web calcula el final con su propio reloj, y un reloj mal puesto no desplaza la cuenta. Los totales van aparte para que un fallo suyo no afecte a la tarea ni al elemento.

### D5. Borrar un elemento

`HasContentAsync` cuenta también las sesiones que valen y la que esté en marcha o en pausa. La cascada de `area_id` solo llega a borrar filas que ninguna consulta cuenta.

### D6. «Hoy» y plan

- `TodayView` gana una sección `Sessions`: las terminadas que se solapan con el día local. El filtro por ámbito usa el mismo recorrido de descendientes que las tareas.
- `ListForPlanAsync` devuelve además los segundos dedicados de cada candidata. `Minutes` resta, redondea al cuarto de hora y aplica el mínimo. La que está en marcha o en pausa suma su duración entera.
- `PlanClock.Busy` recibe el rato ocupado por el pomodoro en curso: desde ahora hasta que se agote lo que le queda, también si está en pausa. Cubre plan y primer hueco.

### D7. `FocusStore` en el armazón de la web

Un almacén de señales raíz guarda el pomodoro en curso y el instante final local. Un intervalo de un segundo solo repinta: el tiempo se deriva del final, así que una pestaña frenada o un equipo suspendido no lo desvían. Se vuelve a pedir `current` al arrancar y al hacerse visible la pestaña.

El aviso suena solo si la web vio llegar el final, con un margen de un minuto; si no, refresca sin sonar. Reutiliza `CompletionSoundService` y `haptic`. El contexto de audio se prepara al pulsar «Empezar», porque el navegador exige un gesto.

El descanso y la serie son solo del dispositivo, en `localStorage`, como el horario de «Planificar».

### D8. Agrupar en la línea de tiempo

`buildDayThread` recibe las sesiones como un tipo más y une las consecutivas con la misma tarea y el mismo elemento separadas por 30 minutos o menos. El tiempo que muestra es la suma de lo dedicado, no el ancho de la barra, que incluye pausas y descansos.

## Risks / Trade-offs

- [Dejar correr un pomodoro sin trabajar cuenta entero] → el tope es su duración, y la sesión se puede descartar.
- [Con el móvil bloqueado no suena al terminar] → límite conocido y dicho en la interfaz; la sesión se guarda igual. Un aviso por Telegram sería otro change.
- [Dos pestañas abiertas suenan a la vez] → se acepta.
- [La regla de estado existe en dominio y en SQL] → un único filtro compartido y tests que comparan los dos.
- [La estimación de una tarea casi agotada deja solo 15 minutos] → es el mínimo de un bloque, y el usuario puede alargarla en el plan.
- [Choque con `habitos-con-hora`] → no empezar hasta que esté archivado. Si cambian sus deltas, hay que revisar los de «Línea de tiempo del día» y «Cómo se colocan las tareas», que parten de ellos.

## Migration Plan

Una tabla nueva, sin tocar datos. Primero se despliega el back y después el front, que trata como vacíos los campos que falten. Para volver atrás basta con desplegar la versión anterior: la tabla se ignora, salvo que borrar un elemento borraría también sus sesiones.
