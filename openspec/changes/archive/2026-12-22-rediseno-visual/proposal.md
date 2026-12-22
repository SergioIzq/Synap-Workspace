Seguimiento: SergioIzq/Synap-Workspace#97

## Why

La web funciona, pero se ve plana y cuesta orientarse: el menú es una lista de diez secciones con el mismo peso, «Hoy» pinta igual una reunión, una tarea vencida y un hábito, y los colores de los ámbitos apenas se ven. En tema claro, además, hay textos ilegibles, como los nombres del árbol de Ámbitos.

## What Changes

- **[FRONT]** **Textos legibles** en tema claro y oscuro, empezando por el árbol de Ámbitos y los controles del menú.
- **[FRONT]** **Base visual común**: una escala de letra, una paleta y una misma cabecera para todas las páginas.
- **[FRONT]** **Menú agrupado** en «Mi día», «Lo que sé» y «Organizar», con fondo neutro y un botón «Crear» para nota o tarea.
- **[FRONT]** **El color es el ámbito**: tiñe las casillas, el nombre del elemento y los eventos.
- **[FRONT]** **«Hoy» como línea de tiempo**: eventos y recordatorios sobre el día, con la hora actual y un resumen en una frase; debajo, tareas en una columna y hábitos y nota rescatada en otra.
- **[FRONT]** **Notas en mosaico**, donde texto, código y enlace se distinguen por su forma, con los filtros en una sola fila en escritorio.
- **[FRONT]** El resto de páginas adopta la base común sin cambiar lo que hacen.

## Scope

- Estilos globales, tema de PrimeNG, navegación de escritorio y hoja «Más» del móvil.
- Páginas «Hoy» y «Notas», con su nueva disposición.
- Cabecera, letra y color en Ámbitos, tareas, plantillas, Hábitos, Diario, Bandeja, Revisión semanal, Recordatorios, Calendario, Asistente, Configuración y acceso.

## Non-goals

- Cambios en la API, en los datos o en la consulta «Hoy».
- Cambiar el logotipo, los iconos de la app o la fuente.
- Cambiar las pestañas y el «+» de la barra inferior del móvil.
- Reordenar el contenido de las páginas que no sean «Hoy» y «Notas».
- Arrastrar o crear eventos desde la línea de tiempo.
- Temas o colores de interfaz a elección del usuario.

## Capabilities

### New Capabilities

Ninguna.

### Modified Capabilities

- `web-experience`: navegación agrupada y botón «Crear»; se añaden legibilidad, cabecera común, color por ámbito y notas en mosaico.
- `vista-hoy`: la página «Hoy» pasa de una lista de secciones a línea de tiempo y dos columnas.

## Impact

- Repos afectados: `front`.
- **front:** `styles.scss`, preset de PrimeNG, `ThemeService`, `app-shell`, páginas de `today` y `notes`, y estilos del resto de páginas.
- **Riesgo:** toca todas las pantallas; se revisan una a una en claro, oscuro y a 375px.
- Sin dependencias nuevas.
