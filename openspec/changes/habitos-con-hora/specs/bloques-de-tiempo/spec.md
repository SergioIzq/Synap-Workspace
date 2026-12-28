## ADDED Requirements

### Requirement: [FRONT] Los hábitos con hora cuentan como coincidencia
El diálogo de reservar o mover un bloque SHALL tratar un hábito con hora, programado ese día y sin cumplir, como otra actividad con la que se puede coincidir, también al confirmar. Si los hábitos no pueden leerse, SHALL seguir solo con los eventos.

#### Scenario: Coincide con un hábito
- **WHEN** un usuario elige las 18:00 para una tarea de una hora y tiene «Gimnasio» de 18:00 a 19:00 sin cumplir
- **THEN** ve «Gimnasio» con sus horas y puede reservar igualmente o mover la tarea a cuando termine

#### Scenario: Ya cumplido
- **WHEN** ese usuario ya ha marcado «Gimnasio» ese día
- **THEN** el diálogo no avisa de ninguna coincidencia

#### Scenario: Hábitos no disponibles
- **WHEN** falla la lectura de los hábitos
- **THEN** el diálogo avisa solo de los eventos y permite reservar
