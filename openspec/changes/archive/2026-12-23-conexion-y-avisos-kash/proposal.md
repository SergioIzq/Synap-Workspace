Seguimiento: SergioIzq/Synap-Workspace#114

## Why

Kash ya sabe qué se cobra mañana, qué cuenta va a quedar en negativo y qué presupuesto se ha superado, pero solo sirve si se abre Kash. El briefing y «Hoy» son lo que se mira cada mañana, y no dicen nada de dinero.

## What Changes

- **[BACK]** El usuario **conecta su Kash** con un token personal, que se comprueba antes de guardarse y se guarda cifrado.
- **[BACK]** Synap **lee los avisos de Kash** al momento: cargos de hoy y mañana, cuentas que quedarán en negativo, presupuestos superados y subidas de precio.
- **[BACK]** El **briefing** los incluye si el usuario lo activa.
- **[FRONT]** **«Hoy»** los muestra en una sección propia, y Configuración permite conectar, ver el estado y desconectar.

## Scope

- Una conexión por usuario, de solo lectura.
- Los cuatro avisos que Kash ya calcula, con enlace a Kash.
- Que un fallo de Kash no retrase ni rompa «Hoy» ni el briefing.

## Non-goals

- Guardar en Synap movimientos, saldos o avisos.
- Escribir en Kash.
- Inversiones: su valor actual solo se calcula en la web de Kash, no en su API.
- Recomendaciones financieras.
- Cambiar Kash desde este change.

## Capabilities

### New Capabilities

- `conexion-kash`: conectar y desconectar Kash, y leer sus avisos.

### Modified Capabilities

- `briefing`: sección de dinero opcional y cuándo basta para enviar el briefing.
- `vista-hoy`: sección «Dinero».

## Impact

- Repos afectados: `back` y `front`.
- **back:** cliente HTTP de Kash, credencial cifrada con la clave maestra actual, una migración y la variable `Kash__BaseUrl`, que se añade también a `docker-compose.yml` y `.env.example` de este repo.
- **front:** ajustes de Kash y sección en «Hoy».
- **Requisito previo, en Kash-Workspace:** varios tokens con nombre y de solo lectura. Hoy cada usuario tiene uno, con acceso total, y crear otro invalida el del Atajo de iPhone.
- Es la base de `finanzas-en-asistente`, `dinero-en-revision-semanal`, `objetivos-con-ahorro-kash` y `gastos-por-telegram`.
