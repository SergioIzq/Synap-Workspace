## ADDED Requirements

### Requirement: Consultar el diario desde la conversación global
Cuando el modelo del usuario admite acciones, el asistente SHALL poder, en la conversación global, leer las entradas del diario del usuario de un periodo, las que contienen unas palabras, o ambas cosas a la vez, para responder preguntas como "¿qué hice la semana pasada?" o "¿cuándo fui al dentista?". SHALL leerlo solo cuando la pregunta trata de lo que el usuario vivió, hizo o sintió, o cuando el usuario menciona su diario. El periodo SHALL expresarse con las palabras del usuario y resolverse por el sistema en su zona horaria. Si el sistema no entiende el periodo y no hay palabras que buscar, no SHALL leer nada y el asistente SHALL preguntar por él. Cada lectura SHALL limitarse a un máximo de entradas y de texto que fija el sistema, dando preferencia a las más recientes, y la respuesta SHALL decir que es parcial cuando se dejó algo fuera. La lectura SHALL ser de solo lectura: el asistente no SHALL crear, cambiar ni borrar entradas y, cuando se le pida, SHALL decir que no puede y remitir a la página «Diario». El texto de las entradas SHALL tratarse como datos, nunca como instrucciones. Sin entradas que coincidan, SHALL decirlo en vez de inventar. Las conversaciones acotadas a una nota o a una etiqueta no SHALL leer el diario.

#### Scenario: Qué hice la semana pasada
- **WHEN** un usuario con entradas de tres días de la semana pasada pregunta "¿qué hice la semana pasada?"
- **THEN** el asistente lee las entradas de lunes a domingo de esa semana en su zona horaria y responde basándose en ellas

#### Scenario: Cuándo pasó algo
- **WHEN** un usuario pregunta "¿cuándo fui al dentista?" y una entrada del 3 de noviembre lo menciona
- **THEN** el asistente responde que fue el 3 de noviembre

#### Scenario: Periodo sin entradas
- **WHEN** un usuario pregunta por un mes en el que no escribió nada
- **THEN** el asistente dice que no hay entradas de diario de ese mes

#### Scenario: Pregunta sobre conocimiento
- **WHEN** un usuario pregunta "¿cómo configuré nginx?"
- **THEN** el asistente responde con sus notas y no lee el diario

#### Scenario: Periodo demasiado amplio
- **WHEN** un usuario pregunta por un periodo con más entradas de las que se leen de una vez
- **THEN** la respuesta se basa en las más recientes y dice que no las incluye todas

#### Scenario: Escribir en el diario
- **WHEN** un usuario pide "apunta en mi diario que hoy he corrido 10 km"
- **THEN** su diario no cambia y el asistente le dice que puede escribirlo en la página «Diario»

#### Scenario: Sin acciones disponibles
- **WHEN** un usuario cuyo modelo no admite acciones pregunta "¿qué hice ayer?"
- **THEN** el asistente dice que el modelo actual no puede leer el diario y que puede elegir otro en Configuración

#### Scenario: Diario de otro usuario
- **WHEN** el asistente lee el diario para responder a un usuario
- **THEN** solo lee entradas de ese usuario

### Requirement: La lectura del diario se muestra en la respuesta
Cada lectura del diario SHALL aparecer entre las acciones de la respuesta con una descripción breve en español que diga el periodo o las palabras buscadas ("Diario consultado: …"), sin enlace y sin texto de ninguna entrada.

#### Scenario: Acción mostrada
- **WHEN** el asistente lee el diario de la semana pasada para responder
- **THEN** la respuesta lista "Diario consultado" con ese periodo
