Seguimiento: SergioIzq/Synap-Workspace#115

## Why

«¿Cuánto llevo en restaurantes?» o «¿me puedo permitir 600 € este mes?» obligan a abrir Kash, buscar el informe y echar cuentas. El asistente ya responde sobre notas, tareas y calendario, pero no sabe nada de dinero.

## What Changes

- **[BACK]** El asistente **consulta la situación financiera**: cómo va el mes, presupuestos, próximos cargos, ahorro y previsión de saldo.
- **[BACK]** El asistente **consulta el gasto de un periodo**, en total o de una categoría o etiqueta.
- **[BACK]** Ante una compra posible, **calcula cómo quedaría la previsión** de cada cuenta. No decide por el usuario.
- **[BACK]** Es un permiso aparte, **desactivado por defecto**, porque los datos pasan por Groq.
- **[FRONT]** El permiso en Configuración y la acción «Finanzas consultadas» en la respuesta.

## Scope

- Conversación global, solo lectura y con totales, sin listas de movimientos.
- Que toda cifra venga de Kash o de un cálculo de Synap, no del modelo.

## Non-goals

- Crear o cambiar nada en Kash.
- Inversiones y consejos de inversión.
- Buscar movimientos concretos.
- Usarlo desde Telegram o desde conversaciones acotadas.

## Capabilities

### New Capabilities

Ninguna.

### Modified Capabilities

- `ai-assistant`: consultar las finanzas y mostrarlo en la respuesta.
- `conexion-kash`: permiso para que el asistente las lea.

## Impact

- Repos afectados: `back` y `front`.
- **back:** una herramienta nueva, dos lecturas más de Kash y una columna para el permiso.
- **front:** un ajuste y un tipo de acción.
- Depende de `conexion-y-avisos-kash`, archivado antes.
- Coincide con `evaluar-modelos-asistente` en las instrucciones del asistente: el segundo que se aplique parte de lo que dejó el primero.
- El front se despliega antes o a la vez que el back.
