Seguimiento: SergioIzq/Synap-Workspace#107

## Why

El modelo por defecto del asistente es `qwen/qwen3.8-27b`. Groq guarda en caché el comienzo repetido de las peticiones, y esos tokens no cuentan para el límite, pero su documentación solo lista esa caché para los modelos `gpt-oss`. Cada petición del asistente repite unos 2.000 tokens de instrucciones y herramientas, así que cambiar podría ahorrar bastante.

No se sabe si esos modelos responden igual de bien en español ni si usan bien las herramientas, y hoy no hay forma repetible de comprobarlo: cada cambio de modelo o de instrucciones se decide probando a mano.

## What Changes

- **[BACK]** Una **evaluación repetible**: un conjunto fijo de preguntas en español, con datos inventados, que comprueba para cada modelo si usa la herramienta correcta, si inventa o presume, y cuánto gasta. Se lanza a mano con la clave de quien la ejecuta.
- **[BACK]** El prompt se **ordena para la caché**: lo que no cambia va primero y la fecha y hora, al final.
- **[BACK]** Con los resultados se **decide el modelo por defecto**. Solo cambia si acierta al menos lo mismo y gasta menos; si no, se queda el actual y se guarda el porqué.

## Scope

- Comparar el modelo actual con `openai/gpt-oss-120b` y `openai/gpt-oss-20b` en la conversación global.
- Guardar el informe con la decisión en el change.

## Non-goals

- Cambiar el modelo a quien ya eligió uno.
- Elegir un modelo distinto según la pregunta o para comprobar respuestas.
- Ejecutar la evaluación en la CI o de forma periódica.
- Otros proveedores, o los modelos de la captura y la transcripción más allá de compartir el valor por defecto.

## Capabilities

### New Capabilities

Ninguna.

### Modified Capabilities

- `ai-assistant`: el modelo por defecto se decide con una evaluación repetible.

## Impact

- Repos afectados: `back`.
- **back:** proyecto de consola nuevo que no se despliega, orden de los mensajes del asistente y, según el resultado, el valor por defecto del modelo.
- Este repo: el valor por defecto de `docker-compose.yml`, si cambia.
- Depende de `optimizar-asistente`, que mide los tokens. Conviene hacerlo después de `asistente-tareas-y-plan`, para evaluar las herramientas definitivas.
- Gasta cuota de Groq de quien la ejecuta.
