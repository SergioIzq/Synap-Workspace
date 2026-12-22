## MODIFIED Requirements

### Requirement: Las credenciales del calendario nunca se revelan
Las credenciales de una conexión de calendario (el usuario y la contraseña CalDAV) SHALL guardarse cifradas, SHALL usarse solo para leer los calendarios de su propietario y para escribir en ellos los bloques de tiempo que él pide (spec `bloques-de-tiempo`), y no SHALL devolverse en ninguna respuesta de la API ni aparecer en ningún registro. El estado de la conexión SHALL exponer solo el proveedor, la cuenta o el usuario conectado, desde cuándo, y si la conexión necesita volver a conectarse.

#### Scenario: Estado de la conexión
- **WHEN** un usuario con un calendario conectado consulta su configuración
- **THEN** ve el proveedor, la cuenta conectada, desde cuándo y si funciona, pero nunca una contraseña

#### Scenario: Credenciales aisladas entre usuarios
- **WHEN** se leen eventos para un usuario
- **THEN** se usan solo las credenciales de ese usuario, y nunca se leen ni se muestran eventos de otro

### Requirement: Synap guarda una copia sincronizada de los eventos
El sistema SHALL guardar una copia de los eventos de cada calendario activo de la conexión de un usuario, tal como los da el servidor, y SHALL mantenerla al día trayendo solo lo que cambió desde la sincronización anterior cuando el servidor lo permita. SHALL sincronizar cada 15 minutos las conexiones que no necesitan reconectarse, al conectar, al activar un calendario, cuando el usuario lo pide y antes de construir un briefing. Nunca SHALL haber dos sincronizaciones del mismo usuario a la vez, y un servidor lento no SHALL retrasar la sincronización de otros usuarios. Cada calendario SHALL actualizarse entero o no actualizarse: un fallo a medias SHALL dejar su copia como estaba. Lo que el servidor cambia o borra SHALL prevalecer sobre la copia. La sincronización SHALL ser de solo lectura: nunca SHALL crear, cambiar ni borrar nada en el servidor. Lo único que Synap escribe en el servidor SHALL ser los bloques de tiempo que pide el usuario (spec `bloques-de-tiempo`), que SHALL reflejarse en la copia al momento y nunca a la vez que una sincronización del mismo usuario.

#### Scenario: Evento nuevo en el servidor
- **WHEN** el usuario añade un evento en su servidor CalDAV
- **THEN** aparece en la copia, como tarde, en la siguiente sincronización periódica

#### Scenario: Evento borrado en el servidor
- **WHEN** el usuario borra un evento en su servidor
- **THEN** desaparece de la copia en la siguiente sincronización

#### Scenario: Calendario borrado en el servidor
- **WHEN** un calendario copiado deja de existir en la cuenta
- **THEN** se borra de Synap con sus eventos en la siguiente sincronización

#### Scenario: Sincronización ya en curso
- **WHEN** se pide una sincronización mientras otra del mismo usuario está en marcha
- **THEN** no se lanza una segunda y la que está en curso termina

#### Scenario: El calendario no se modifica
- **WHEN** Synap sincroniza el calendario de un usuario
- **THEN** ningún evento del servidor se crea, se cambia ni se borra

#### Scenario: Bloque reservado entre sincronizaciones
- **WHEN** un usuario reserva un bloque de tiempo y después se sincroniza su calendario
- **THEN** el bloque sigue en la copia una sola vez
