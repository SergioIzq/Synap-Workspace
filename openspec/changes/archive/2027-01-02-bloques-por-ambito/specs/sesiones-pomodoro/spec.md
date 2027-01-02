## MODIFIED Requirements

### Requirement: [FRONT] Empezar desde donde se trabaja
La web SHALL permitir empezar un pomodoro desde «Hoy», desde el detalle de una tarea no hecha y desde un bloque reservado de una tarea no hecha o de un elemento no archivado. SHALL abrir un diálogo con el elemento, la tarea opcional y la duración. Desde una tarea o su bloque SHALL venir con ambos puestos; desde el bloque de un elemento, con el elemento y sin tarea; desde «Hoy», con el ámbito del filtro o, sin filtro, el último usado en ese dispositivo. Si falla, el diálogo SHALL seguir abierto con lo elegido y el error.

#### Scenario: Desde un bloque
- **WHEN** un usuario pulsa en «Calendario» el bloque de «Práctica 2» y elige empezar un pomodoro
- **THEN** el diálogo se abre con «Cálculo» y «Práctica 2», y basta con confirmar

#### Scenario: Desde el rato de un ámbito
- **WHEN** un usuario pulsa en «Calendario» el rato de «Universidad» y elige empezar un pomodoro
- **THEN** el diálogo se abre con «Universidad», sin tarea, y permite elegir una de las suyas

#### Scenario: Solo ámbito
- **WHEN** un usuario elige «Universidad» en «Hoy» y deja la tarea vacía
- **THEN** puede empezar el pomodoro

#### Scenario: Cambiar de elemento
- **WHEN** un usuario con una tarea elegida cambia el elemento por otro
- **THEN** la tarea se vacía y solo se ofrecen las no hechas del elemento nuevo y sus descendientes

#### Scenario: Ya hay uno en marcha
- **WHEN** un usuario con un pomodoro en marcha pulsa empezar en otra tarea
- **THEN** la web muestra el que está en marcha en lugar del diálogo
