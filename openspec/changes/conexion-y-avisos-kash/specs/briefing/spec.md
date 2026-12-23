## ADDED Requirements

### Requirement: El briefing incluye los avisos de Kash
Con Kash conectado y el ajuste activado, el briefing SHALL incluir una sección de dinero con los avisos de Kash (spec `conexion-kash`) para el día local: cuentas que quedarán en negativo, cargos de hoy y mañana, presupuestos superados y subidas de precio, en ese orden y con sus importes. El ajuste SHALL estar desactivado por defecto. Sin avisos, la sección no SHALL aparecer. Si Kash no responde a tiempo o hay que reconectar, el briefing SHALL enviarse igual con una línea que lo diga.

#### Scenario: Activado
- **WHEN** un usuario con el ajuste activado tiene mañana un cargo de 340 € que deja una cuenta en negativo el día 28
- **THEN** su briefing incluye el cargo con el importe y la cuenta con esa fecha

#### Scenario: Desactivado por defecto
- **WHEN** un usuario conecta Kash y no toca el ajuste
- **THEN** su briefing no lleva ningún dato de dinero

#### Scenario: Kash no responde
- **WHEN** Kash no responde al construir un briefing que tiene recordatorios
- **THEN** el briefing se envía con los recordatorios y una línea que dice que no se ha podido consultar Kash

## MODIFIED Requirements

### Requirement: Nothing to report means nothing is sent unasked
When a briefing the system sends of its own accord would contain no items in any of its sections, it SHALL NOT be sent, and SHALL treat the day as briefed so that the same empty day is not reconsidered later. From the money section, only charges and accounts about to go negative SHALL count as items for this purpose: exceeded budgets, price increases and the notice that Kash could not be read SHALL NOT be enough on their own. A daily message that arrives with nothing in it trains the user to stop reading it.

#### Scenario: Empty day
- **WHEN** the chosen hour arrives for a user with no reminders due, no untagged notes and no open threads
- **THEN** no message is sent, and no second attempt is made for that day

#### Scenario: Items appear later the same day
- **WHEN** a user whose day was passed over as empty creates notes later that same day
- **THEN** they are not briefed again that day; those items are considered for the following day's briefing

#### Scenario: Solo un presupuesto superado
- **WHEN** llega la hora elegida y lo único que hay es un presupuesto superado en Kash
- **THEN** no se envía ningún mensaje

#### Scenario: Solo un cargo de mañana
- **WHEN** llega la hora elegida y lo único que hay es un cargo de Kash para mañana
- **THEN** el briefing se envía con ese cargo
