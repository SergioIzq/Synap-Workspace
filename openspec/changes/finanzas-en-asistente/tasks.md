## 1. Frontend (front)

- [ ] 1.1 Permiso del asistente en los ajustes de Kash, con la advertencia sobre Groq, y sus tests
- [ ] 1.2 Acción «Finanzas consultadas» en la conversación, sin importes y conservada al recargar, con tests
- [ ] 1.3 Revisar a 375px, en escritorio, con teclado y en los dos temas, y `npm run build` en verde

## 2. Backend (back)

- [ ] 2.1 Permiso del asistente con su migración, desactivado por defecto, con tests
- [ ] 2.2 Lecturas de la situación general y del gasto por categoría, con ejemplos anonimizados de Kash y tests de fallo y forma inesperada
- [ ] 2.3 `get_finances`, con tests de situación general, periodo, categoría, etiqueta, categoría desconocida, sin gasto y periodo que no se entiende
- [ ] 2.4 Previsión con un importe, con tests de cuenta que aguanta, que queda en negativo, que ya lo estaba e importe no válido
- [ ] 2.5 Ofrecer la herramienta solo con conexión y permiso, e instrucciones para cada caso, con tests
- [ ] 2.6 Medir los tokens añadidos por petición y ajustarlos al tope del diseño
- [ ] 2.7 `dotnet build Synap.slnx` y tests del back y del servicio de IA en verde

## 3. Comprobación con Groq real (back)

- [ ] 3.1 Con clave y cuenta reales, hacer diez preguntas variadas, comparar cada cifra con Kash y anotar los fallos
