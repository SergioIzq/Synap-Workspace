## Context

Motivación en `proposal.md`. Las herramientas están en `AgentTools` y se ejecutan en `AssistantAgent` con los mismos casos de uso que la API. Las fechas llegan con las palabras del usuario y las resuelve Synap (`CalendarRangeWording`, `ReminderWording`), porque el modelo se equivoca calculándolas. `CreateTaskCommand` y `GetDayPlanQuery` ya existen y validan propiedad y datos.

## Goals / Non-Goals

**Goals:**
- Tres herramientas sobre lo que ya existe, sin reglas de negocio nuevas.
- El menor coste fijo posible por petición.

**Non-Goals:**
- Que el asistente gestione el ciclo de vida completo de una tarea.

## Decisions

### D1. Tres herramientas: `list_tasks`, `create_task` y `propose_plan`
- **`list_tasks`** — `range`, `area` y `query`, todos opcionales. Sin periodo, devuelve lo pendiente. Un periodo que incluye hoy trae también las vencidas, porque «¿qué tengo hoy?» las incluye en la web. Hasta 25 tareas con el total, vencidas primero y después por fecha y prioridad, con ruta del elemento, estado, duración y progreso de la checklist, y sin la descripción.
- **`create_task`** — `title` y `area` obligatorios; `due`, `priority`, `minutes` y `steps` opcionales.
- **`propose_plan`** — `day` (`today` o `tomorrow`), y `area`, `from` y `to` opcionales.

*Alternativa:* una sola herramienta con un parámetro de operación. Ahorra pocos tokens, y los modelos pequeños fallan más con esquemas condicionales.

### D2. El elemento se busca por nombre y, si hay dudas, se pregunta
`area` se compara con `AreaNames.Key` entre los ámbitos y elementos sin archivar del usuario. Con una coincidencia se usa; con varias, la herramienta devuelve sus rutas; con ninguna, los ámbitos que hay. En esos dos casos no se crea nada y el asistente pregunta.

Una tarea siempre pertenece a un elemento, así que sin decir cuál también pregunta. No se elige uno por defecto: una tarea en el sitio equivocado se pierde.

*Alternativa:* que el modelo pase identificadores. Obliga a otra petición para listarlos y puede inventarlos.

### D3. La fecha límite es un día, con las palabras del usuario
`due` se resuelve con `ReminderWording.ResolveDay`, el mismo que usan los recordatorios, y solo vale si da un único día. «Esta semana» o algo que no se entiende devuelve un error que pide el día, sin crear la tarea. Una hora en la petición no se pierde en silencio: las tareas no tienen hora, y el asistente lo dice y ofrece un recordatorio.

### D4. El plan usa el horario por defecto y se acepta en la web
El horario del usuario se guarda en su dispositivo, así que el back no lo conoce. `propose_plan` usa el de la página, de 9:00 a 19:00 con pausa de 14:00 a 15:00, salvo que el usuario diga otro. La respuesta dice el horario usado, las tareas con sus horas y las que no caben, y que no se ha reservado nada. El enlace abre «Planificar» en ese día y ámbito, donde se recalcula con el horario del dispositivo. La dirección lleva `dia` y `ambito`; si el plan es de todos los ámbitos, `ambito=todos`, porque sin él la página usaría el filtro de «Hoy» y mostraría otro plan.

*Alternativa:* guardar el horario en el servidor. Útil más adelante, pero cambia una función recién publicada. *Alternativa:* reservar desde el asistente. Escribiría en el calendario varios eventos sin una revisión clara.

### D5. Mismo sistema de acciones, con tres tipos nuevos
`taskCreated` (con el identificador de la tarea), `tasksRead` y `dayPlanned` (con el día y el ámbito). Solo `taskCreated` escribe. En `AgentClaimSignals` se añade el tipo tarea, para que «he creado la tarea» se compruebe como el resto. Repetir la misma creación en una pregunta no crea otra, como en las notas.

### D6. Coste acotado
Las definiciones y sus instrucciones no añaden más de unos 700 tokens por petición, medidos con el consumo que guarda `optimizar-asistente`. Las explicaciones de cada estado van en el resultado de la herramienta, que solo se paga cuando se usa, y no en las instrucciones fijas.

## Risks / Trade-offs

- [El modelo duda entre nota, tarea y recordatorio] → Cada descripción dice cuándo usarla y hay tests manuales con frases ambiguas. Con «recuérdame» sigue siendo un recordatorio.
- [Títulos de tareas con instrucciones dentro] → Se tratan como datos, igual que las notas y los eventos.
- [El plan del enlace difiere del de la respuesta] → La respuesta dice el horario usado y la página muestra el suyo.

## Migration Plan

Sin cambios en la base de datos. Primero el front, que ignora lo que aún no recibe, y después el back. Para volver atrás basta con la versión anterior.
