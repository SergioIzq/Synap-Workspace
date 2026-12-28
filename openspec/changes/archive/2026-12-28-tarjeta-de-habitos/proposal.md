Seguimiento: SergioIzq/Synap-Workspace#140

## Why

La tarjeta de un hábito recién creado dice «undefined%», enseña ocho semanas de cuadros vacíos y esconde la acción más frecuente, marcar hoy, en un cuadro sin texto. El primer contacto con un hábito parece un error.

## What Changes

- **[FRONT]** El porcentaje deja de mostrar «undefined%»: un hábito sin días transcurridos dice que aún no tiene datos.
- **[FRONT]** Botón **«Marcar hoy»** en cada tarjeta, o «Hoy no toca» si el hábito no está programado ese día.
- **[FRONT]** La **semana en curso** se ve en grande, a todo el ancho de la tarjeta y con iconos además del color.
- **[FRONT]** El **historial** queda plegado y empieza en la semana en que se creó el hábito.
- **[FRONT]** Editar, archivar y borrar pasan a un menú.

## Scope

- Las tarjetas de hábitos activos de la página «Hábitos».
- La lectura de los campos nulos de la API de hábitos.

## Non-goals

- Cambiar la API, el cálculo de rachas o los días que se pueden marcar.
- La sección de hábitos de «Hoy».
- Hora y duración de un hábito, y su aparición en «Calendario» y «Planificar» (SergioIzq/Synap-Workspace#141).

## Capabilities

### New Capabilities

Ninguna.

### Modified Capabilities

- `habitos`: qué muestra la tarjeta de un hábito y cómo se marca el día desde ella.

## Impact

- Repos afectados: `front`.
- **front:** servicio de hábitos, tarjeta y cuadrícula de la página «Hábitos». Sin dependencias nuevas ni cambios en la API.
