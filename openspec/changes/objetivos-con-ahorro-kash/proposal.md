Seguimiento: SergioIzq/Synap-Workspace#117

## Why

Un proyecto como «Viaje a Japón» tiene tareas y notas en Synap y el ahorro en Kash. Synap ya permite un objetivo por valor, pero hay que copiar el importe a mano, así que se queda viejo.

## What Changes

- **[BACK]** Un objetivo por valor se puede **vincular a un objetivo de ahorro de Kash**, al crearlo o después. Su valor actual y su meta pasan a venir de Kash.
- **[BACK]** El progreso se **actualiza al abrir** el elemento, y conserva el último valor si Kash no responde.
- **[BACK]** **Desvincular** lo deja como un objetivo por valor normal, con su último progreso.
- **[FRONT]** Elegir el objetivo de Kash, y ver que está vinculado y cuándo se actualizó.

## Scope

- Vincular, actualizar y desvincular, en la sección «Objetivos» de un elemento.
- Qué pasa si el ahorro se borra en Kash o Kash se desconecta.

## Non-goals

- Crear, cambiar o aportar a objetivos de Kash.
- Vincular presupuestos, cuentas o inversiones.
- Actualizar en segundo plano o avisar al llegar a la meta.
- Marcar objetivos como conseguidos automáticamente.

## Capabilities

### New Capabilities

Ninguna.

### Modified Capabilities

- `objetivos`: vínculo con un ahorro de Kash y qué se puede editar mientras existe.

## Impact

- Repos afectados: `back` y `front`.
- **back:** dos columnas opcionales en los objetivos, una lectura de Kash y tres operaciones.
- **front:** formulario y tarjeta de objetivo.
- Depende de `conexion-y-avisos-kash`, archivado antes.
- Es la única parte de la integración que guarda importes de Kash en Synap: el último ahorrado y la meta de lo que el usuario vincula.
