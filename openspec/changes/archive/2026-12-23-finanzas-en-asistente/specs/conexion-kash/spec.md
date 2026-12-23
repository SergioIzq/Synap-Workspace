## ADDED Requirements

### Requirement: Permiso del asistente para leer Kash
El usuario conectado SHALL poder permitir y retirar que el asistente lea sus finanzas. SHALL estar desactivado por defecto, también para quien ya estaba conectado, y el ajuste SHALL advertir de que los datos consultados se envían a Groq con la clave del usuario. Retirarlo SHALL tener efecto en la siguiente pregunta. Desconectar Kash SHALL retirarlo.

#### Scenario: Desactivado por defecto
- **WHEN** un usuario conecta Kash
- **THEN** el asistente no puede leer sus finanzas hasta que lo permita

#### Scenario: Retirar el permiso
- **WHEN** un usuario retira el permiso y hace otra pregunta sobre su dinero
- **THEN** no se lee Kash para responderla
