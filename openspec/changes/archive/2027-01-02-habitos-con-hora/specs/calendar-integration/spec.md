## ADDED Requirements

### Requirement: [FRONT] Hábitos en la vista Calendario
La vista «Calendario» SHALL mostrar los hábitos activos con hora en su franja, con su nombre, su color y si están cumplidos, distinguiéndolos de eventos y tareas sin depender solo del color. No SHALL poder arrastrarse. Con un ámbito elegido no SHALL mostrarse ningún hábito. Si no pueden leerse, los eventos y las tareas SHALL verse igualmente.

#### Scenario: Hábito en su franja
- **WHEN** un usuario con «Gimnasio» de lunes a viernes a las 18:00 durante una hora abre la semana
- **THEN** lo ve de 18:00 a 19:00 esos cinco días, y como cumplido en los que marcó

#### Scenario: Con un ámbito elegido
- **WHEN** ese usuario elige el ámbito «Montrel»
- **THEN** «Gimnasio» deja de verse

#### Scenario: Consulta fallida
- **WHEN** falla la lectura de los hábitos
- **THEN** la vista muestra los eventos y las tareas

### Requirement: [FRONT] Mostrar los hábitos sin hora
La vista SHALL ofrecer «Mostrar hábitos sin hora», apagado al principio y recordado en ese dispositivo. Encendido, los hábitos sin hora SHALL verse como elementos de todo el día en sus días.

#### Scenario: Apagado
- **WHEN** un usuario con «Leer» diario y sin hora abre «Calendario» por primera vez
- **THEN** «Leer» no aparece

#### Scenario: Encendido y recordado
- **WHEN** enciende «Mostrar hábitos sin hora» y recarga la página
- **THEN** «Leer» aparece en la franja de todo el día de cada día

### Requirement: [FRONT] Marcar un hábito desde Calendario
Al pulsar un hábito, la vista SHALL mostrar su nombre, su fecha, su hora si la tiene y si está cumplido, con un enlace a «Hábitos». Si ese día puede marcarse, SHALL permitir marcarlo o desmarcarlo sin recargar la página. Si falla, SHALL decirlo y dejarlo como estaba.

#### Scenario: Marcar
- **WHEN** un usuario pulsa «Gimnasio» de hoy y lo marca
- **THEN** se ve como cumplido en la vista

#### Scenario: Día futuro
- **WHEN** un usuario pulsa «Gimnasio» de la semana que viene
- **THEN** ve sus datos sin la acción de marcar

### Requirement: Los hábitos no se escriben en el calendario externo
Crear, cambiar, marcar o borrar un hábito no SHALL crear, cambiar ni borrar ningún evento en el servidor de calendario del usuario.

#### Scenario: Hábito con hora
- **WHEN** un usuario con un calendario conectado crea un hábito a las 18:00
- **THEN** el hábito se ve en Synap y su calendario externo no cambia
