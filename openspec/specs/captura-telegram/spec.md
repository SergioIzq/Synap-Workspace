# captura-telegram Specification

## Purpose

Convierte el bot de Telegram vinculado en la puerta de entrada de Synap: lo que el usuario escribe o dicta desde su chat se guarda como tarea, nota o marcador sin abrir la web, clasificado con su propia clave de Groq, y la respuesta del bot permite corregir el tipo, el elemento o deshacerlo.

## Requirements

### Requirement: Solo captura el chat vinculado
El sistema SHALL tratar como captura un mensaje de texto o de voz que llega al bot desde el chat de Telegram vinculado a un usuario, y SHALL atribuir lo creado a ese usuario. Los comandos `/start <código>` y `/briefing` SHALL comportarse como hasta ahora y no se capturan. Un mensaje desde un chat no vinculado SHALL recibir la misma respuesta genérica de hoy, sin crear nada ni revelar si existe una cuenta. Las capturas SHALL funcionar solo mientras la entrega por Telegram está activada.

#### Scenario: Mensaje desde el chat vinculado
- **WHEN** un usuario con Telegram vinculado escribe al bot «comprar pilas para el mando»
- **THEN** se crea en su cuenta lo que corresponda a ese mensaje y el bot responde con lo creado

#### Scenario: Chat no vinculado
- **WHEN** alguien escribe al bot desde un chat que no está vinculado a ninguna cuenta
- **THEN** no se crea nada y recibe la respuesta genérica que indica cómo vincular la cuenta

#### Scenario: Comando
- **WHEN** un usuario vinculado envía `/briefing`
- **THEN** recibe el briefing como hasta ahora y no se crea ninguna captura

### Requirement: Clasificación de un mensaje en tarea, nota o marcador
Para cada mensaje de texto capturado, el sistema SHALL decidir, con una consulta al proveedor de generación hecha con la clave Groq del propio usuario, si es una tarea (algo que hacer), una nota (información o una idea para consultar) o un marcador. Con esa misma consulta SHALL obtener un título, las etiquetas que el mensaje nombre o sugiera claramente y, de entre los elementos no archivados del usuario, el que le corresponda, si hay uno claro. El resultado SHALL crearse con las mismas reglas y validaciones que la creación equivalente desde la web: una tarea con el título, el resto del mensaje como descripción y prioridad media, y una nota de texto con el contenido del mensaje, su título y sus etiquetas. Una captura SHALL hacer como máximo una consulta de clasificación al proveedor.

#### Scenario: Tarea con elemento
- **WHEN** un usuario que tiene el elemento «Casa» escribe «llamar al fontanero por la fuga del baño»
- **THEN** se crea en «Casa» una tarea «por hacer» titulada a partir del mensaje, y el bot lo confirma nombrando el elemento

#### Scenario: Nota con etiquetas
- **WHEN** un usuario escribe «idea: usar colas para los envíos de correo #infra»
- **THEN** se crea una nota de texto con ese contenido y la etiqueta «infra», en el elemento que corresponda si hay uno claro o sin elemento si no

#### Scenario: Mensaje ambiguo
- **WHEN** el mensaje no deja claro si es algo que hacer
- **THEN** se crea como nota

### Requirement: Un enlace se guarda como marcador
Un mensaje cuyo contenido es una sola dirección web SHALL guardarse como nota de tipo marcador sin consultar al proveedor de generación, y SHALL enriquecerse con los datos de la página como cualquier marcador. Un enlace acompañado de más texto SHALL clasificarse como cualquier otro mensaje.

#### Scenario: Solo un enlace
- **WHEN** un usuario envía únicamente `https://ejemplo.com/articulo`
- **THEN** se crea un marcador con esa dirección, sin consulta al proveedor, y más tarde lleva el título y la descripción de la página

