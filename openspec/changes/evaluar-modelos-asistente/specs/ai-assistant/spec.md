## ADDED Requirements

### Requirement: El modelo por defecto se decide con una evaluación repetible
El proyecto SHALL tener una evaluación del asistente que se pueda repetir con cualquier modelo que admita acciones, con las mismas preguntas en español y datos inventados. SHALL medir cuántos casos supera, si realiza acciones no pedidas o afirma otras que no hizo, y las peticiones y tokens que gasta. No SHALL usar datos de usuarios ni mostrar o guardar la clave con la que se ejecuta. El modelo por defecto solo SHALL cambiarse por otro que supere al menos los mismos casos que el actual, no realice acciones no pedidas ni entregue afirmaciones falsas, y gaste menos. El resultado y la decisión SHALL quedar guardados.

#### Scenario: Modelo mejor
- **WHEN** un modelo supera los mismos casos que el actual, sin acciones no pedidas ni afirmaciones falsas, y gasta menos
- **THEN** puede pasar a ser el modelo por defecto y la decisión queda guardada con sus cifras

#### Scenario: Más barato pero peor
- **WHEN** un modelo gasta la mitad pero supera menos casos que el actual
- **THEN** el modelo por defecto no cambia y el motivo queda guardado

#### Scenario: Cuota agotada a mitad
- **WHEN** la cuota de Groq se agota durante la evaluación
- **THEN** los casos terminados se conservan y la evaluación puede continuar más tarde

### Requirement: Cambiar el modelo por defecto respeta lo que eligió cada usuario
Cuando cambia el modelo por defecto del servidor, los usuarios que eligieron un modelo SHALL seguir con el suyo, y los que no eligieron ninguno SHALL pasar a usar el nuevo sin hacer nada.

#### Scenario: Modelo elegido
- **WHEN** cambia el modelo por defecto y un usuario tenía elegido otro
- **THEN** sus respuestas se siguen generando con el que eligió

#### Scenario: Sin elegir
- **WHEN** cambia el modelo por defecto y un usuario nunca eligió ninguno
- **THEN** sus siguientes respuestas se generan con el nuevo
