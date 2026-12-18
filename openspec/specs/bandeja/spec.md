# bandeja Specification

## Purpose

Separa lo capturado desde fuera de la web (bot de Telegram y Atajo de iOS) de lo que el usuario ya ha mirado: lo deja en una bandeja de entrada hasta que lo procesa, para que nada capturado de pasada se pierda entre el resto.

## Requirements

### Requirement: Qué entra en la bandeja
Una nota o tarea SHALL entrar en la bandeja de entrada de su dueño cuando la crea una captura de Telegram (spec `captura-telegram`) o la captura rápida desde un disparador externo (spec `knowledge-vault`). Lo creado desde la web, por el asistente o por la repetición de una tarea SHALL NOT entrar en la bandeja. Las notas y tareas que ya existían antes de este cambio SHALL quedar fuera de la bandeja.

#### Scenario: Captura de Telegram
- **WHEN** un usuario captura «llamar al fontanero» desde Telegram y se crea una tarea en «Casa»
- **THEN** esa tarea aparece en su bandeja

#### Scenario: Atajo de iOS
- **WHEN** un usuario comparte un enlace con el Atajo de iOS
- **THEN** el marcador creado aparece en su bandeja

#### Scenario: Creado desde la web
- **WHEN** un usuario crea una nota desde el compositor de la web
- **THEN** la nota no aparece en su bandeja

### Requirement: Consultar la bandeja
El sistema SHALL permitir a un usuario autenticado consultar su bandeja: las notas y tareas suyas que siguen en ella, de la más antigua a la más reciente, cada una con su tipo, su título o, sin título, un fragmento de su contenido, su elemento si lo tiene, su origen (Telegram o Atajo) y su fecha de captura. La consulta SHALL devolver también el número total de entradas. La bandeja SHALL ser solo del usuario: una entrada de otro usuario SHALL tratarse como si no existiera.

#### Scenario: Orden y total
- **WHEN** un usuario tiene en su bandeja una nota capturada el lunes y una tarea capturada el martes
- **THEN** la consulta devuelve primero la nota y después la tarea, con un total de 2

#### Scenario: Bandeja ajena
- **WHEN** un usuario intenta procesar una entrada de la bandeja de otro usuario
- **THEN** recibe la misma respuesta que si no existiera y nada cambia

### Requirement: Procesar una entrada
Desde la bandeja, el usuario SHALL poder, sobre cada entrada:
- marcarla como procesada, sin cambiar nada más;
- ponerla en un elemento no archivado suyo (una nota también «Sin elemento»), con el mismo efecto que hacerlo desde su detalle;
- convertir una nota en tarea eligiendo el elemento, con el mismo texto, título y etiquetas que le correspondan, borrando la nota original;
- borrarla, con el mismo efecto que borrarla desde su detalle.

Cualquiera de estas acciones SHALL sacar la entrada de la bandeja; la tarea creada al convertir SHALL NOT entrar en ella. Borrar una nota o tarea desde cualquier sitio SHALL sacarla de la bandeja. Editar una entrada desde su detalle SHALL NOT sacarla.

#### Scenario: Marcar como procesada
- **WHEN** un usuario marca como procesada una nota de su bandeja
- **THEN** la nota deja de aparecer en la bandeja y su contenido, etiquetas y fecha de modificación no cambian

#### Scenario: Convertir en tarea
- **WHEN** un usuario convierte en tarea en «Trabajo» la nota «revisar contrato» de su bandeja
- **THEN** existe una tarea «revisar contrato» en «Trabajo» fuera de la bandeja, y la nota deja de existir

#### Scenario: Poner en un elemento
- **WHEN** un usuario pone en «Universidad» una nota de su bandeja
- **THEN** la nota cuelga de «Universidad» y deja de aparecer en la bandeja

### Requirement: [FRONT] Página «Bandeja»
La web SHALL ofrecer una página «Bandeja» en `/app/bandeja`, enlazada desde la navegación lateral y desde la barra inferior en móvil, con el número de entradas pendientes junto al enlace cuando es mayor que 0. La página SHALL listar las entradas con su tipo, título o fragmento, elemento, origen y antigüedad, cada una enlazada a su detalle, con las acciones de procesar. Tras cada acción, la entrada SHALL desaparecer de la lista y el contador SHALL actualizarse. Con la bandeja vacía, la página SHALL decir que no hay nada pendiente.

#### Scenario: Contador en la navegación
- **WHEN** un usuario tiene 3 entradas en su bandeja
- **THEN** la navegación muestra 3 junto a «Bandeja»

#### Scenario: Bandeja vacía
- **WHEN** un usuario procesa la última entrada de su bandeja
- **THEN** la página dice que no hay nada pendiente y el contador desaparece