### Requirement: Fechas y recordatorios mencionados en el mensaje
Cuando una tarea capturada menciona un día («el viernes», «el 15»), el sistema SHALL ponerle esa fecha límite, interpretada en la zona horaria del usuario. El sistema SHALL crear un recordatorio solo cuando el mensaje pide expresamente que se avise o recuerde algo, en el momento pedido y en la zona horaria del usuario, ligado a la tarea o a la nota creada. Un momento que ya ha pasado SHALL NOT crear recordatorio, y el bot SHALL decirlo; lo demás de la captura SHALL guardarse igualmente.

#### Scenario: Fecha límite
- **WHEN** un usuario escribe «entregar la práctica de cálculo el viernes»
- **THEN** la tarea creada tiene como fecha límite ese viernes y no se crea ningún recordatorio

#### Scenario: Aviso pedido
- **WHEN** un usuario escribe «recuérdame mañana a las 9 llamar al banco»
- **THEN** se crea la tarea y un recordatorio ligado a ella para mañana a las 9 en su zona horaria, y el bot muestra ese día y hora

#### Scenario: Momento pasado
- **WHEN** el mensaje pide un aviso para un momento que ya ha pasado
- **THEN** se crea la tarea o la nota sin recordatorio, y el bot dice que el momento ya pasó

### Requirement: Una tarea sin elemento claro se guarda como nota
Una tarea SHALL crearse solo en un elemento no archivado del usuario. Si el mensaje es una tarea pero no hay un elemento claro, o el usuario no tiene ninguno, el sistema SHALL guardarlo como nota y el bot SHALL ofrecer convertirla en tarea eligiendo el elemento.

#### Scenario: Sin elemento claro
- **WHEN** un usuario escribe «renovar el pasaporte» y ninguno de sus elementos encaja
- **THEN** se crea una nota con ese texto y el bot ofrece convertirla en tarea mostrando elementos para elegir

### Requirement: Mensajes de voz
Un mensaje de voz del chat vinculado SHALL transcribirse con el proveedor de transcripción usando la clave Groq del usuario, y la transcripción SHALL capturarse exactamente igual que un mensaje de texto. La respuesta del bot SHALL incluir la transcripción. Un audio de más de 5 minutos SHALL rechazarse sin transcribir. Si la transcripción falla o queda vacía, SHALL NOT crearse nada, y el bot SHALL decirlo y pedir que se repita o se escriba.

#### Scenario: Audio capturado
- **WHEN** un usuario manda un audio diciendo «apunta que el lunes tengo que pasar la ITV»
- **THEN** se crea la tarea correspondiente y el bot responde con la transcripción y lo creado

#### Scenario: Audio demasiado largo
- **WHEN** un usuario manda un audio de 8 minutos
- **THEN** no se transcribe ni se crea nada, y el bot dice que el límite es de 5 minutos

#### Scenario: Transcripción fallida
- **WHEN** el proveedor de transcripción falla con un audio
- **THEN** no se crea nada, y el bot pide repetirlo o escribirlo

### Requirement: Sin clasificación nada se pierde
Si el usuario no tiene clave Groq configurada, o la consulta de clasificación falla o devuelve algo inutilizable, un mensaje de texto SHALL guardarse como nota de texto con su contenido tal cual, y el bot SHALL decir que se guardó sin clasificar y por qué: falta de clave, con la indicación de configurarla en Configuración, o fallo del proveedor. Un mensaje de voz sin clave SHALL NOT transcribirse, y el bot SHALL indicar que hace falta configurar la clave.

#### Scenario: Sin clave
- **WHEN** un usuario sin clave Groq escribe «comprar pilas»
- **THEN** se crea una nota con ese texto y el bot dice que se guardó sin clasificar porque falta la clave en Configuración

#### Scenario: Proveedor caído
- **WHEN** el proveedor de generación falla al clasificar un mensaje
- **THEN** se crea una nota con el texto del mensaje y el bot dice que se guardó sin clasificar

### Requirement: Respuesta con lo creado y botones para corregir
Tras cada captura, el bot SHALL responder en español con qué se creó (tipo, título, elemento, etiquetas, fecha límite y recordatorio, si los hay), con un enlace para abrirlo en la web, y con botones para:
- convertirlo en el otro tipo (nota ↔ tarea);
- cambiar de elemento;
- deshacer.

