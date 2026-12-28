## Context

La API omite los campos nulos, así que `completionRate` llega ausente y `habits.page.ts` solo compara con `null`. Objetivos, diario, plantillas y ajustes ya reponen los nulos en su servicio; hábitos no.

`HabitGridComponent` pinta siempre 8 semanas en columnas de ancho fijo, y `habitDayState` da el mismo estado, `off`, a un día no programado y a uno anterior a la creación.

## Goals / Non-Goals

**Goals:**
- Corregir el origen del `undefined`, no solo el texto donde se ve.
- Reutilizar `habitDayState`, `canMarkHabitDay` y `store.setDay`.

**Non-Goals:**
- Tocar el store o la API.

## Decisions

### D1. Los nulos se reponen en `HabitService`

Una función `withNulls` completa `icon`, `color`, `archivedAt` y `completionRate` en todas las respuestas, como en `goal.service.ts`. Así el tipo `Habit` dice la verdad en toda la web.

- *Descartado:* comparar con `== null` en la plantilla. Deja el mismo fallo listo para el siguiente uso.
- *Descartado:* que la API envíe los nulos. Cambia todas las respuestas y viene del kernel compartido.

### D2. Semana y historial con la misma cuadrícula

La cuadrícula recibe las semanas que debe pintar. La tarjeta la usa dos veces: con la semana en curso, en grande, y con las anteriores dentro de «Historial». Las columnas son fracciones del ancho disponible.

- La semana va de lunes a domingo y no son «los últimos 7 días», para que cada día esté siempre en la misma columna.
- Los días anteriores que la API admite se siguen marcando desde el historial.

### D3. Estado nuevo para los días anteriores a la creación

`habitDayState` devuelve `before` para ellos y la cuadrícula los deja en blanco. `habitGridWeeks` empieza en la semana de creación, con el máximo actual de 8.

### D4. Sin datos

`completionRate` nulo equivale a «ningún día programado transcurrido», y entonces las rachas son 0. En ese caso una frase sustituye a las tres cifras.

### D5. Menú de acciones

`p-menu` emergente, que la app ya usa en la página de elemento, con las mismas confirmaciones que ahora.

## Risks / Trade-offs

- [Un lunes, marcar el domingo exige abrir el historial] → «Historial» está en la propia tarjeta; la semana fija se lee mejor el resto de días.
- [Archivar y borrar quedan a un clic más] → son acciones poco frecuentes, y se evita pulsarlas por error en móvil.
