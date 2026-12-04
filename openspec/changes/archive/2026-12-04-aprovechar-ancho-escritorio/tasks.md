## 1. Frontend (front)

- [x] 1.1 Configuración: quitar el `max-width` y las dos columnas fijas, una sola lista de tarjetas en columnas 1/2/3 por container query (~720 y ~1200 px de contenido) con `break-inside: avoid` y anclajes intactos; verificar a 1100 px (2 columnas), con 1300 px de contenido (3) y a 375 px (1)
- [x] 1.2 Asistente a toda la altura: conversación con desplazamiento propio, formulario de pregunta al pie y columna centrada de ~1000 px, conservando el desplazamiento al final al llegar respuesta; verificar sin conversación (cuadro abajo), con una conversación larga y a 375 px
- [x] 1.3 Recordatorios: formulario a un lado (fijo al desplazar) y lista al otro por container query; verificar a 1440 px y a 375 px
- [x] 1.4 Detalle de tarea en dos columnas: título, descripción y checklist en la principal; estado, prioridad, fecha límite, recordatorios, mover y borrar en la lateral; verificar a 1440 px y a 375 px
- [x] 1.5 Detalle de nota: contenido a lo ancho con tipo y fechas, elemento, etiquetas y enlace en columna lateral, relacionadas debajo a todo el ancho; verificar en lectura y en edición a 1440 px y a 375 px
- [x] 1.6 Ámbitos y página de elemento sin `max-width`, ocupando toda la zona de detalle; verificar a 1600 px junto al árbol
- [x] 1.7 Build del repo en verde (`npm run build`) y tests (`npm test`), ajustando los tests de componente que dependan del orden del marcado
