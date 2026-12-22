## 1. Backend (back)

- [x] 1.1 `AgentClaimSignals`: señales por tipo en la pregunta y en la respuesta, con tests de frases reales en español e inglés, sin tildes, y de respuestas normales que no deben activarla
- [x] 1.2 Comprobar solo con señal y sin la acción de ese tipo, con tests que cuenten las peticiones de un saludo, una búsqueda, una acción hecha, una anunciada y no hecha, y una lectura de calendario o diario con recordatorio falso
- [x] 1.3 Aclaración fija cuando no quedan peticiones o falla la clasificación, con tests de ambos casos con y sin otras acciones hechas
- [x] 1.4 Servicio de IA: consumo, límites y `retry_after` en `/step` y `/ask`, con tests de cabeceras presentes, ausentes y con duraciones como `2m59.56s`
- [x] 1.5 Tabla `ai_usage` con su migración y la suma por pregunta, con tests de dos preguntas simultáneas, cambio de día en la zona del usuario, fallo al guardar y borrado de límites al cambiar la clave
- [x] 1.6 Espera y repetición única ante el límite, y mensaje con el momento de reintentar, con tests de espera corta, larga, segunda vez y cancelación
- [x] 1.7 `GET /api/settings/ai-usage`, con tests de sin consumo, límite caducado, aislamiento entre usuarios y acceso sin sesión
- [ ] 1.8 `dotnet build Synap.slnx` y tests del back y del servicio de IA en verde

## 2. Frontend (front)

- [x] 2.1 Modelo y servicio del consumo, con tests
- [x] 2.2 Sección de consumo en Configuración, con tests de sin clave, sin consumo, con y sin peticiones restantes, y fallo al cargar
- [x] 2.3 Revisar a 375px, en escritorio, con teclado y en los dos temas, y `npm run build` en verde

## 3. Comprobación con Groq real (back)

- [ ] 3.1 Con una clave real, comprobar que un saludo gasta una petición y una pregunta con una búsqueda dos, y que las cifras cuadran con la consola de Groq
