## ADDED Requirements

### Requirement: Una nota puede pertenecer a un elemento
El sistema SHALL permitir que una nota cuelgue opcionalmente de un único elemento (spec `ambitos`) del mismo usuario, indicándolo al crearla o cambiándolo después, y quitarlo, sin alterar su contenido ni su fecha de última modificación. El elemento de una nota SHALL devolverse con la nota allí donde se devuelve la propia nota, junto con su nombre. Un elemento de otro usuario SHALL tratarse como inexistente. Las notas sin elemento SHALL seguir funcionando exactamente igual que hasta ahora.

#### Scenario: Nota asignada al crearla
- **WHEN** un usuario crea una nota indicando el elemento «Cálculo»
- **THEN** la nota queda asignada a «Cálculo» y aparece en su página

#### Scenario: Cambiar de elemento
- **WHEN** un usuario cambia el elemento de una nota de «Web» a «App»
- **THEN** la nota aparece en «App» y no en «Web», y su contenido y fecha de modificación no cambian

#### Scenario: Elemento ajeno
- **WHEN** un usuario asigna a una nota un elemento de otro usuario
- **THEN** el sistema lo rechaza como elemento inexistente y la nota no cambia

### Requirement: Filtrar notas por elemento
El sistema SHALL permitir filtrar la búsqueda y el listado de notas por un elemento, devolviendo solo las notas que cuelgan directamente de él, combinable con los demás filtros.

#### Scenario: Notas de un elemento
- **WHEN** un usuario lista sus notas filtrando por «Web»
- **THEN** obtiene solo las notas asignadas a «Web»

### Requirement: [FRONT] Elegir el elemento de una nota
El compositor y el detalle de una nota SHALL permitir elegir su elemento buscándolo por nombre entre los elementos no archivados, mostrando la ruta de ancestros de cada opción, y quitarlo. El detalle de una nota con elemento SHALL mostrar esa ruta con un enlace a la página del elemento.

#### Scenario: Elegir elemento
- **WHEN** un usuario escribe «cál» en el selector de elemento de una nota
- **THEN** se le ofrece «Universidad › 2º › C1 › Cálculo» y, al elegirlo, la nota queda asignada
