## 1. Backend (back)

- [x] 1.1 Confirmar que Kash ofrece en producción tokens con nombre y de solo lectura, y guardar un ejemplo anonimizado de la respuesta de avisos para los tests
- [x] 1.2 Conexión con Kash por usuario con su migración, con tests de cifrado, unicidad y borrado con el usuario
- [x] 1.3 Cliente de lectura de Kash, con tests de respuesta correcta, 401, 5xx, tiempo agotado, forma inesperada y redirección no seguida
- [x] 1.4 Conectar, consultar estado, cambiar el ajuste del briefing y desconectar, con tests de token no válido, Kash caído, integración sin configurar y aislamiento entre usuarios
- [x] 1.5 Avisos del día con los filtros del diseño, con tests de presupuesto justo en el límite, cargo ya pasado, cambio de día en la zona del usuario y sin avisos
- [x] 1.6 Sección de dinero en el briefing, con tests de ajuste desactivado, Kash lento, solo presupuestos, solo cargos y textos con HTML escapado
- [x] 1.7 Test de que ningún registro contiene token, importes ni conceptos
- [x] 1.8 `Kash__BaseUrl` en `docker-compose.yml`, `.env.example` y el runbook de despliegue del repo de specs
- [x] 1.9 `dotnet build Synap.slnx` y tests en verde

## 2. Frontend (front)

- [x] 2.1 Ajustes de Kash en Configuración: conectar, estado, reconectar, incluir en el briefing y desconectar con confirmación, con tests
- [x] 2.2 Sección «Dinero» en «Hoy», cargada aparte, con tests de sin conexión, sin avisos, fallo, reconexión y filtro por ámbito
- [x] 2.3 Revisar a 375px, en escritorio, con teclado y en los dos temas, y `npm run build` en verde

## 3. Comprobación con Kash real (back)

- [x] 3.1 Con una cuenta real, comparar los avisos de Synap con la campana de Kash, incluida la hora de los cargos
