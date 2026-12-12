# busqueda-global Specification

## Purpose

Encuentra cualquier tarea, nota o ámbito del usuario desde cualquier página con una paleta de búsqueda que también lanza las acciones habituales, sin navegar hasta su sección.

## Requirements

### Requirement: Buscar tareas por texto
El sistema SHALL permitir a un usuario buscar entre sus propias tareas por un texto que aparezca en su título o en su descripción, sin distinguir mayúsculas ni acentos. SHALL devolver primero las tareas no hechas y después las hechas, y dentro de cada grupo primero las que coinciden en el título. Cada resultado SHALL incluir su elemento con su color y su ámbito. Las tareas de elementos archivados o con un ancestro archivado no SHALL aparecer. Un texto de menos de dos caracteres SHALL devolver una lista vacía. La respuesta SHALL limitarse a un número máximo de resultados que fija el sistema. Las tareas de otros usuarios nunca SHALL aparecer.

#### Scenario: Coincidencia sin acentos
- **WHEN** un usuario con la tarea «Revisar la práctica» busca «practica»
- **THEN** la tarea aparece en los resultados

#### Scenario: Pendientes primero
- **WHEN** un usuario tiene una tarea hecha y otra por hacer que contienen «informe» y busca «informe»
- **THEN** la tarea por hacer aparece antes que la hecha

#### Scenario: Elemento archivado
- **WHEN** la única tarea que coincide pertenece a un elemento archivado
- **THEN** la búsqueda no devuelve resultados

#### Scenario: Texto demasiado corto
- **WHEN** un usuario busca «a»
- **THEN** el sistema devuelve una lista vacía sin error

### Requirement: [FRONT] Paleta de búsqueda global
La web SHALL ofrecer una paleta de búsqueda que se abre:

- con Ctrl+K, o Cmd+K en macOS, desde cualquier página de la app, aunque el foco esté en un campo de texto;
- con un botón de búsqueda en la cabecera en escritorio;
- con una entrada «Buscar» en la hoja «Más» en móvil.

Al escribir, SHALL mostrar los resultados agrupados en «Tareas», «Notas» y «Ámbitos», con como mucho cinco por grupo. Las notas vienen de la búsqueda de notas, las tareas de la búsqueda de tareas, y los elementos no archivados cuyo nombre contiene el texto, sin distinguir mayúsculas ni acentos, con su ruta en el árbol. Las consultas SHALL lanzarse después de una breve pausa al escribir, y las respuestas de una consulta anterior no SHALL sustituir a las de la última.

SHALL ofrecer también acciones que coinciden con el texto: ir a cada sección de la app, «Nueva nota» y «Nueva tarea en <elemento>». Las flechas SHALL mover la selección, Enter SHALL abrir el resultado o ejecutar la acción elegida, y Escape SHALL cerrar la paleta. Con el texto vacío, SHALL mostrar los últimos resultados abiertos desde la paleta en ese dispositivo y las acciones de navegación. En móvil SHALL abrirse a pantalla completa.

#### Scenario: Abrir con el atajo
- **WHEN** un usuario pulsa Ctrl+K en la página de una nota
- **THEN** se abre la paleta con el foco en el campo de búsqueda

#### Scenario: Resultados agrupados
- **WHEN** un usuario escribe «montrel» y tiene un ámbito, dos tareas y una nota que coinciden
- **THEN** la paleta muestra el ámbito en «Ámbitos», las tareas en «Tareas» y la nota en «Notas»

#### Scenario: Ir con teclado
- **WHEN** un usuario baja con las flechas hasta una tarea y pulsa Enter
- **THEN** se abre el detalle de esa tarea y la paleta se cierra

#### Scenario: Respuesta desordenada
- **WHEN** la respuesta de «mon» llega después de la de «montrel»
- **THEN** la paleta sigue mostrando los resultados de «montrel»

#### Scenario: Recientes
- **WHEN** un usuario abre una nota desde la paleta y vuelve a abrir la paleta sin escribir
- **THEN** esa nota aparece entre los recientes

#### Scenario: Móvil
- **WHEN** un usuario pulsa «Buscar» en la hoja «Más» en una pantalla de 375px
- **THEN** la paleta se abre a pantalla completa con el teclado listo para escribir
