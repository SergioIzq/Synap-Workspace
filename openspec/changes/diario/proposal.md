Seguimiento: SergioIzq/Synap-Workspace#72

## Why

Synap guarda lo que el usuario sabe (notas) y lo que tiene que hacer (tareas), pero no cómo le fue cada día. Una nota no sirve para eso: no va ligada a un día, se mezcla con el conocimiento y aparece entre notas relacionadas y rescatadas. El usuario necesita un sitio fijo donde escribir cada día, encontrar después qué pasó y poder preguntárselo al asistente.

## What Changes

- **[BACK]** **Entrada de diario**: como mucho una por usuario y día, con texto y un estado de ánimo opcional de cinco niveles. Se escribe para hoy o para cualquier día pasado, se edita y se borra.
- **[BACK]** **Consulta y búsqueda**: las entradas de un intervalo de días, y búsqueda por texto sin distinguir mayúsculas ni acentos.
- **[BACK]** **Asistente**: en la conversación global puede leer el diario, por periodo («la semana pasada») o por palabras, solo cuando la pregunta lo necesita. Nunca escribe en él.
- **[FRONT]** Página «Diario» en `/app/diario`: la entrada del día, un mes con los días escritos y su ánimo, y la búsqueda.

## Scope

- Entidad de entrada de diario, con migración, y su API.
- Herramienta de lectura del diario en el asistente y aviso en los modelos sin acciones.
- Página «Diario» y su entrada en la navegación.

## Non-goals

- Búsqueda por significado (embeddings) en el diario.
- Mostrar el diario en la paleta de búsqueda, «Hoy», el briefing, las notas relacionadas o las rescatadas.
- Escribir en el diario desde Telegram, el Atajo de iOS o el asistente.
- Varias entradas por día, imágenes, etiquetas, plantillas y enlaces con ámbitos.
- Estadísticas o gráficas del estado de ánimo.
- Cifrado propio de las entradas, distinto del resto de datos.

## Capabilities

### New Capabilities

- `diario`: la entrada de cada día y sus reglas, la consulta por intervalo, la búsqueda, el aislamiento entre usuarios y la página «Diario».

### Modified Capabilities

- `ai-assistant`: el asistente puede leer el diario en la conversación global y lo muestra entre las acciones de la respuesta.

## Impact

- Repos afectados: `back` y `front`.
- **back:** dominio `Journal`, configuración EF Core y migración, comandos y consultas con su controlador; `AgentTools`, `AgentPrompt` y `AssistantAgent` ganan la lectura del diario; en `ai-service`, el texto que explica lo que no puede hacer un modelo sin acciones.
- **front:** modelo, servicio, store y página de diario, entrada en la navegación y el nuevo tipo de acción en el asistente.
- **Privacidad:** el texto de las entradas que el asistente lea viaja a Groq con la clave del usuario, como ya ocurre con las notas.
- Sin dependencias nuevas.
