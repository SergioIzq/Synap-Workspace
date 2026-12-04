## ADDED Requirements

### Requirement: [FRONT] Sonido al marcar ítems de la checklist
La web SHALL reproducir un sonido corto cuando el usuario marca un ítem de la checklist de una tarea, tanto en el detalle de la tarea como en la checklist desplegada de la lista de tareas. Si con ese ítem quedan marcados todos los ítems de la checklist, SHALL reproducir en su lugar un sonido de «completado» algo más largo. Desmarcar un ítem SHALL NOT reproducir sonido. El sonido SHALL generarse en el navegador, sin descargar ficheros de audio. Configuración > Apariencia SHALL ofrecer un interruptor «Sonido al completar», activado por defecto, cuya elección se recuerda en ese dispositivo; con el interruptor desactivado no suena nada. Si el navegador no puede reproducir audio, marcar el ítem SHALL funcionar igual, sin sonido ni error.

#### Scenario: Marcar un ítem
- **WHEN** una tarea tiene 5 ítems, 2 marcados, y el usuario marca otro
- **THEN** suena el sonido corto y el progreso pasa a 3/5

#### Scenario: Completar la checklist
- **WHEN** una tarea tiene 5 ítems, 4 marcados, y el usuario marca el quinto
- **THEN** suena el sonido de «completado», más largo que el corto, y no suena el corto

#### Scenario: Desmarcar no suena
- **WHEN** el usuario desmarca un ítem marcado
- **THEN** no suena nada

#### Scenario: Sonido desactivado
- **WHEN** el usuario desactiva «Sonido al completar» en Configuración y después marca un ítem
- **THEN** el ítem se marca sin sonido, y el interruptor sigue desactivado tras recargar la página en ese dispositivo
