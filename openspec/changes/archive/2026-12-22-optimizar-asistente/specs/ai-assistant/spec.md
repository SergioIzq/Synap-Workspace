## MODIFIED Requirements

### Requirement: Bounded generation requests per question
Responder a una pregunta SHALL necesitar como máximo 4 peticiones al proveedor de generación, haga las acciones que haga el asistente. Al llegar a ese límite, SHALL responder con lo que ha reunido en vez de fallar. Una petición que el proveedor rechaza por límite de uso y que se repite no SHALL contar entre las 4. El asistente no SHALL gastar una petición en comprobar una respuesta cuando ni la pregunta pide una acción ni la respuesta parece anunciarla.

#### Scenario: Limit reached
- **WHEN** el asistente necesitaría más de 4 peticiones para terminar una pregunta
- **THEN** deja de hacer acciones y responde con lo que tiene, dentro de las 4 peticiones

#### Scenario: Plain question
- **WHEN** un usuario hace una pregunta que no necesita acciones con un modelo que no las admite
- **THEN** responder necesita exactamente una petición

#### Scenario: Saludo
- **WHEN** un usuario cuyo modelo admite acciones escribe "hola" y el asistente contesta sin usar ninguna
- **THEN** responder necesita exactamente una petición

#### Scenario: Pregunta con una búsqueda
- **WHEN** un usuario pregunta qué tiene apuntado sobre Docker y el asistente responde tras buscar una vez
- **THEN** responder necesita exactamente dos peticiones

### Requirement: An answer never claims an action it did not perform
Una respuesta no SHALL decir que el asistente ha creado una nota, añadido etiquetas, recordado un dato, puesto un recordatorio o hecho cualquier otra acción que escriba, salvo que esa acción esté entre las realizadas y mostradas con la respuesta. Las lecturas, como buscar notas o consultar el calendario o el diario, no SHALL contar como acción realizada, y haber realizado una acción no SHALL dar por buena otra de distinto tipo. Cuando una respuesta anuncia una acción que no se hizo, el sistema no SHALL presentarla tal cual: SHALL conseguir que se haga o entregar una respuesta que no lo afirme. Si no quedan peticiones para comprobarlo o la comprobación falla, SHALL añadir a la respuesta qué acciones se han hecho de verdad, o que no se ha hecho ninguna. Esto SHALL cumplirse sea cual sea el motivo por el que la acción no se hizo, también si el modelo no la pidió.

#### Scenario: Model asserts an action it never requested
- **WHEN** el modelo responde que ha puesto un recordatorio sin haber pedido ninguna acción
- **THEN** al usuario no se le dice que se ha puesto un recordatorio

#### Scenario: Action performed and claimed
- **WHEN** el modelo pide un recordatorio, se crea y la respuesta lo dice
- **THEN** la respuesta se entrega con esa acción al lado

#### Scenario: Requested action that failed
- **WHEN** falla una acción que el modelo pidió y la respuesta dice que salió bien
- **THEN** al usuario no se le dice que la acción se hizo

#### Scenario: Leer el calendario no es poner un recordatorio
- **WHEN** el asistente lee el calendario y responde que ha puesto un recordatorio que no ha creado
- **THEN** al usuario no se le dice que se ha puesto un recordatorio

#### Scenario: Una acción hecha y otra no
- **WHEN** un usuario pide apuntar algo y que se lo recuerde, y el asistente crea la nota y dice que también ha puesto el recordatorio sin hacerlo
- **THEN** la nota aparece entre las acciones y la respuesta no afirma que haya un recordatorio

#### Scenario: Sin peticiones para comprobar
- **WHEN** la respuesta de la cuarta petición dice que ha creado una nota y no se ha creado ninguna
- **THEN** la respuesta aclara que no se ha creado ni guardado nada

## ADDED Requirements

### Requirement: Espera breve cuando se alcanza el límite del proveedor
Cuando el proveedor rechaza una petición por límite de uso e indica que se libera en 10 segundos o menos, el sistema SHALL esperar ese tiempo y repetirla una sola vez por pregunta, sin repetir ninguna acción ya realizada. Si la espera es mayor o vuelve a rechazarse, SHALL responder que se ha alcanzado la cuota de Groq del usuario y, si el proveedor lo indica, cuándo volver a intentarlo.

#### Scenario: Límite por minuto
- **WHEN** Groq rechaza una petición e indica que se libera en 4 segundos
- **THEN** el usuario recibe su respuesta, algo más tarde y sin ver ningún error

#### Scenario: Cuota diaria agotada
- **WHEN** Groq rechaza una petición e indica que se libera en 40 minutos
- **THEN** el usuario ve sin esperar que ha alcanzado su cuota y que puede volver a intentarlo en unos 40 minutos

#### Scenario: Acción ya realizada
- **WHEN** el asistente ha creado una nota y la petición siguiente se rechaza por límite y se repite
- **THEN** existe una sola nota

### Requirement: Registro del consumo del asistente
El sistema SHALL guardar, por usuario, día en su zona horaria y modelo, cuántas peticiones de generación ha hecho el asistente y los tokens de entrada, en caché y de salida que comunica el proveedor, junto con el último límite diario de peticiones que haya indicado. SHALL incluir la conversación global y las acotadas. No SHALL guardar con ello el texto de las preguntas o respuestas ni la clave. Un fallo al guardarlo no SHALL impedir la respuesta. Al guardar o quitar la clave de Groq, los límites vistos SHALL olvidarse.

#### Scenario: Consumo sumado
- **WHEN** un usuario hace dos preguntas que necesitan dos peticiones cada una
- **THEN** su consumo de ese día suma cuatro peticiones y los tokens de todas

#### Scenario: Fallo al guardar
- **WHEN** no se puede guardar el consumo de una pregunta
- **THEN** el usuario recibe su respuesta igualmente

#### Scenario: Clave cambiada
- **WHEN** un usuario guarda otra clave de Groq
- **THEN** deja de mostrarse el límite restante de la anterior
