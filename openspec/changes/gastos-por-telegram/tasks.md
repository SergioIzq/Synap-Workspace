## 1. Backend (back)

- [ ] 1.1 Confirmar que Kash ofrece un token que crea gastos sin acceso total, y qué responde cuando falta el permiso
- [ ] 1.2 Tipo gasto en el clasificador, solo si se pide, con tests de gasto hecho, pago por hacer, fecha relativa, otra moneda e importe no válido
- [ ] 1.3 Permiso para apuntar gastos y propuesta con sus estados, con su migración y tests de transición, unicidad y caducidad
- [ ] 1.4 Lectura de habituales y de posibles duplicados, y creación del gasto en Kash, con tests de éxito, rechazo, sin permiso y corte sin respuesta
- [ ] 1.5 Proponer el gasto por Telegram, con tests de concepto reconocido, sin reconocer, sin habituales, Kash caído, posible duplicado y mensaje de voz
- [ ] 1.6 Botones de la propuesta, con tests de confirmar, doble pulsación simultánea, cambiar concepto, pasar a nota, descartar, caducada y chat ajeno
- [ ] 1.7 Test de que ningún registro contiene importe, concepto ni texto del mensaje
- [ ] 1.8 `dotnet build Synap.slnx` y tests del back y del servicio de IA en verde

## 2. Frontend (front)

- [ ] 2.1 Permiso para apuntar gastos en los ajustes de Kash, con qué token hace falta y aviso si no hay Telegram vinculado, con tests
- [ ] 2.2 Revisar a 375px, en escritorio, con teclado y en los dos temas, y `npm run build` en verde

## 3. Comprobación real (back)

- [ ] 3.1 Con Telegram, Groq y una cuenta de Kash de prueba, apuntar gastos escritos y dictados, y comprobar que el del banco se empareja y no se duplica
