## Context

Los colores propios viven en `styles.scss` (`--synap-*`) y el resto sale de los tokens de PrimeNG Aura, con `.app-dark` para el tema oscuro. Cada página define sus estilos, sus tamaños (unos 30 distintos en la app) y su ancho máximo. El árbol de Ámbitos se diseñó para el panel lateral oscuro y conserva sus colores (`--synap-nav-text`), casi blancos, sobre una tarjeta blanca.

La consulta `GET /api/today` ya da todo lo que necesita la nueva «Hoy». El presupuesto de estilos por componente es de 8 kB como máximo.

## Goals / Non-Goals

**Goals:**
- Que una página nueva salga coherente sin decidir tamaños, colores ni cabecera.
- Que el cambio se pueda revisar por partes: base, menú, «Hoy», «Notas» y resto.

**Non-Goals:**
- Una biblioteca de componentes propia. Se sigue usando PrimeNG.

## Decisions

### D1. Tokens en `styles.scss` y preset de Aura

- **Paleta (claro / oscuro):** fondo `#eeeef6` / `#131122`, superficie `#ffffff` / `#1e1b33`, tinta `#1b1838` / `#eeedf8`, texto secundario `#5d5a78` / `#a9a6c4`, línea `#dcdbe9` / `#322e4d`, marca `#4f46e5` / `#8f88ff`, hora actual `#ad4a06` / `#ffa05c`, vencido `#c4314b` / `#ff8295`. Son valores de partida: si un par no llega al contraste de la spec, se ajusta.
- **Superficies, texto y primario** se definen en el preset de Aura para que diálogos, campos y menús cambien a la vez que las páginas. No se sobrescriben clases `.p-*` página a página.
- **Escala de letra:** seis tamaños como `--synap-text-*`: 13, 14, 16, 18, 24 y 46 px (38 en móvil). Los tamaños actuales se llevan al más cercano. Los campos siguen a 16 px en móvil, porque iOS amplía los menores.
- **Radios:** control 10 px, tarjeta 16 px y píldora.
- *Alternativa descartada, cambiar de fuente:* Plus Jakarta Sans ya está instalada y con tamaño y peso da carácter suficiente.

### D2. Color de ámbito legible

Los 11 colores de `AREA_COLORS` no sirven como texto: el ámbar sobre blanco no llega a 4,5:1. Cada uno gana una variante para texto y trazo en claro y otra en oscuro, junto al resto de datos del color: `areaTone()` devuelve `light-dark(claro, oscuro)`, así hay una sola lista y un test la recorre. Los rellenos usan el mismo tono, así que `areaHex` desaparece.

Los calendarios traen un color libre del servidor. Sobre él, el texto será blanco o negro según su luminancia (con la tinta algunos tonos medios no llegan a 4,5:1), con una función pura. En la línea de tiempo el título va debajo de la barra, no encima.

- *Alternativa descartada, `color-mix` con la tinta para todos:* no garantiza el contraste con cualquier color.

Un test recorre la paleta en ambos temas y comprueba los mínimos.

### D3. Cabecera como componente

`app-page-header` con título, texto de apoyo y contenido proyectado para las acciones. Pinta el `h1`; las secciones de página bajan a `h2`. El relleno y el ancho máximo pasan a `app-shell`: 1320 px, y sin límite en Calendario, Ámbitos y Asistente, que gestionan su espacio. El detalle de nota y el de tarea conservan su título propio como `h1`.

### D4. Menú

- Una sola lista de grupos alimenta el panel lateral y la hoja «Más», que omite las secciones con pestaña. Sustituye a `mainNav`, `sideNav`, `tabNav` y `moreNav`. La paleta de búsqueda toma de ella sus destinos, hoy incompletos.
- El panel usa el fondo de la página y la entrada activa, la superficie. Desaparecen el degradado y la sombra.
- La cabecera móvil toma el color de fondo. `THEME_COLOR`, `index.html` y el manifest cambian a la vez, o la barra de estado de iOS no casa con ella.
- «Crear» es un `p-menu`. «Nota» navega a `/app/notes?compose=1`. «Tarea» abre un diálogo con título y el selector de elemento existente, y llama al `TaskService` actual. Si la página visible muestra tareas, las recarga.

### D5. Línea de tiempo

- **Cálculo en una función pura** (`day-thread.ts`): recibe eventos, recordatorios, día y hora actual, y devuelve el rango de horas, la posición y el ancho en porcentaje, el carril de cada elemento y si ha terminado. Lleva los tests: solapes, madrugada, cruce de medianoche, todo el día y cambio de hora.
- **Carriles:** cada elemento va al primer carril libre. Se reserva un ancho mínimo para que quepa el título, así que dos eventos cortos seguidos también se separan.
- **DOM:** una lista ordenada por hora, colocada con CSS en escritorio y en flujo normal en móvil. No hay dos plantillas.
- **Hora actual:** un temporizador por minuto, y al volver a la pestaña. Solo se pinta si el día de la vista es el del navegador. Si el día ha cambiado, se recarga la vista.
- *Alternativa descartada, FullCalendar en vista de día:* es una cuadrícula vertical, pesa más y no da esta forma.

### D6. «Hoy»

La casilla de completar pasa a la izquierda, con el color del ámbito. «Para mañana» se mantiene como botón con texto en la fila: visible al pasar el ratón o enfocar en escritorio y siempre visible en táctil. El selector de ámbito pasa a píldoras; si no caben, se desplazan dentro de su fila. La prioridad solo se escribe cuando es alta; las demás quedan en el detalle.

### D7. Mosaico de notas

`columns` de CSS con `break-inside: avoid`: sin JavaScript ni alturas calculadas. El orden baja por cada columna. Se retira la animación escalonada de la lista, que ya dejó notas ocultas en el pasado. Los filtros de estado y etiqueta se agrupan en un `p-popover` con su contador.

- *Alternativa descartada, `grid` con masonry:* no está disponible en todos los navegadores.

## Risks / Trade-offs

- [Toca todas las pantallas y puede romper alguna] → Orden de tareas por partes y revisión de cada página en claro, oscuro, 1440 px y 375 px.
- [El orden por columnas puede leerse como desorden] → Son como mucho tres columnas y cada tarjeta muestra su antigüedad.
- [La app instalada conserva el color de barra antiguo hasta actualizarse] → `AppUpdateService` ya aplica las versiones nuevas; en iOS puede exigir reabrirla.
- [La línea se satura con muchos eventos] → La consulta ya limita cada sección; los carriles crecen hacia abajo.

## Migration Plan

Solo front, sin datos que migrar. Se despliega con la PR `develop → main`. Para volver atrás, se revierte la PR del front.
