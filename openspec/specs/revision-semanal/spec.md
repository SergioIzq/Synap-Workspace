# revision-semanal Specification

## Purpose

Da al usuario un momento fijo para repasar su semana: una revisión guiada por pasos que vacía la bandeja y pone al día las tareas y las notas en marcha, con un aviso opcional por Telegram para no olvidarla.

## Requirements

### Requirement: Pasos de la revisión semanal
El sistema SHALL ofrecer a cada usuario una consulta de revisión semanal, resuelta en su zona horaria, que devuelva en este orden:
1. su bandeja (spec `bandeja`);
2. sus tareas pendientes (por hacer o en curso) con fecha límite anterior a su día local;
3. sus tareas pendientes con fecha límite entre hoy y los 6 días siguientes, ordenadas por fecha;
4. sus notas en curso y en pausa, las que llevan más tiempo en ese estado primero.

Las tareas de elementos archivados o con un ancestro archivado SHALL excluirse. Cada paso SHALL incluir su número de elementos. La consulta SHALL devolver también cuándo completó el usuario su última revisión, o que nunca lo ha hecho. Con Kash conectado, la revisión SHALL tener además un quinto paso, «Dinero», que se consulta aparte y no SHALL retrasar ni impedir los otros cuatro.

#### Scenario: Tarea vencida
- **WHEN** un usuario tiene una tarea por hacer que venció ayer
- **THEN** aparece en el paso de tareas vencidas y no en el de los próximos 7 días

#### Scenario: Elemento archivado
- **WHEN** una tarea vencida pertenece a un elemento archivado
- **THEN** no aparece en ningún paso

#### Scenario: Kash no retrasa los pasos
- **WHEN** un usuario con Kash conectado abre la revisión y Kash no responde
- **THEN** recibe igualmente los cuatro pasos

### Requirement: Completar la revisión
El usuario SHALL poder marcar la revisión como completada en cualquier momento, aunque algún paso no esté vacío. El sistema SHALL registrar el momento, que pasa a ser su última revisión. Completarla SHALL NOT cambiar ninguna nota, tarea ni entrada de la bandeja.

#### Scenario: Completada con pasos pendientes
- **WHEN** un usuario completa la revisión con 2 tareas vencidas sin tocar
- **THEN** queda registrada como completada ahora y las 2 tareas siguen vencidas

### Requirement: [FRONT] Página «Revisión semanal»
La web SHALL ofrecer una página «Revisión semanal» en `/app/revision`, enlazada desde la navegación lateral, que muestre los pasos uno a uno con su número de elementos, permita avanzar y retroceder entre ellos y muestre cuándo se completó la última revisión. En el paso de bandeja SHALL ofrecer las acciones de procesar de la página «Bandeja»; en los de tareas, completar y «Para mañana» con el mismo efecto que en «Hoy»; en el de notas, cambiar su estado. Con Kash conectado, SHALL mostrar al final el paso «Dinero», con un enlace para abrir Kash; si no se puede consultar, SHALL decirlo y permitir reintentar o continuar. El último paso SHALL ofrecer «Revisión completada», que la registra y lleva a «Hoy».

#### Scenario: Recorrer los pasos
- **WHEN** un usuario abre la revisión y pulsa «Siguiente» en el paso de bandeja
- **THEN** ve el paso de tareas vencidas con su número de tareas

#### Scenario: Terminar
- **WHEN** un usuario pulsa «Revisión completada» en el último paso
- **THEN** la revisión queda registrada y la web lo lleva a «Hoy»

#### Scenario: Con Kash conectado
- **WHEN** un usuario conectado pulsa «Siguiente» en el paso de notas
- **THEN** ve el paso «Dinero», que ofrece «Revisión completada»

#### Scenario: Sin Kash
- **WHEN** un usuario sin Kash conectado llega al paso de notas
- **THEN** es el último paso y ofrece «Revisión completada»

#### Scenario: Kash no responde
- **WHEN** falla la consulta del paso «Dinero»
- **THEN** la página lo dice, permite reintentar y se puede completar la revisión

