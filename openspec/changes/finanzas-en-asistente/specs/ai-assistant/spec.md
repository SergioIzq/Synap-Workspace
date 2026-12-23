## ADDED Requirements

### Requirement: Consultar las finanzas desde la conversación global
Cuando el modelo del usuario admite acciones, y el usuario tiene Kash conectado y ha dado permiso al asistente, el asistente SHALL poder leer en la conversación global su situación financiera (ingresos y gastos del mes, comparación con lo habitual, presupuestos, próximos cargos, ahorro y previsión de saldo a 30 días) y lo gastado en un periodo, en total o en una categoría o etiqueta. El periodo SHALL resolverlo el sistema a partir de las palabras del usuario, en su zona horaria; sin periodo, SHALL ser el mes en curso. Toda cifra SHALL venir de Kash o de un cálculo del sistema sobre datos de Kash. Si la categoría no existe, SHALL decirlo y nombrar las que hay. El asistente no SHALL modificar nada en Kash ni recomendar inversiones.

#### Scenario: Gasto en una categoría
- **WHEN** un usuario pregunta "¿cuánto llevo en restaurantes este mes?"
- **THEN** el asistente responde con el total de esa categoría en el mes en curso según Kash

#### Scenario: Periodo pasado
- **WHEN** un usuario pregunta cuánto gastó en noviembre
- **THEN** el asistente responde con el total de noviembre y dice el periodo

#### Scenario: Categoría desconocida
- **WHEN** un usuario pregunta por una categoría que no tiene
- **THEN** el asistente dice que no la encuentra y nombra las que hay, sin dar un importe

#### Scenario: Pedir un cambio
- **WHEN** un usuario pide al asistente que borre un gasto
- **THEN** nada cambia y el asistente dice que se hace en Kash

#### Scenario: Consejo de inversión
- **WHEN** un usuario pregunta en qué debería invertir
- **THEN** el asistente dice que no da consejos de inversión

### Requirement: Valorar una compra con la previsión de saldo
Cuando el usuario pregunta si puede permitirse un importe, el sistema SHALL calcular, para cada cuenta, el saldo mínimo previsto a 30 días menos ese importe. La respuesta SHALL decir en qué cuentas quedaría en positivo y en cuáles no, y que es una previsión basada en lo programado y en el gasto habitual. No SHALL decidir por el usuario.

#### Scenario: Una cuenta aguanta y otra no
- **WHEN** un usuario pregunta "¿me puedo permitir 600 €?" y sus cuentas tienen mínimos previstos de 1.500 € y 200 €
- **THEN** la respuesta dice que la primera quedaría en 900 € y la segunda en −400 €, y que es una previsión

### Requirement: La lectura de las finanzas se muestra en la respuesta
La respuesta SHALL listar entre sus acciones «Finanzas consultadas: …» con el periodo o la categoría leídos y sin importes. Los datos leídos no SHALL guardarse con la respuesta. Al recargar la conversación, la acción SHALL seguir visible.

#### Scenario: Acción visible
- **WHEN** el asistente responde sobre los restaurantes de este mes
- **THEN** la respuesta muestra «Finanzas consultadas» con esa categoría y ese periodo, sin el importe

### Requirement: Finanzas no disponibles para el asistente
Sin conexión, sin permiso, en una conversación acotada o con un modelo sin acciones, el asistente no SHALL afirmar nada sobre las finanzas del usuario, y SHALL decir que no puede consultarlas y cómo activarlo. Si Kash falla o pide reconectar, SHALL decirlo en vez de responder con cifras.

#### Scenario: Sin permiso
- **WHEN** un usuario conectado que no ha dado permiso pregunta cuánto ha gastado
- **THEN** no se envía ningún dato de Kash al proveedor y el asistente dice que se activa en Configuración

#### Scenario: Kash caído
- **WHEN** Kash no responde durante la pregunta
- **THEN** el asistente dice que no ha podido consultarlo y no da ninguna cifra
