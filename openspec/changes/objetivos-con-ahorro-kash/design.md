## Context

Motivación en `proposal.md`. `Goal` ya tiene valor inicial, actual, meta y unidad para los objetivos por valor. `GET /api/objetivos` de Kash devuelve cada ahorro con nombre, importe objetivo, importe ahorrado y fecha límite; si está ligado a una cuenta, lo ahorrado es su saldo.

## Goals / Non-Goals

**Goals:**
- Reutilizar el objetivo por valor: mismo progreso, misma tarjeta.

**Non-Goals:**
- Sincronización en los dos sentidos.

## Decisions

### D1. Un vínculo, no una tercera forma de medir
`Goal` gana `KashGoalId` y `KashSyncedAt`, ambos opcionales. Un objetivo vinculado sigue siendo por valor y calcula su progreso igual.

*Alternativa:* una medida «Kash». La medida no se puede cambiar después de crear, así que impediría vincular uno existente y desvincularlo.

### D2. Se guarda la última copia
El valor actual y la meta de Kash se guardan en los campos que ya existen. Así el progreso se ve al instante y también con Kash caído, con la fecha de la última actualización. Es una excepción consciente a no guardar datos de Kash, limitada a lo que el usuario vincula.

### D3. Leer no escribe: la actualización es otra petición
La web muestra lo guardado y, si hay objetivos vinculados sin conseguir, pide actualizarlos. Una sola lectura de Kash sirve para todos los del elemento. Los conseguidos no se actualizan: su valor queda como estaba.

*Alternativa:* actualizar dentro de la consulta. Haría esperar a Kash para ver el elemento.

### D4. Mientras está vinculado, manda Kash
Valor actual, meta y unidad (€) no se editan en Synap. El inicial es 0 al vincular y tampoco se edita. Título, descripción y fecha son de Synap: al crear desde Kash se proponen los suyos y después no se sobrescriben.

### D5. Vínculo roto
Si el ahorro ya no está en Kash, el objetivo conserva su último valor, lo indica y ofrece desvincular. Al desconectar Kash los vínculos se conservan sin actualizarse, para que reconectar no obligue a rehacerlos. Un fallo de red nunca se interpreta como borrado: solo cuenta una respuesta correcta sin ese ahorro.

## Risks / Trade-offs

- [Kash admite metas o importes que Synap no] → Se validan al vincular con las reglas de `Goal`, y se rechaza con un mensaje. Al actualizar, un valor no válido no sustituye al anterior.
- [El usuario conecta otra cuenta de Kash] → Los vínculos no aparecen en ella y se muestran como rotos.

## Migration Plan

La migración añade dos columnas opcionales. Primero el back y después el front. Al volver atrás, los vinculados quedan como objetivos por valor con su último dato.
