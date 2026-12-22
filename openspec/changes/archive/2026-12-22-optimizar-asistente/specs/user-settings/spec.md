## ADDED Requirements

### Requirement: Consultar el consumo del asistente
El sistema SHALL ofrecer a cada usuario el consumo de su asistente en el día actual de su zona horaria: peticiones y tokens por modelo y, si el proveedor lo ha comunicado y sigue vigente, las peticiones diarias que le quedan y su total. Cada usuario SHALL ver solo el suyo. Un límite cuyo momento de renovación ya ha pasado no SHALL presentarse como vigente.

#### Scenario: Consumo de hoy
- **WHEN** un usuario que hoy ha gastado 12 peticiones consulta su consumo
- **THEN** recibe esas 12 peticiones, sus tokens y las que le quedan según Groq

#### Scenario: Sin uso
- **WHEN** un usuario que hoy no ha usado el asistente consulta su consumo
- **THEN** recibe cero peticiones y cero tokens, no un error

#### Scenario: Límite caducado
- **WHEN** el último límite visto ya se ha renovado
- **THEN** no se indica cuántas peticiones quedan

### Requirement: [FRONT] Consumo del asistente en Configuración
Configuración SHALL mostrar, junto a la clave y el modelo, las peticiones y los tokens que el asistente ha gastado hoy y las peticiones que quedan cuando se conozcan. SHALL aclarar que Groq cuenta también otros usos de la misma clave, como la captura. Sin clave guardada, la sección no SHALL mostrarse. Si no se puede cargar, SHALL decirlo sin impedir usar el resto de la página.

#### Scenario: Consumo visible
- **WHEN** un usuario con clave abre Configuración tras usar el asistente
- **THEN** ve las peticiones y los tokens de hoy y las peticiones que le quedan

#### Scenario: Restantes desconocidas
- **WHEN** Groq no ha comunicado ningún límite vigente
- **THEN** ve su consumo de hoy sin ninguna cifra de restantes

#### Scenario: Fallo al cargar
- **WHEN** la consulta del consumo falla
- **THEN** la sección dice que no se ha podido cargar y el usuario puede cambiar la clave y el modelo
