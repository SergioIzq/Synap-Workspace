## ADDED Requirements

### Requirement: Proponer un gasto por Telegram
Con el permiso de gastos activo, un mensaje de texto o de voz que cuenta un gasto ya hecho SHALL dar lugar a una propuesta, sin crear nada en Kash ni en la bandeja. La propuesta SHALL mostrar importe, fecha (hoy en la zona del usuario si no se dice otra), concepto, categoría, cuenta y forma de pago, y SHALL incluir el texto del mensaje como descripción. Concepto, categoría, cuenta y forma de pago SHALL salir de los gastos habituales del usuario en Kash; si ninguno encaja con el mensaje, el bot SHALL ofrecer los más usados para elegir, como máximo 6. Si no tiene habituales, SHALL decirlo y enlazar a Kash. Un mensaje sin un importe válido en euros SHALL guardarse como nota. Si Kash no responde, el mensaje SHALL guardarse como nota y el bot SHALL decirlo. Si Kash ya tiene un gasto de ese importe en esa fecha, la propuesta SHALL advertirlo.

#### Scenario: Gasto habitual
- **WHEN** un usuario cuyo concepto habitual «Cena» se paga con «Efectivo» escribe «23 € cena con Ana»
- **THEN** el bot propone 23 €, hoy, «Cena» con su categoría, su cuenta y «Efectivo», y en Kash no se ha creado nada

#### Scenario: Concepto no reconocido
- **WHEN** el mensaje no encaja con ningún concepto habitual
- **THEN** el bot muestra el importe y la fecha y ofrece los conceptos más usados para elegir

#### Scenario: Otra moneda
- **WHEN** un usuario escribe «20 dólares taxi»
- **THEN** se guarda como nota y no se propone ningún gasto

#### Scenario: Kash no responde
- **WHEN** Kash no responde al preparar la propuesta
- **THEN** el mensaje queda guardado como nota y el bot lo dice

#### Scenario: Posible duplicado
- **WHEN** Kash ya tiene un gasto de 23 € en esa fecha
- **THEN** la propuesta lo advierte y se puede confirmar igualmente

### Requirement: Confirmar, corregir o descartar un gasto
El gasto SHALL crearse en Kash solo cuando el usuario pulsa «Apuntar», y como máximo una vez por propuesta. La propuesta SHALL permitir también cambiar el concepto entre los habituales, guardarla como nota o descartarla. Si Kash rechaza el gasto, el bot SHALL explicarlo y la propuesta SHALL seguir pendiente. Si no se sabe si Kash lo creó, el bot SHALL decirlo, pedir que se compruebe en Kash y no volver a enviarlo. Una propuesta sin resolver SHALL caducar a los 7 días. Los botones SHALL funcionar solo desde el chat vinculado al dueño. Resuelta la propuesta, el sistema no SHALL conservar su importe ni sus textos.

#### Scenario: Confirmado
- **WHEN** un usuario pulsa «Apuntar»
- **THEN** el gasto existe en Kash con los datos mostrados y el mensaje pasa a decir que está apuntado

#### Scenario: Doble pulsación
- **WHEN** un usuario pulsa «Apuntar» dos veces seguidas
- **THEN** existe un solo gasto en Kash

#### Scenario: Respuesta perdida
- **WHEN** se corta la conexión con Kash después de enviar el gasto
- **THEN** el bot dice que no sabe si se ha creado, pide comprobarlo en Kash y no lo reintenta

#### Scenario: Era una nota
- **WHEN** un usuario pulsa «Es una nota»
- **THEN** el texto se guarda como nota en la bandeja y no se crea ningún gasto

#### Scenario: Descartar
- **WHEN** un usuario pulsa «Descartar»
- **THEN** no se crea nada en Kash ni en Synap

#### Scenario: Propuesta caducada
- **WHEN** un usuario pulsa «Apuntar» en una propuesta de hace 8 días
- **THEN** no se crea nada y el bot dice que ha caducado

## MODIFIED Requirements

### Requirement: Clasificación de un mensaje en tarea, nota o marcador
Para cada mensaje de texto capturado, el sistema SHALL decidir, con una consulta al proveedor de generación hecha con la clave Groq del propio usuario, si es una tarea (algo que hacer), una nota (información o una idea para consultar) o un marcador; y, solo si el usuario ha permitido apuntar gastos en Kash, también si es un gasto ya hecho. Con esa misma consulta SHALL obtener un título, las etiquetas que el mensaje nombre o sugiera claramente y, de entre los elementos no archivados del usuario, el que le corresponda, si hay uno claro. Una tarea o una nota SHALL crearse con las mismas reglas y validaciones que la creación equivalente desde la web: una tarea con el título, el resto del mensaje como descripción y prioridad media, y una nota de texto con el contenido del mensaje, su título y sus etiquetas. Una captura SHALL hacer como máximo una consulta de clasificación al proveedor.

#### Scenario: Tarea con elemento
- **WHEN** un usuario que tiene el elemento «Casa» escribe «llamar al fontanero por la fuga del baño»
- **THEN** se crea en «Casa» una tarea «por hacer» titulada a partir del mensaje, y el bot lo confirma nombrando el elemento

#### Scenario: Nota con etiquetas
- **WHEN** un usuario escribe «idea: usar colas para los envíos de correo #infra»
- **THEN** se crea una nota de texto con ese contenido y la etiqueta «infra», en el elemento que corresponda si hay uno claro o sin elemento si no

#### Scenario: Mensaje ambiguo
- **WHEN** el mensaje no deja claro si es algo que hacer
- **THEN** se crea como nota

#### Scenario: Pago por hacer
- **WHEN** un usuario con el permiso de gastos activo escribe «pagar el seguro, 300 €»
- **THEN** se trata como tarea y no se propone ningún gasto

### Requirement: Privacidad de lo capturado
El texto y el audio de una captura SHALL enviarse solo al proveedor de generación o de transcripción, y solo con la clave del propio usuario. Los datos de un gasto que el usuario confirma SHALL enviarse además a su cuenta de Kash. Su contenido SHALL NOT escribirse en los registros del sistema. Los fallos SHALL registrarse con el usuario y el motivo, sin el contenido.

#### Scenario: Fallo registrado sin contenido
- **WHEN** falla la clasificación de un mensaje
- **THEN** el registro del sistema recoge el usuario y el motivo del fallo, pero no el texto del mensaje