### Requirement: Aviso semanal por Telegram
El sistema SHALL NOT enviar avisos de revisión a un usuario que no lo ha activado. Un usuario autenticado SHALL poder activar y desactivar el aviso y elegir un día de la semana y una hora local; el ajuste SHALL ser solo suyo y SHALL devolverse con su estado actual. Con el aviso activado, el sistema SHALL enviar por Telegram, una vez en cada semana local (de lunes a domingo) del usuario, en el día elegido a esa hora o después, un mensaje en español con el número de elementos de cada paso y un enlace a la revisión. Con Kash conectado, SHALL incluir también el número de puntos de dinero por revisar, sin importes ni nombres; si Kash no responde a tiempo, el aviso SHALL enviarse sin esa línea. SHALL NOT enviarlo si el usuario ya completó una revisión esa semana local, y SHALL NOT enviar un segundo aviso la misma semana. Sin chat de Telegram vinculado o con la entrega por Telegram desactivada, SHALL NOT enviarse, y la web SHALL indicarlo junto al ajuste. Un fallo de envío SHALL registrarse con el usuario y el motivo, sin el contenido.

#### Scenario: Desactivado por defecto
- **WHEN** un usuario nunca ha configurado el aviso semanal
- **THEN** no recibe ningún aviso de revisión

#### Scenario: Aviso en el día elegido
- **WHEN** un usuario tiene el aviso activado para el domingo a las 18 y no ha completado la revisión esa semana
- **THEN** el domingo a partir de las 18 de su hora local recibe un mensaje con los recuentos y el enlace a la revisión, y no recibe otro esa semana

#### Scenario: Revisión ya hecha
- **WHEN** un usuario con el aviso para el domingo completó la revisión el viernes de esa semana
- **THEN** ese domingo no recibe aviso

#### Scenario: Sin Telegram vinculado
- **WHEN** un usuario activa el aviso sin tener Telegram vinculado
- **THEN** no se envía nada y Configuración indica que hace falta vincular Telegram

#### Scenario: Puntos de dinero
- **WHEN** toca el aviso de un usuario conectado con un presupuesto superado y una subida de precio
- **THEN** el mensaje dice que hay 2 puntos de dinero por revisar, sin importes

#### Scenario: Kash caído al avisar
- **WHEN** toca el aviso y Kash no responde
- **THEN** el mensaje se envía con los demás recuentos

### Requirement: [FRONT] Ajuste del aviso en Configuración
La página de Configuración SHALL incluir, junto al ajuste del briefing, el ajuste del aviso semanal: activarlo o desactivarlo, el día de la semana y la hora local, con su estado actual.

#### Scenario: Activar desde Configuración
- **WHEN** un usuario activa el aviso eligiendo el domingo a las 18 y guarda
- **THEN** al volver a Configuración ve el aviso activado para el domingo a las 18

### Requirement: Paso «Dinero» de la revisión
Para un usuario con Kash conectado, el sistema SHALL ofrecer un resumen, calculado con datos de Kash y en su día local, con:
- lo gastado en los últimos 7 días, incluido hoy, frente a los 7 anteriores, y las categorías que más han cambiado;
- lo gastado en el mes frente a lo habitual a estas alturas;
- los puntos por revisar: cuentas que quedarán en negativo en 30 días, presupuestos superados, categorías al alza y subidas de precio;
- los cargos programados de hoy y los 6 días siguientes.

SHALL indicar el número de puntos por revisar, y decirlo cuando no hay ninguno. No SHALL guardar estos datos ni cambiar nada en Kash. Si no puede obtenerlos todos, SHALL responder que no está disponible en vez de dar un resumen parcial.

#### Scenario: Semana comparada
- **WHEN** un usuario gastó 180 € en los últimos 7 días y 120 € en los 7 anteriores
- **THEN** el paso muestra los dos importes, que son 60 € más, y las categorías que lo explican

#### Scenario: Semana anterior sin gasto
- **WHEN** no hubo gastos en los 7 días anteriores
- **THEN** el paso muestra la diferencia en euros, sin porcentaje

#### Scenario: Nada por revisar
- **WHEN** no hay cuentas en riesgo, presupuestos superados, categorías al alza ni subidas
- **THEN** el paso dice que no hay nada por revisar y muestra las comparaciones y los próximos cargos

#### Scenario: Otro usuario
- **WHEN** un usuario sin Kash conectado pide el paso
- **THEN** no recibe ningún dato financiero