El marcador no SHALL ofrecer conversión.

Al convertir o cambiar de elemento, el bot SHALL ofrecer como opciones los elementos no archivados del usuario usados más recientemente, como máximo 8; una nota SHALL ofrecer además «Sin elemento». Al convertir una nota en tarea sin elemento elegido, SHALL pedirse el elemento antes de crearla. La conversión SHALL crear el nuevo elemento con el mismo texto, título y etiquetas que le correspondan, SHALL borrar el original y SHALL mantener el recordatorio de la captura ligado al nuevo. Tras cada acción, el mensaje del bot SHALL actualizarse con el estado resultante.

#### Scenario: Nota convertida en tarea
- **WHEN** un usuario pulsa «Es una tarea» en una captura guardada como nota y elige el elemento «Trabajo»
- **THEN** existe una tarea en «Trabajo» con ese texto, la nota deja de existir, y el mensaje muestra la tarea

#### Scenario: Cambio de elemento
- **WHEN** un usuario pulsa «Cambiar elemento» en una tarea capturada y elige «Casa»
- **THEN** la tarea pasa a «Casa» y el mensaje lo refleja

#### Scenario: Deshacer
- **WHEN** un usuario pulsa «Deshacer» en una captura que creó una tarea con recordatorio
- **THEN** la tarea y ese recordatorio dejan de existir, y el mensaje dice que se deshizo

### Requirement: Botones de una captura que ya no aplica
Un botón de una captura SHALL NOT cambiar nada cuando lo creado ya no existe (deshecho, convertido o borrado desde la web), cuando el chat ha dejado de estar vinculado, o cuando la pulsación llega desde un chat distinto del vinculado al dueño. En esos casos el bot SHALL responder sin revelar nada de otros usuarios.

#### Scenario: Deshacer dos veces
- **WHEN** un usuario pulsa «Deshacer» en una captura ya deshecha
- **THEN** no cambia nada

#### Scenario: Borrado desde la web
- **WHEN** un usuario pulsa «Cambiar elemento» en una tarea capturada que ya borró desde la web
- **THEN** no cambia nada y el bot indica que ya no existe

### Requirement: Adjuntos no admitidos
Una foto, documento, vídeo, ubicación u otro contenido que no sea texto ni voz SHALL NOT crear nada, y el bot SHALL responder que por ahora solo admite texto, enlaces y mensajes de voz.

#### Scenario: Foto enviada
- **WHEN** un usuario vinculado manda una foto al bot
- **THEN** no se crea nada y el bot responde que solo admite texto, enlaces y voz

### Requirement: Privacidad de lo capturado
El texto y el audio de una captura SHALL enviarse solo al proveedor de generación o de transcripción, y solo con la clave del propio usuario. Su contenido SHALL NOT escribirse en los registros del sistema. Los fallos SHALL registrarse con el usuario y el motivo, sin el contenido.

#### Scenario: Fallo registrado sin contenido
- **WHEN** falla la clasificación de un mensaje
- **THEN** el registro del sistema recoge el usuario y el motivo del fallo, pero no el texto del mensaje

### Requirement: Lo capturado entra en la bandeja
La nota, marcador o tarea que crea una captura de Telegram SHALL entrar en la bandeja de entrada del usuario (spec `bandeja`). Lo que resulta de convertirla o cambiarla de elemento desde los botones del bot SHALL seguir en la bandeja mientras el usuario no la procese desde la web. Deshacer la captura SHALL sacarla de la bandeja.

#### Scenario: Captura en la bandeja
- **WHEN** un usuario escribe al bot «idea: usar colas para los envíos de correo»
- **THEN** la nota creada aparece en su bandeja

#### Scenario: Convertida desde el bot
- **WHEN** un usuario pulsa «Es una tarea» en una captura y elige «Trabajo»
- **THEN** la tarea creada aparece en su bandeja y la nota original ya no

#### Scenario: Deshecha
- **WHEN** un usuario pulsa «Deshacer» en una captura
- **THEN** lo que creó deja de aparecer en la bandeja
