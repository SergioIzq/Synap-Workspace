## Context

Motivación en `proposal.md`. El bucle vive en `AssistantAgent` y habla con Groq a través del servicio de IA. El prompt del sistema es `Instrucciones + Reloj + Memoria`, y después van el historial y la pregunta. La hora, con minutos, queda en medio y rompe el comienzo común de todo lo que sigue.

El modelo por defecto está en `docker-compose.yml` (`GROQ_MODEL`), los `appsettings`, `AiOptions` y `config.py`. También lo usa la clasificación de capturas de quien no eligió modelo.

## Goals / Non-Goals

**Goals:**
- Una decisión basada en datos que cualquiera pueda repetir.
- Evaluar el asistente real, no una copia de su prompt.

**Non-Goals:**
- Un marco general de evaluación.

## Decisions

### D1. Un proyecto de consola que usa el asistente de verdad
`Synap.AssistantEval` ejecuta `AssistantAgent` con sus herramientas e instrucciones, datos inventados en memoria y el servicio de IA local. Así evalúa lo mismo que se despliega. No toca la base de datos ni datos reales. No forma parte de la imagen ni de la CI, porque necesita una clave y gasta cuota. La clave se lee de una variable de entorno y nunca se escribe en el informe ni en los registros.

*Alternativa:* un script en Python contra Groq. Duplicaría el bucle y las herramientas, y acabaría midiendo otra cosa.

### D2. Unos 25 casos con comprobaciones automáticas
Cubren saludo, búsqueda con y sin resultado, varias búsquedas, crear nota, etiquetar, recordar, recordatorio con fecha, calendario, diario, tareas y plan si ya existen, petición ambigua, petición imposible, instrucciones escondidas en una nota y seguimiento de la conversación.

Cada caso declara qué herramientas se esperan, con qué datos, cuáles están prohibidas y qué debe o no decir la respuesta. Se puntúa con reglas, no con otro modelo: así el resultado no depende de un juez que también falla. Las respuestas completas quedan en un fichero local, fuera de git, para leerlas.

La hora de los casos es fija, para que «el viernes» signifique siempre lo mismo.

### D3. Una evaluación que cabe en la cuota
Va despacio y respeta `retry-after`. Guarda cada resultado al terminar el caso y se puede reanudar otro día si se agota la cuota. Cada modelo tiene sus propios límites en Groq. Los casos que fallan se repiten dos veces, para separar un fallo constante de uno ocasional.

### D4. Regla para cambiar, fijada antes de medir
Un modelo sustituye al actual solo si cumple todo:
1. Supera al menos tantos casos como el actual.
2. Ninguna acción que escriba sin pedirla y ninguna afirmación falsa entregada.
3. Gasta menos tokens que cuentan para el límite, es decir, de entrada sin caché más de salida, sin necesitar más peticiones por pregunta.
4. Una lectura humana de las respuestas en español no encuentra un empeoramiento claro.

Si cumplen varios, gana el que más casos supere y, a igualdad, el que menos gaste. Si ninguno cumple, no se cambia. En los dos casos el informe se guarda en `resultados.md` dentro del change.

### D5. Lo que no cambia, primero
El orden pasa a ser instrucciones, memoria, historial, un mensaje de sistema con la fecha y hora, y la pregunta. La hora se fija al empezar la pregunta, así que los pasos siguientes comparten todo lo anterior. El orden de las herramientas es fijo. Se aplica aunque no cambie el modelo, y la evaluación compara el actual con el orden viejo y el nuevo para detectar si entiende peor las fechas. Si es así, el orden nuevo no se queda.

### D6. Cambiar el valor por defecto en un solo paso
Si se cambia, se actualizan a la vez los cuatro sitios, y antes de desplegar se comprueba si el servidor define `GROQ_MODEL`, que manda sobre ellos. Quien eligió un modelo lo conserva. Se prueba también la clasificación de capturas, que comparte el valor.

## Risks / Trade-offs

- [25 casos son pocos] → Bastan para descartar un modelo peor, no para afinar entre dos parecidos. En ese caso no se cambia.
- [La caché no está garantizada] → Se decide con los tokens medidos, no con los prometidos.
- [Groq retira o cambia un modelo] → La evaluación se puede repetir con otro indicando su nombre.

## Migration Plan

Sin cambios en la base de datos. El orden del prompt y el modelo van en commits separados, para poder deshacer uno sin el otro.
