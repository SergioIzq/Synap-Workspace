Seguimiento: SergioIzq/Synap-Workspace#116

## Why

La revisión semanal repasa bandeja, tareas y notas, pero no el dinero, que es justo lo que conviene mirar una vez por semana y no cada día. Sin un momento fijo, un presupuesto que se dispara se descubre a fin de mes.

## What Changes

- **[BACK]** La revisión añade un quinto paso, **«Dinero»**, para quien tiene Kash conectado: gasto de los últimos 7 días frente a los 7 anteriores, ritmo del mes, presupuestos superados, categorías al alza, subidas de precio, cuentas en riesgo y cargos de los próximos 7 días.
- **[BACK]** El aviso semanal cuenta los puntos de dinero por revisar, sin importes.
- **[FRONT]** El paso nuevo en la página «Revisión semanal», con enlace a Kash.

## Scope

- Un paso de lectura que no bloquea la revisión si Kash falla.
- Sin Kash conectado, la revisión sigue como hasta ahora.

## Non-goals

- Categorizar o corregir movimientos desde Synap.
- Resúmenes redactados por un modelo.
- Guardar el histórico de cada revisión.
- Inversiones.

## Capabilities

### New Capabilities

Ninguna.

### Modified Capabilities

- `revision-semanal`: paso «Dinero» en la consulta, la página y el aviso.

## Impact

- Repos afectados: `back` y `front`.
- **back:** composición del paso con lecturas de Kash. Sin migración.
- **front:** un paso más en la página.
- Depende de `conexion-y-avisos-kash`, archivado antes. Comparte dos lecturas de Kash con `finanzas-en-asistente`: el segundo que se aplique reutiliza las del primero.
