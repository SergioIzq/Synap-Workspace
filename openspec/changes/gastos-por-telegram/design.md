## Context

Motivación en `proposal.md`. `TelegramCaptureService` clasifica cada mensaje con una sola consulta a Groq y crea al momento la tarea o la nota, con botones para corregir. En Kash, `POST /api/gastos` exige concepto, categoría, cuenta y forma de pago, y `GET /api/gastos/habituales` devuelve las combinaciones completas que se repiten al menos dos veces.

## Goals / Non-Goals

**Goals:**
- Apuntar un gasto habitual con un mensaje y un toque.
- Que nunca se cree un gasto sin confirmar ni dos veces.

**Non-Goals:**
- Cubrir el alta completa de Kash.

## Decisions

### D1. Confirmar antes, no deshacer después
Una nota equivocada se deshace sin más; un gasto altera saldos y presupuestos. El bot muestra la propuesta con «Apuntar», «Cambiar concepto», «Es una nota» y «Descartar». Además, así el token no necesita permiso para borrar.

### D2. El clasificador gana un tipo, sin más consultas
Con el permiso activo, la clasificación admite `gasto`, con importe, fecha y concepto tal como los dice el mensaje. Es un gasto solo si ya ha ocurrido: «pagar el seguro, 300 €» sigue siendo una tarea. Sin permiso, el clasificador ni conoce el tipo. Un importe ausente, no positivo, con más de 2 decimales o en otra moneda deja el mensaje como nota.

### D3. El resto sale de los habituales
Synap compara el concepto del mensaje con los nombres de los habituales, sin mayúsculas ni tildes. Con coincidencia usa la combinación más repetida. Sin ella ofrece los 6 más usados para elegir. No se envía a Groq la lista de conceptos ni se crean conceptos nuevos: un modelo creando catálogos los llenaría de duplicados. Si no hay habituales, lo dice y enlaza al alta rápida de Kash.

### D4. Propuesta con estado, para crear una sola vez
Una tabla `expense_drafts` guarda la propuesta, única por chat y mensaje, con estado `pendiente`, `enviando`, `creado`, `dudoso` o `descartado`. Pasar de `pendiente` a `enviando` es una actualización condicionada en la base de datos: la segunda pulsación no encuentra nada que enviar.

Kash no ofrece una clave de idempotencia. Si la petición se corta sin respuesta, la propuesta queda `dudosa`: el bot pide comprobarlo en Kash y no reintenta. Si Kash la rechaza de forma clara, vuelve a `pendiente`. Una propuesta que siga en `enviando` tras un reinicio se trata como dudosa.

Al terminar se borran importe y textos de la propuesta, y queda solo el estado. Una pendiente caduca a los 7 días.

### D5. Aviso de posible duplicado
Al proponer, Synap mira si Kash ya tiene un gasto de ese importe en esa fecha y lo dice, sin impedir confirmar: dos cafés iguales son posibles. El caso del banco que llega después lo resuelve Kash con su emparejado, y por eso la propuesta siempre muestra la cuenta.

### D6. Escritura separada de la lectura
El cliente de Kash gana una única operación de escritura, que solo usa la confirmación. El permiso es aparte y está desactivado por defecto. Synap no puede comprobar por adelantado si el token deja escribir: un 403 al confirmar deja la propuesta pendiente y explica qué token hace falta.

## Risks / Trade-offs

- [Un gasto que se toma por nota] → Es el fallo barato: nada se pierde. Ante la duda, nota.
- [Una tarea con importe que se toma por gasto] → No se crea nada sin confirmar, y «Es una nota» conserva el texto.
- [La transcripción de voz cambia el importe] → El importe se ve antes de confirmar.
- [Conceptos usados una sola vez] → No están en los habituales; se elige otro o se usa Kash.

## Migration Plan

1. Kash ofrece un token que permite crear gastos.
2. Se despliega el servicio de IA, después el back (la migración crea una tabla y una columna) y por último el front.

Para volver atrás basta con la versión anterior; los gastos creados siguen en Kash.
