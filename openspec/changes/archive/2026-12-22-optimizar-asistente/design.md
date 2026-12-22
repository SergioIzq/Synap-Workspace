## Context

Motivación en `proposal.md`. El bucle está en `AssistantAgent` (.NET): cada paso llama a `/internal/llm/step` del servicio de IA, que hace una petición a Groq. Con `run.Actions.Count == 0`, `GuardClaimAsync` gasta otra petición en clasificar la respuesta y, si presume de algo, una más en reintentarlo. `run.Actions` incluye también las lecturas de calendario y diario.

Las conversaciones acotadas y los modelos sin herramientas van por `/internal/assistant/ask`, con una sola petición.

## Goals / Non-Goals

**Goals:**
- Quitar la comprobación cuando no aporta, sin dejar pasar más afirmaciones falsas que hoy.
- Medir con datos de Groq, no con estimaciones.

**Non-Goals:**
- Un sistema general de cuotas o de telemetría.

## Decisions

### D1. Las palabras deciden si se comprueba; el modelo sigue decidiendo si presume
`AgentClaimSignals`, una clase pura, busca dos señales por tipo de acción (nota, etiqueta, memoria, recordatorio):
- **En la pregunta:** el usuario la pide («apunta», «recuérdame», «etiqueta», «avísame»).
- **En la respuesta:** el texto la anuncia («he creado», «queda guardado», «te avisaré»).

Se comprueba si aparece cualquiera de las dos. Las listas son amplias a propósito: una coincidencia de más cuesta una petición; una de menos puede dejar pasar una afirmación falsa. Se comparan sin tildes ni mayúsculas, en español e inglés.

El diseño original descartó los patrones para *decidir* si una respuesta presume, porque una frase no prevista se entregaría como cierta. Aquí solo deciden si merece la pena preguntarlo, y con dos señales independientes. Queda un riesgo: que ni la petición ni la respuesta usen palabras conocidas.

*Alternativa:* quitar la comprobación. Ahorra lo mismo y devuelve el fallo que la motivó. *Alternativa:* clasificar con un modelo más pequeño. Sigue gastando una petición y ata el asistente a un segundo modelo.

### D2. Se compara lo anunciado con lo escrito, por tipo
Solo cuentan las acciones que escriben: nota creada, etiquetas añadidas, dato recordado y recordatorio creado. La comprobación se omite si todos los tipos señalados están entre los realizados. Así, leer el calendario no la desactiva, y crear una nota no da por bueno un recordatorio. El clasificador recibe la lista de lo realizado y responde si el texto anuncia algo más.

Si la afirmación no se puede hacer cierta pero hubo otras acciones, el texto fijo dice que esa parte no se ha hecho, y las realizadas se siguen mostrando.

### D3. Sin peticiones para comprobar, se aclara con un texto fijo
Hoy, en el cuarto paso o si la clasificación falla, la respuesta sale sin comprobar. Cuando hay señal en la respuesta, se le añade una frase fija que dice qué se ha hecho de verdad, o que no se ha hecho nada. Es cierta siempre, porque sale de las acciones registradas, y no gasta ninguna petición.

### D4. El servicio de IA devuelve consumo y límites; el back los guarda
`/step` y `/ask` añaden dos objetos opcionales:
- `usage`: tokens de entrada, en caché y de salida.
- `limits`: peticiones diarias totales, restantes y segundos hasta que se renuevan, de las cabeceras `x-ratelimit-*`.

Ante un 429 añaden `retry_after`, en segundos. Al ser opcionales, el orden de arranque de los dos contenedores no importa.

Tabla `ai_usage`, una fila por usuario, día local y modelo, con peticiones, tokens y el último límite visto con su hora. Se suma con un `INSERT … ON CONFLICT DO UPDATE` al terminar cada pregunta, para que dos simultáneas no se pisen. Un fallo al guardar se registra y no afecta a la respuesta. No se guarda ningún texto ni la clave, y las filas se borran con el usuario. Guardar o quitar la clave borra los límites vistos, que son de la cuenta de Groq anterior.

Los límites se leen siempre de las cabeceras y nunca se escriben en el código: dependen de la cuenta y del plan de cada usuario.

*Alternativa:* solo registros de log. No permite enseñárselo al usuario ni comparar modelos después.

### D5. Una espera corta por pregunta, en el back
Con `retry_after` de 10 segundos o menos, el back espera y repite la misma petición. Solo una vez por pregunta, para que la espera tenga tope, y se cancela si el usuario se va. La petición rechazada no cuenta en el máximo de cuatro, porque no generó nada. Con más espera, o a la segunda, se responde como hoy añadiendo cuándo reintentar, redondeado hacia arriba.

*Alternativa:* reintentar en el servicio de IA. No sabría cuántas veces se ha esperado ya en la misma pregunta.

### D6. Consumo en Configuración, con su propia consulta
`GET /api/settings/ai-usage` devuelve el consumo de hoy por modelo y el último límite visto. Va aparte de los ajustes para no retrasar su carga. Si el momento de renovación ya pasó, no se devuelven las restantes: serían falsas. La sección aclara que Groq cuenta también la captura y otros usos de la misma clave, así que las dos cifras no tienen por qué cuadrar.

## Risks / Trade-offs

- [Una afirmación falsa sin palabras conocidas] → Listas amplias, dos señales y tests con frases reales, incluida la del fallo original.
- [Más comprobaciones por palabras comunes como «nota»] → Las señales exigen un verbo de acción, no solo el sustantivo.
- [Cabeceras ausentes o con otro formato] → Se tratan como desconocidas y la web no muestra las restantes.

## Migration Plan

La migración solo crea una tabla. Se despliega el back y después el front. Para volver atrás basta con la versión anterior: la tabla sobrante no molesta.
