## MODIFIED Requirements

### Requirement: [FRONT] Página «Hoy» como inicio
La web SHALL ofrecer una página «Hoy» en `/app/hoy`, que SHALL ser el destino de `/app` y de `/` con sesión iniciada, y la primera entrada de la navegación lateral y de la barra inferior en móvil. SHALL mostrar la fecha local y una frase que resuma lo que queda: eventos por terminar, tareas de vencidas y de «vencen hoy» sin hacer, y cuántas de ellas han vencido. SHALL mostrar los eventos y los recordatorios en una línea de tiempo del día (requisito «Línea de tiempo del día») y, debajo, las tareas en el orden vencidas, vencen hoy y en curso, seguidas de los hábitos y la nota rescatada, omitiendo las secciones vacías. En escritorio, los hábitos y la nota rescatada SHALL ir en una segunda columna junto a las tareas cuando haya espacio; si no hay ninguna tarea, SHALL ocupar su lugar. Cuando todas están vacías, SHALL mostrar un estado vacío que lo diga. Cada tarea SHALL mostrar su título, su elemento con su color, su prioridad cuando es alta y su progreso de checklist, y abrir su detalle al pulsarla; cada evento, su hora o «todo el día» y su calendario; cada hábito, su icono, su nombre, su racha y un control para marcarlo o desmarcarlo como cumplido hoy. SHALL ofrecer un selector de ámbito («Todos» y cada ámbito no archivado) que la web recuerda en ese dispositivo. Tras una acción rápida o al marcar un hábito, SHALL actualizar la página sin recargarla.

#### Scenario: Abrir la web
- **WHEN** un usuario con sesión iniciada abre `/`
- **THEN** llega a la página «Hoy»

#### Scenario: Resumen del día
- **WHEN** a un usuario le quedan dos eventos, tiene dos tareas vencidas y dos que vencen hoy sin hacer
- **THEN** la página dice que le quedan dos eventos y cuatro tareas, y que dos han vencido

#### Scenario: Dos columnas en escritorio
- **WHEN** un usuario con tareas y hábitos abre «Hoy» en una ventana de 1440px
- **THEN** ve las tareas y los hábitos uno junto a otro

#### Scenario: Día sin nada
- **WHEN** un usuario no tiene tareas, eventos, hábitos ni recordatorios para hoy
- **THEN** la página muestra un estado vacío que dice que no hay nada pendiente para hoy

#### Scenario: Filtro recordado
- **WHEN** un usuario elige el ámbito «Universidad» y recarga la página
- **THEN** la página sigue filtrada por «Universidad»

#### Scenario: Móvil
- **WHEN** un usuario abre la web instalada en una pantalla de 375px
- **THEN** «Hoy» es la primera pestaña de la barra inferior y se abre al iniciar

#### Scenario: Marcar un hábito desde Hoy
- **WHEN** un usuario marca «Leer» en la sección de hábitos de «Hoy»
- **THEN** «Leer» aparece cumplido y su racha se actualiza sin recargar la página

## ADDED Requirements

### Requirement: [FRONT] Línea de tiempo del día
La página «Hoy» SHALL situar los eventos y los recordatorios del día en una línea de tiempo según su hora, con el color de su calendario en los eventos, su título y su hora, y su calendario y su lugar accesibles. SHALL cubrir al menos de 8:00 a 22:00 y ampliarse hasta incluir lo que quede fuera. SHALL señalar la hora actual, avanzar con ella y distinguir lo que ya ha terminado. Los eventos que se solapan SHALL verse todos, sin taparse. Los de todo el día SHALL mostrarse aparte, sin hora. Un evento que empieza antes o termina después del día SHALL recortarse al día. En móvil SHALL mostrarse como una lista vertical en orden de hora. Con más eventos o recordatorios de los que envía la consulta, SHALL indicar cuántos faltan y enlazar a su página. Si el calendario no se sincroniza, SHALL avisarlo. Sin eventos ni recordatorios, la línea SHALL omitirse.

#### Scenario: Eventos y hora actual
- **WHEN** son las 13:35 y un usuario tiene una reunión de 10:00 a 11:00 y una clase de 16:00 a 18:00
- **THEN** ve la reunión como terminada, la marca de las 13:35 y después la clase

#### Scenario: Eventos solapados
- **WHEN** dos eventos ocurren de 10:00 a 11:00
- **THEN** ambos se ven con su título y su hora

#### Scenario: Evento de madrugada
- **WHEN** un usuario tiene un evento de 6:00 a 7:00
- **THEN** la línea empieza a las 6:00 o antes y el evento aparece en ella

#### Scenario: Evento de todo el día
- **WHEN** un usuario tiene un evento de todo el día
- **THEN** aparece junto a la línea con la indicación «Todo el día»

#### Scenario: Recordatorio
- **WHEN** un usuario tiene un recordatorio a las 17:30
- **THEN** aparece en la línea a esa hora y se distingue de un evento

#### Scenario: Línea en móvil
- **WHEN** un usuario abre «Hoy» en una pantalla de 375px
- **THEN** ve los eventos y recordatorios en una lista vertical por hora, sin desplazamiento horizontal

#### Scenario: Lector de pantalla
- **WHEN** un usuario recorre la línea con un lector de pantalla
- **THEN** oye los eventos y recordatorios en orden de hora, cada uno con su hora
