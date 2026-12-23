## Context

Motivación en `proposal.md`. Las herramientas del asistente están en `AgentTools` y cada una suma tokens a todas las peticiones; hay un máximo de 4 peticiones por pregunta. En Kash, `GET /api/dashboard/completo` da el mes, el ritmo, los presupuestos, los próximos cargos, el ahorro y la previsión por cuenta a 30 días; `GET /api/dashboard/gastos-categoria?desde&hasta` da el gasto por categoría y etiquetas.

## Goals / Non-Goals

**Goals:**
- Responder con una sola lectura de Kash por pregunta normal.
- Que el modelo no tenga que sumar ni restar.

**Non-Goals:**
- Reproducir los informes de Kash en una conversación.

## Decisions

### D1. Una herramienta: `get_finances`
Tres parámetros opcionales e independientes:
- `range`: periodo con las palabras del usuario. Lo resuelve `JournalRangeWording`, que ya mira hacia atrás.
- `category`: categoría o etiqueta, como la dijo.
- `amount`: importe de una compra que se está pensando.

Sin `range` ni `category` devuelve la situación general. Con alguno, el gasto del periodo (el mes en curso si no se dice otro).

*Alternativa:* una herramienta por consulta. Cada definición se paga en todas las preguntas.

### D2. Las cuentas las hace Synap
Los totales de una categoría se suman en Synap. Con `amount`, Synap resta el importe del saldo mínimo previsto de cada cuenta y devuelve el resultado y si queda en negativo. El modelo solo lo redacta. La respuesta dice que es una previsión y con qué supuestos, no «sí, puedes».

### D3. Categoría por nombre, sin adivinar
Se compara sin mayúsculas ni tildes con las categorías y etiquetas del periodo. Si no coincide ninguna, se devuelven los nombres que hay y el asistente pregunta. Cero gasto y categoría desconocida son respuestas distintas.

### D4. Se ofrece solo con permiso
Sin conexión o sin permiso, la herramienta no se envía al modelo: quien no la usa no paga sus tokens. A cambio, una frase corta en las instrucciones dice que no puede ver las finanzas y dónde activarlo, para que no invente. Con la herramienta, el aumento por petición no supera unos 250 tokens, medidos con el consumo que ya se registra.

### D5. Mínimo de datos hacia Groq
Se envían totales y nombres de categorías, cuentas y cargos necesarios para la pregunta, sin identificadores ni movimientos. La acción guardada con la respuesta dice qué se consultó, sin importes. El texto de la respuesta sí los lleva: se conserva en el dispositivo y viaja como historial en las preguntas siguientes, y el ajuste lo advierte.

## Risks / Trade-offs

- [El modelo redondea o mezcla cifras] → Los importes le llegan ya formateados y se le pide copiarlos; se prueba con Groq real.
- [Textos de Kash con instrucciones dentro] → Se tratan como datos, igual que notas y eventos.
- [Una pregunta que compara dos periodos] → Son dos lecturas, dentro de las 4 peticiones.

## Migration Plan

Una columna con valor «desactivado». Primero el front y después el back. Para volver atrás basta con la versión anterior.
