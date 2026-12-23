## 1. Frontend (front)

- [x] 1.1 Permiso del asistente en los ajustes de Kash, con la advertencia sobre Groq, y sus tests
- [x] 1.2 Acción «Finanzas consultadas» en la conversación, sin importes y conservada al recargar, con tests
- [x] 1.3 Revisar a 375px, en escritorio, con teclado y en los dos temas, y `npm run build` en verde

## 2. Backend (back)

- [x] 2.1 Permiso del asistente con su migración, desactivado por defecto, con tests
- [x] 2.2 Lecturas de la situación general y del gasto por categoría, con ejemplos anonimizados de Kash y tests de fallo y forma inesperada
- [x] 2.3 `get_finances`, con tests de situación general, periodo, categoría, etiqueta, categoría desconocida, sin gasto y periodo que no se entiende
- [x] 2.4 Previsión con un importe, con tests de cuenta que aguanta, que queda en negativo, que ya lo estaba e importe no válido
- [x] 2.5 Ofrecer la herramienta solo con conexión y permiso, e instrucciones para cada caso, con tests
- [x] 2.6 Medir los tokens añadidos por petición y ajustarlos al tope del diseño
- [x] 2.7 `dotnet build Synap.slnx` y tests del back y del servicio de IA en verde

## 3. Comprobación con Groq real (back)

- [ ] 3.1 Con clave y cuenta reales, hacer diez preguntas variadas, comparar cada cifra con Kash y anotar los fallos
