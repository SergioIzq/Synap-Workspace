Seguimiento: SergioIzq/Synap-Workspace#118

## Why

Los gastos en efectivo no llegan del banco, y son los que se olvidan. El bot de Telegram ya recibe tareas y notas al vuelo; hoy «23 € cena con Ana» acaba como una nota que después hay que pasar a Kash.

## What Changes

- **[BACK]** El bot **reconoce un gasto ya hecho**, escrito o dictado, si el usuario lo ha activado.
- **[BACK]** **Propone el gasto completo** a partir de los habituales de Kash: importe, fecha, concepto, categoría, cuenta y forma de pago.
- **[BACK]** **Solo lo crea en Kash al confirmar**, una única vez aunque se pulse dos veces.
- **[BACK]** Avisa si ese día ya hay un gasto del mismo importe.
- **[FRONT]** El permiso en los ajustes de Kash.

## Scope

- Un gasto en euros por mensaje, con uno de los conceptos habituales de Kash.
- Convertir la propuesta en nota o descartarla.

## Non-goals

- Ingresos, traspasos, gastos compartidos y programados.
- Fotos de tickets.
- Crear conceptos, categorías o cuentas en Kash.
- Editar o borrar gastos ya creados: se hace en Kash.
- Apuntar gastos desde el asistente web.

## Capabilities

### New Capabilities

Ninguna.

### Modified Capabilities

- `captura-telegram`: reconocer, proponer y confirmar un gasto.
- `conexion-kash`: permiso para apuntar gastos.

## Impact

- Repos afectados: `back` y `front`.
- **back:** clasificador en `ai-service/`, propuesta de gasto con su tabla y la primera escritura en Kash.
- **front:** un ajuste.
- Depende de `conexion-y-avisos-kash`, archivado antes.
- **Requisito previo, en Kash-Workspace:** un token que permita crear gastos sin dar acceso total.
- Kash ya empareja un gasto apuntado a mano con el del banco si coinciden cuenta e importe con 3 días de margen. Con otra cuenta quedaría duplicado.
