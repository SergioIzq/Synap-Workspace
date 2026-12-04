## Context

El shell (`app-shell.component`) da a `main.content` todo el ancho junto al menú, con 2rem de padding y desplazamiento propio; no limita el ancho. Cada página pone su propio `max-width` en `:host` (Configuración 760/1200 px, Ámbitos 760, elemento 960, detalle de tarea 760, detalle de nota 900, Recordatorios 46rem centrado). Notas y Calendario ya ocupan todo el ancho. El motivo está en proposal.md.

## Goals / Non-Goals

**Goals:**
- Que cada página decida su disposición por el ancho real de su contenido y no por el de la ventana.
- Cambios solo de estilos y de agrupación en plantillas; ningún cambio en stores, servicios ni API.

**Non-Goals:**
- Un sistema de rejilla o componente de maquetación compartido.
- Tocar el móvil: todas las reglas nuevas van dentro de `min-width: 768px` o de container queries que no se cumplen en móvil.

## Decisions

### D1. Container queries en lugar de media queries
Las columnas se deciden con `container-type: inline-size` en el `:host` de cada página y `@container (min-width: …)`. El ancho que importa es el del contenido (ventana menos menú y padding, y en Ámbitos además el árbol), que una media query no conoce: es justo lo que hace fallar hoy a Configuración. Angular 22 y los navegadores objetivo (PWA en Safari iOS 16+ y Chrome actual) las soportan.
Alternativa descartada: media queries con el ancho del menú restado a mano; se rompen con el maestro-detalle de Ámbitos y con cualquier cambio del menú.

### D2. Sin `max-width` fijos; límite solo al texto corrido
Se quitan los `max-width` de `:host`. Para no estirar líneas de lectura se limita solo lo que es texto corrido (descripción de tarea, cuerpo de nota en lectura, mensajes del Asistente) con `max-width` en `ch`/`rem` sobre ese bloque, no sobre la página.

### D3. Configuración en columnas CSS
Hoy son dos `.column` fijas dentro de una rejilla de 2. Se sustituyen por una sola lista de tarjetas con `columns: 1 | 2 | 3` (container queries a ~720 y ~1200 px de contenido) y `break-inside: avoid` en cada tarjeta, para que tarjetas de alturas muy distintas (IA larga, Apariencia corta) se repartan sin huecos. Los anclajes `#memoria`, `#ai`… se conservan.
Alternativa descartada: `grid` con `grid-auto-flow: dense`; deja huecos verticales con alturas tan dispares.

### D4. Asistente a toda la altura
La página pasa a ser una columna flex de altura completa: cabecera arriba, conversación con `flex: 1; overflow-y: auto` y formulario de pregunta al pie. Como `main.content` ya desplaza, el `:host` del Asistente toma la altura del contenido (`height: 100%` con `main.content` como contexto de altura, o `calc(100dvh - padding)` si el shell no lo permite) y el shell no se toca salvo que sea imprescindible. La conversación y el formulario se centran con un ancho máximo de ~1000 px. Al llegar respuesta se mantiene el desplazamiento al final como hoy.

### D5. Dos columnas en Recordatorios, detalle de tarea y detalle de nota
Rejilla `grid-template-columns: minmax(0, 1fr) <lateral>` dentro de `@container (min-width: ~900px)`; por debajo, una columna en el orden actual.
- Recordatorios: formulario de nuevo recordatorio a la izquierda (~24rem, fijo con `position: sticky`) y lista a la derecha.
- Detalle de tarea: columna principal con título, descripción y checklist; lateral (~20rem) con estado, prioridad, fecha límite, recordatorios, mover y borrar.
- Detalle de nota: hoja de contenido a la izquierda; lateral (~18rem) con tipo y fechas, elemento, etiquetas y enlace. Las notas relacionadas siguen debajo a todo el ancho.
Reordenar bloques se hace moviendo el marcado dentro de la plantilla, sin cambiar componentes ni lógica.

### D6. Ámbitos y página de elemento
Se quitan sus `max-width`; ocupan toda la zona de detalle del maestro-detalle (D7 de `ambitos-y-tareas`).

## Risks / Trade-offs

- [Tarjetas de Configuración que cambian de columna al editar y crecer] → aceptable; `break-inside: avoid` evita cortes y el reflujo es el normal de un formulario.
- [Altura del Asistente dependiente del padding del shell] → se resuelve en la página; si hiciera falta tocar el shell se limita a exponer la altura sin cambiar su aspecto.
- [Reordenar marcado en detalle de nota y tarea puede romper tests de componente que buscan por orden] → los tests buscan por texto o rol; se ajustan si fallan.

## Migration Plan

Solo front: PR a `develop` y `develop → main`. Sin datos ni API; vuelta atrás revirtiendo el merge.
