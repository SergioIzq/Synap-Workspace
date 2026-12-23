## Context

Motivación en `proposal.md`. `ReviewReader` construye los cuatro pasos y lo usan la web y el aviso semanal. Kash da lo necesario en `GET /api/dashboard/completo`, `GET /api/notificaciones` y `GET /api/dashboard/gastos-categoria?desde&hasta`.

## Goals / Non-Goals

**Goals:**
- Que se lea en menos de un minuto y diga qué ha cambiado.

**Non-Goals:**
- Otro panel de informes: para el detalle está Kash.

## Decisions

### D1. El paso se consulta aparte y va el último
La web pide «Dinero» por separado al abrir la revisión, así que Kash no retrasa los otros cuatro pasos. Va al final porque es el único que no se resuelve en Synap.

*Alternativa:* incluirlo en la consulta actual. Obligaría a esperar a Kash para ver la bandeja.

### D2. Últimos 7 días, no la semana natural
Se comparan los 7 días que acaban hoy con los 7 anteriores. Con la semana natural, quien revisa el miércoles compararía tres días con siete. Son dos lecturas del mismo endpoint, que suma Synap.

### D3. Qué es un «punto por revisar»
Cuentas que quedarán en negativo, presupuestos superados, categorías al alza y subidas de precio. Los próximos cargos y las comparaciones informan, pero no cuentan. Si no hay puntos, el paso lo dice. Las categorías al alza son las que Kash ya señala en el ritmo del mes: Synap no fija otro umbral.

### D4. El aviso no espera ni lleva importes
El aviso semanal lee Kash con un máximo de 5 segundos. Si falla, se envía sin la línea de dinero. Lleva solo el número de puntos, así que no depende del ajuste del briefing.

## Risks / Trade-offs

- [Cuatro lecturas de Kash por revisión] → Se hacen a la vez y una revisión es semanal. Si falla una, el paso se da por no disponible: medio resumen confunde.
- [Un gasto anual distorsiona la comparación] → Se muestran las categorías que más cambian, para que se vea la causa.

## Migration Plan

Sin cambios en la base de datos. Primero el back, que añade una consulta nueva, y después el front.
