## ADDED Requirements

### Requirement: Las sesiones sobreviven a la tarea
Borrar una tarea SHALL conservar sus sesiones de pomodoro, sin tarea y en su elemento. Mover una tarea a otro elemento SHALL dejar las ya hechas en el elemento en que se hicieron. Completarla no SHALL cambiar ninguna sesión ni terminar el pomodoro en marcha. La siguiente ocurrencia de una tarea que se repite SHALL empezar sin tiempo dedicado.

#### Scenario: Tarea borrada
- **WHEN** un usuario borra una tarea de «Cálculo» con 50 minutos dedicados
- **THEN** «Cálculo» conserva esos 50 minutos

#### Scenario: Tarea movida
- **WHEN** mueve a «Física» una tarea con 25 minutos hechos en «Cálculo»
- **THEN** la tarea conserva sus 25 minutos, que siguen contando en «Cálculo» y no en «Física»

#### Scenario: Tarea que se repite
- **WHEN** completa una tarea semanal con 50 minutos dedicados
- **THEN** la siguiente ocurrencia tiene 0 minutos

### Requirement: [FRONT] Tiempo dedicado en el detalle de la tarea
El detalle de una tarea SHALL mostrar su tiempo dedicado, junto a su duración estimada si la tiene, y sus pomodoros completos. Si supera la estimación, SHALL indicarlo sin depender solo del color. Si no está hecha, SHALL permitir empezar un pomodoro. Al terminar uno de esa tarea, SHALL actualizarse sin recargar la página.

#### Scenario: Frente a la estimación
- **WHEN** un usuario abre una tarea de 2 horas con tres pomodoros completos de 25 minutos
- **THEN** ve 1 hora y 15 minutos de 2 horas y 3 pomodoros

#### Scenario: Sin estimación
- **WHEN** la tarea no tiene duración estimada
- **THEN** ve solo el tiempo dedicado

#### Scenario: Tarea hecha
- **WHEN** la tarea está hecha
- **THEN** ve su tiempo dedicado sin la acción de empezar
