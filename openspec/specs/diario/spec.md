# diario Specification

## Purpose

Permite al usuario escribir una entrada por día con su estado de ánimo, volver a cualquier día pasado y encontrar lo que escribió, separado de sus notas y tareas.

## Requirements

### Requirement: Una entrada por día
Un usuario SHALL poder tener como mucho una entrada de diario por día del calendario. Una entrada SHALL tener un texto no vacío de 20.000 caracteres como máximo y un estado de ánimo opcional: muy mal, mal, normal, bien o muy bien. Guardar un día SHALL crear su entrada si no existe y, si existe, sustituir su texto y su ánimo. SHALL poder escribirse en el día local de hoy del usuario y en cualquier día pasado, nunca en uno futuro. El sistema SHALL rechazar lo que incumpla estas reglas con un mensaje en español, sin guardar nada.

#### Scenario: Primera entrada del día
- **WHEN** un usuario guarda hoy un texto con ánimo «bien»
- **THEN** hoy queda con esa entrada y ese ánimo

#### Scenario: Volver a guardar el mismo día
- **WHEN** un usuario con una entrada de hoy guarda otro texto sin ánimo
- **THEN** hoy sigue teniendo una sola entrada, con el texto nuevo y sin ánimo

#### Scenario: Día pasado
- **WHEN** un usuario guarda una entrada en un día de hace dos años
- **THEN** la entrada queda guardada en ese día

#### Scenario: Día futuro
- **WHEN** un usuario guarda una entrada para mañana
- **THEN** el sistema la rechaza con un mensaje en español

#### Scenario: Día según la zona del usuario
- **WHEN** un usuario en Europe/Madrid guarda a las 00:30 hora local del 13 de diciembre una entrada para el 13 de diciembre
- **THEN** la entrada se guarda, aunque en UTC aún sea día 12

#### Scenario: Texto vacío
- **WHEN** un usuario guarda un texto vacío o solo con espacios, con o sin ánimo
- **THEN** el sistema lo rechaza con un mensaje en español y la entrada que hubiera no cambia

### Requirement: Borrar una entrada
El usuario SHALL poder borrar la entrada de un día, que queda como si nunca se hubiera escrito.

#### Scenario: Entrada borrada
- **WHEN** un usuario borra la entrada de ayer
- **THEN** ayer no tiene entrada, no aparece en la búsqueda y puede volver a escribirse

### Requirement: Consultar las entradas de un intervalo
El sistema SHALL devolver la entrada de un día, o indicar que no hay, y las entradas de un intervalo de como mucho 62 días, de la más reciente a la más antigua, cada una con su día, su ánimo y el principio de su texto.

#### Scenario: Mes con entradas
- **WHEN** un usuario consulta un mes en el que escribió los días 3 y 10
- **THEN** recibe esas dos entradas, primero la del 10

#### Scenario: Día sin entrada
- **WHEN** un usuario consulta un día en el que no escribió
- **THEN** el sistema responde que no hay entrada, sin tratarlo como un error

#### Scenario: Intervalo demasiado largo
- **WHEN** un usuario consulta un intervalo de un año
- **THEN** el sistema lo rechaza con un mensaje en español

### Requirement: Buscar en el diario
El sistema SHALL permitir buscar entre las entradas propias un texto que aparezca en ellas, sin distinguir mayúsculas ni acentos, y SHALL devolver primero las más recientes, cada una con su día, su ánimo y un fragmento alrededor de la primera coincidencia. Un texto de menos de dos caracteres SHALL devolver una lista vacía. La respuesta SHALL limitarse a un número máximo de resultados que fija el sistema. Las entradas de diario no SHALL aparecer en la búsqueda de notas, ni entre las notas relacionadas o rescatadas.

#### Scenario: Coincidencia sin acentos
- **WHEN** un usuario con una entrada que dice «Cené con Mónica» busca «monica»
- **THEN** esa entrada aparece con un fragmento que contiene «Mónica»

#### Scenario: Más recientes primero
- **WHEN** el texto buscado aparece en una entrada de marzo y en otra de noviembre del mismo año
- **THEN** la de noviembre aparece antes

#### Scenario: Separado de las notas
- **WHEN** un usuario busca en sus notas una palabra que solo aparece en su diario
- **THEN** la búsqueda de notas no devuelve resultados

### Requirement: El diario nunca cruza usuarios
Toda entrada SHALL ser leída, buscada, cambiada o borrada solo por su dueño. Borrar un usuario SHALL borrar todas sus entradas. El sistema no SHALL escribir el texto de las entradas en sus registros.

#### Scenario: Mismo día en dos usuarios
- **WHEN** dos usuarios escriben su entrada del mismo día
- **THEN** cada uno ve solo la suya

#### Scenario: Cuenta borrada
- **WHEN** un usuario con entradas borra su cuenta
- **THEN** sus entradas dejan de existir

### Requirement: [FRONT] Página «Diario»
La web SHALL ofrecer una página «Diario» en `/app/diario`, con una entrada en la navegación lateral y en la hoja «Más» en móvil, que se abre en el día de hoy. SHALL mostrar el día elegido con su texto y sus cinco ánimos, y permitir escribir, cambiar, guardar y borrar la entrada, esto último con confirmación. SHALL mostrar un mes con los días escritos señalados y su ánimo, que permite cambiar de mes y elegir cualquier día no futuro, y un campo para buscar cuyos resultados abren su día. El ánimo no SHALL distinguirse solo por el color. El día elegido SHALL formar parte de la dirección. Con cambios sin guardar, cambiar de día o salir de la página SHALL pedir confirmación. Si el guardado falla, la web SHALL mostrar el error y conservar lo escrito. La página SHALL poder usarse con teclado y a 375px de ancho sin desplazamiento horizontal.

#### Scenario: Escribir hoy
- **WHEN** un usuario abre «Diario», escribe, elige «bien» y guarda
- **THEN** la web confirma el guardado y el día de hoy aparece señalado en el mes con ese ánimo

#### Scenario: Ir a un día pasado
- **WHEN** un usuario elige en el mes un día en el que escribió
- **THEN** ve la entrada de ese día y puede editarla

#### Scenario: Cambios sin guardar
- **WHEN** un usuario con texto sin guardar elige otro día
- **THEN** la web pide confirmación y, si cancela, sigue en el mismo día con su texto

#### Scenario: Fallo al guardar
- **WHEN** falla el guardado de una entrada
- **THEN** la web muestra el error y conserva el texto y el ánimo elegidos

#### Scenario: Buscar
- **WHEN** un usuario busca «dentista» y pulsa un resultado
- **THEN** se abre el día de esa entrada

#### Scenario: Día futuro
- **WHEN** un usuario mira el mes actual
- **THEN** los días posteriores a hoy no pueden elegirse
