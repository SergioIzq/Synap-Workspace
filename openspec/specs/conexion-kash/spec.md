# conexion-kash Specification

## Purpose
Permite al usuario conectar su cuenta de Kash, su aplicación de finanzas personales, para que Synap le muestre lo que su dinero necesita de él sin guardar una copia de sus finanzas.

## Requirements

### Requirement: Conectar Kash con un token personal
Un usuario autenticado SHALL poder conectar su cuenta de Kash con un token personal creado en Kash. El sistema SHALL comprobar el token con Kash antes de guardarlo, y SHALL guardarlo cifrado y asociado solo a ese usuario. Un token rechazado, o que no se ha podido comprobar, no SHALL guardarse ni sustituir al anterior, y el mensaje SHALL distinguir los dos casos. Cada usuario SHALL tener como máximo una conexión; conectar de nuevo SHALL sustituirla. Si el despliegue no tiene Kash configurado, la conexión no SHALL ofrecerse.

#### Scenario: Token válido
- **WHEN** un usuario envía un token que Kash acepta
- **THEN** la conexión queda guardada y su estado es «conectado»

#### Scenario: Token rechazado
- **WHEN** un usuario ya conectado envía un token que Kash rechaza
- **THEN** recibe un mensaje en español que lo dice y la conexión anterior sigue funcionando

#### Scenario: Kash no responde
- **WHEN** un usuario envía un token y Kash no responde
- **THEN** no se guarda y el mensaje dice que no se ha podido comprobar y que lo intente más tarde

#### Scenario: Kash sin configurar
- **WHEN** el despliegue no tiene la dirección de Kash
- **THEN** Configuración no ofrece conectar Kash y el resto de Synap funciona igual

### Requirement: El token de Kash nunca se revela
El sistema no SHALL devolver el token en ninguna respuesta ni escribirlo en los registros. SHALL mostrar solo si hay conexión, sus últimos cuatro caracteres, cuándo se conectó y si hay que reconectar. Los registros tampoco SHALL contener importes, conceptos ni nombres de cuentas.

#### Scenario: Consultar el estado
- **WHEN** un usuario conectado consulta su conexión
- **THEN** ve su estado y los últimos cuatro caracteres, nunca el token completo

#### Scenario: Fallo registrado
- **WHEN** falla una lectura de Kash
- **THEN** el registro contiene el usuario y el motivo, sin token ni datos financieros

### Requirement: Leer los avisos de Kash
Para un usuario conectado, el sistema SHALL obtener de Kash, para su día local: los cargos programados de hoy que aún no han pasado y los de mañana; las cuentas que con lo programado quedarán en negativo en los próximos 30 días, con el primer día en que ocurre; los presupuestos mensuales cuyo gasto supera su límite; y las subidas de precio de cargos mensuales. Los importes SHALL ser los que da Kash. El sistema no SHALL guardar estos datos ni modificar nada en Kash.

#### Scenario: Cargo de mañana y cuenta en riesgo
- **WHEN** Kash tiene un cargo de 340 € mañana que deja una cuenta en negativo
- **THEN** los avisos incluyen el cargo con su importe y la cuenta con el primer día en negativo

#### Scenario: Cargo ya pasado
- **WHEN** un cargo de hoy tenía una hora que ya ha pasado para el usuario
- **THEN** no aparece entre los avisos

#### Scenario: Presupuesto en el límite
- **WHEN** lo gastado en una categoría es exactamente su presupuesto
- **THEN** no aparece como superado

### Requirement: Un Kash que no responde no rompe nada
Si Kash falla, tarda demasiado o devuelve algo que no se entiende, lo demás de Synap SHALL seguir funcionando y no SHALL mostrarse ningún dato financiero supuesto. Si Kash rechaza el token, la conexión SHALL quedar marcada como pendiente de reconectar hasta que una lectura funcione o se conecte de nuevo.

#### Scenario: Token revocado en Kash
- **WHEN** el usuario revoca en Kash el token que usa Synap y Synap intenta leer
- **THEN** la conexión aparece como pendiente de reconectar

#### Scenario: Caída temporal
- **WHEN** Kash no responde una vez y después sí
- **THEN** la conexión no pide reconectar y los avisos vuelven solos

### Requirement: Desconectar Kash
El usuario SHALL poder desconectar Kash en cualquier momento. El sistema SHALL borrar el token y dejar de leer Kash desde ese momento. Borrar un usuario SHALL borrar su conexión.

#### Scenario: Desconectado
- **WHEN** un usuario desconecta Kash
- **THEN** el token deja de existir en Synap y ni «Hoy» ni el briefing muestran dinero

### Requirement: La conexión nunca cruza usuarios
La conexión de un usuario SHALL usarse solo para mostrarle datos a él.

#### Scenario: Otro usuario
- **WHEN** un usuario sin conexión consulta sus avisos mientras otro sí está conectado
- **THEN** no recibe ningún dato y su estado es «sin conectar»

### Requirement: [FRONT] Ajustes de Kash en Configuración
La página de Configuración SHALL permitir conectar Kash indicando que el token se crea en Kash y que debe ser de solo lectura, ver el estado, reconectar, desconectar con confirmación y activar o desactivar los avisos en el briefing, con la advertencia de que entonces los importes se envían por Telegram.

#### Scenario: Conectar
- **WHEN** un usuario pega un token válido y guarda
- **THEN** ve «Conectado» y el campo queda vacío

#### Scenario: Reconectar
- **WHEN** la conexión está pendiente de reconectar
- **THEN** Configuración lo indica y permite pegar un token nuevo

### Requirement: Permiso del asistente para leer Kash
El usuario conectado SHALL poder permitir y retirar que el asistente lea sus finanzas. SHALL estar desactivado por defecto, también para quien ya estaba conectado, y el ajuste SHALL advertir de que los datos consultados se envían a Groq con la clave del usuario. Retirarlo SHALL tener efecto en la siguiente pregunta. Desconectar Kash SHALL retirarlo.

#### Scenario: Desactivado por defecto
- **WHEN** un usuario conecta Kash
- **THEN** el asistente no puede leer sus finanzas hasta que lo permita

#### Scenario: Retirar el permiso
- **WHEN** un usuario retira el permiso y hace otra pregunta sobre su dinero
- **THEN** no se lee Kash para responderla
