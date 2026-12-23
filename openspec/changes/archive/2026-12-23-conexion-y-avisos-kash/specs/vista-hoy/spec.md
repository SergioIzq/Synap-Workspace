## ADDED Requirements

### Requirement: [FRONT] Sección «Dinero» en «Hoy»
Con Kash conectado y sin filtro por ámbito, «Hoy» SHALL mostrar los avisos de Kash (spec `conexion-kash`) en una sección «Dinero»: primero las cuentas que quedarán en negativo, después los cargos de hoy y mañana, los presupuestos superados y las subidas de precio, con un enlace para abrir Kash. La sección SHALL cargarse sin retrasar el resto de la página. Sin conexión o sin avisos no SHALL mostrarse. Si Kash no responde, SHALL decirlo en una línea; si hay que reconectar, SHALL enlazar a Configuración. El riesgo no SHALL indicarse solo con el color.

#### Scenario: Cargo de mañana
- **WHEN** un usuario conectado abre «Hoy» y mañana se cobra el seguro
- **THEN** ve el cargo en «Dinero» con su importe y que es mañana

#### Scenario: Sin avisos
- **WHEN** Kash no tiene nada que avisar
- **THEN** «Hoy» no muestra la sección

#### Scenario: Kash lento
- **WHEN** Kash tarda en responder
- **THEN** las tareas, los eventos y los hábitos se ven y se usan sin esperar

#### Scenario: Con un ámbito elegido
- **WHEN** el usuario filtra «Hoy» por «Montrel»
- **THEN** la sección «Dinero» no aparece
