## 1. Frontend (front)

### Base

- [x] 1.1 Corregir los colores del árbol de Ámbitos en tema claro, con el nombre, los pendientes y el nodo activo legibles
- [x] 1.2 Tokens de color, letra y radio en `styles.scss` y preset de Aura, en claro y oscuro
- [x] 1.3 Variantes legibles de los colores de ámbito y texto sobre color de calendario, con test de contraste de toda la paleta en ambos temas
- [x] 1.4 Componente de cabecera de página, y ancho y relleno comunes en `app-shell`

### Navegación

- [x] 1.5 Lista única de grupos para el panel lateral, la hoja «Más» y la paleta de búsqueda, con test de que ninguna sección falta
- [x] 1.6 Panel lateral neutro y agrupado, con desplazamiento propio en ventanas bajas
- [x] 1.7 Botón «Crear» con «Nota» y «Tarea», y diálogo de tarea con sus casos sin ámbitos y de error, con tests
- [x] 1.8 Cabecera móvil, `THEME_COLOR`, `index.html` y manifest con el color nuevo

### Hoy

- [x] 1.9 Función pura de la línea de tiempo con tests (rango, solapes, madrugada, medianoche, todo el día, terminados y cambio de hora)
- [x] 1.10 Componente de la línea de tiempo: escritorio, lista en móvil, hora actual, avisos de sincronización y de elementos que faltan
- [x] 1.11 Frase de resumen con tests de singular, plural y casos sin nada pendiente
- [x] 1.12 Página en dos columnas, filas con casilla del color del ámbito, «Para mañana» y filtro en píldoras

### Notas

- [x] 1.13 Tarjetas distintas para texto, código y enlace, con tipo, estado y antigüedad
- [x] 1.14 Mosaico por columnas, sin animación escalonada y con deslizar para borrar en móvil
- [x] 1.15 Búsqueda y filtros en una fila, con el número de filtros activos, con tests

### Resto de páginas

- [x] 1.16 Ámbitos, página de elemento, detalle de tarea y plantillas
- [x] 1.17 Hábitos, Diario, Bandeja y Revisión semanal
- [x] 1.18 Recordatorios, Calendario y Asistente
- [x] 1.19 Detalle de nota, Configuración, paleta de búsqueda, acceso y página no encontrada

### Cierre

- [x] 1.20 Retirar los tokens y tamaños de letra que ya no se usan
- [x] 1.21 Revisar cada página en claro y oscuro, a 1440px y 375px, con teclado y con movimiento reducido
- [x] 1.22 Tests en verde y `npm run build` sin superar los presupuestos de tamaño
