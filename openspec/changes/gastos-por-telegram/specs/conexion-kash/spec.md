## ADDED Requirements

### Requirement: Permiso para apuntar gastos
El usuario conectado SHALL poder permitir y retirar que Synap cree gastos en Kash a partir de sus mensajes de Telegram. SHALL estar desactivado por defecto y el ajuste SHALL explicar que hace falta un token que permita crear gastos. Sin este permiso, Synap no SHALL escribir nada en Kash. Aun con él, solo SHALL crear gastos confirmados uno a uno por el usuario, y nunca cambiar ni borrar nada. Desconectar Kash SHALL retirarlo.

#### Scenario: Desactivado por defecto
- **WHEN** un usuario conecta Kash y escribe al bot «23 € cena»
- **THEN** el mensaje se captura como hasta ahora y no se propone ningún gasto

#### Scenario: Token sin permiso de escritura
- **WHEN** un usuario confirma un gasto y Kash responde que el token no puede crearlo
- **THEN** no se crea nada, el bot explica qué token hace falta y la propuesta sigue pendiente
