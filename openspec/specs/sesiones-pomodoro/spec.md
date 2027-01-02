# sesiones-pomodoro Specification

## Purpose
Permite al usuario concentrarse por pomodoros en un ámbito y, si quiere, en una tarea concreta, y registra el tiempo que les dedica de verdad.

## Requirements

### Requirement: Empezar un pomodoro
El sistema SHALL permitir empezar un pomodoro indicando un elemento propio no archivado ni con un ancestro archivado, a cualquier profundidad, o una tarea propia no hecha, cuyo elemento SHALL tomarse. SHALL durar entre 10 y 120 minutos. La hora de inicio SHALL ser la del servidor. Lo que incumpla estas reglas SHALL rechazarse con un mensaje en español. Empezar no SHALL cambiar la tarea ni escribir en el calendario.

#### Scenario: Solo con ámbito
- **WHEN** un usuario empieza un pomodoro de 25 minutos en «Universidad» sin tarea
- **THEN** queda en marcha, ligado a «Universidad», y termina 25 minutos después

#### Scenario: Con tarea
- **WHEN** un usuario empieza un pomodoro en la tarea «Práctica 2», que es de «Cálculo»
- **THEN** queda ligado a la tarea y a «Cálculo», y el estado de la tarea no cambia

#### Scenario: Sin elemento ni tarea
- **WHEN** se pide empezar sin indicar ninguno de los dos
- **THEN** el sistema lo rechaza con un mensaje en español

#### Scenario: Tarea hecha o elemento archivado
- **WHEN** un usuario intenta empezar en una tarea hecha o en un elemento archivado
- **THEN** el sistema lo rechaza con un mensaje en español

#### Scenario: Duración no válida
- **WHEN** se pide un pomodoro de 5 minutos
- **THEN** el sistema lo rechaza con un mensaje en español

### Requirement: Un solo pomodoro en marcha
Cada usuario SHALL tener como máximo un pomodoro en marcha o en pausa, también si empieza desde dos dispositivos a la vez. Empezar otro SHALL rechazarse sin cambiar el que hay. Cada pomodoro SHALL llevar un identificador elegido por quien lo pide, y repetir la petición con el mismo SHALL devolver el ya creado.

#### Scenario: Ya hay uno
- **WHEN** un usuario con un pomodoro en marcha en el ordenador empieza otro en el móvil
- **THEN** el sistema lo rechaza diciendo que ya hay uno en marcha, y el primero sigue igual

#### Scenario: Respuesta perdida
- **WHEN** la respuesta no llega y la web repite la petición con el mismo identificador
- **THEN** hay un solo pomodoro

### Requirement: Consultar el pomodoro en marcha
El sistema SHALL devolver a cada usuario su pomodoro en marcha o en pausa, con su elemento, su tarea si la tiene, su duración y el tiempo que le queda, o que no hay ninguno.

#### Scenario: Otro dispositivo
- **WHEN** un usuario empieza un pomodoro en el ordenador y a los 10 minutos abre la web en el móvil
- **THEN** ve ese pomodoro con 15 minutos por delante

### Requirement: Pausar y seguir
El sistema SHALL permitir pausar el pomodoro en marcha y seguir con él. El tiempo en pausa no SHALL contar como dedicado y SHALL retrasar el final. Una pausa de más de 30 minutos SHALL dar el pomodoro por terminado en el momento en que se pausó.

#### Scenario: Pausa corta
- **WHEN** un usuario pausa a los 10 minutos un pomodoro de 25, espera 5 y sigue
- **THEN** termina 15 minutos después de seguir y cuenta 25 minutos dedicados

#### Scenario: Pausa olvidada
- **WHEN** un usuario pausa a los 10 minutos y no vuelve en una hora
- **THEN** la sesión queda guardada con 10 minutos y puede empezar otro pomodoro

#### Scenario: Seguir demasiado tarde
- **WHEN** ese usuario intenta seguir con él
- **THEN** el sistema lo rechaza diciendo que ya ha terminado

### Requirement: Terminar un pomodoro
Un pomodoro SHALL terminar solo al cumplirse su duración, aunque no haya ninguna web abierta, y contar como completo. El usuario SHALL poder terminarlo antes: con 5 minutos dedicados o más, SHALL guardarse el tiempo real sin contar como completo; con menos, no SHALL guardarse.

#### Scenario: Web cerrada
- **WHEN** un usuario empieza un pomodoro de 25 minutos, cierra la web y vuelve al cabo de tres horas
- **THEN** la sesión consta con 25 minutos, completa y con su final a la hora prevista

#### Scenario: Interrumpido
- **WHEN** un usuario termina a los 12 minutos
- **THEN** se guardan 12 minutos y no cuenta como pomodoro completo

#### Scenario: Demasiado corto
- **WHEN** un usuario termina a los 3 minutos
- **THEN** no se guarda nada y la respuesta lo indica

#### Scenario: Terminar cuando ya había terminado
- **WHEN** un usuario pulsa terminar justo después de cumplirse la duración
- **THEN** la sesión sigue completa y no aparece ningún error

### Requirement: Descartar una sesión
El sistema SHALL permitir descartar una sesión propia, en marcha o ya terminada. Descartarla SHALL borrarla, y su tiempo SHALL dejar de contar.

#### Scenario: Descartar en marcha
- **WHEN** un usuario descarta a los 15 minutos el pomodoro en marcha
- **THEN** no queda ninguna sesión guardada y puede empezar otro

#### Scenario: Descartar una terminada
- **WHEN** un usuario descarta una sesión de 25 minutos que dejó correr sin trabajar
- **THEN** desaparece de «Hoy» y el tiempo dedicado baja 25 minutos

### Requirement: Tiempo dedicado
El sistema SHALL devolver el tiempo dedicado a una tarea o a un elemento: el total, el de la semana en curso, de lunes a domingo en la zona del usuario, y los pomodoros completos de cada uno. El de un elemento SHALL sumar el de todos sus descendientes, archivados o no. Un pomodoro en marcha o en pausa no SHALL contar hasta que termine. Una sesión SHALL contar en la semana en que empezó.

#### Scenario: Suma de descendientes
- **WHEN** «Cálculo» tiene 50 minutos, «Física» 25, y ambas cuelgan de «Universidad»
- **THEN** «Universidad» tiene 1 hora y 15 minutos

#### Scenario: Interrumpidos
- **WHEN** una tarea tiene un pomodoro completo de 25 minutos y uno interrumpido de 12
- **THEN** su tiempo dedicado es de 37 minutos y un pomodoro completo

### Requirement: Las sesiones nunca cruzan usuarios
Una sesión SHALL poder leerse, cambiarse o descartarse solo por su propietario. Una sesión, una tarea o un elemento de otro usuario SHALL tratarse como inexistente. Borrar un usuario SHALL borrar sus sesiones. Ningún registro SHALL contener el título de la tarea ni el nombre del elemento.

#### Scenario: Sesión ajena
- **WHEN** un usuario intenta pausar, terminar o descartar una sesión de otro
- **THEN** el sistema responde que no existe y la sesión no cambia

#### Scenario: Tarea ajena
- **WHEN** un usuario intenta empezar un pomodoro en una tarea de otro
- **THEN** el sistema responde que no existe

### Requirement: [FRONT] Empezar desde donde se trabaja
La web SHALL permitir empezar un pomodoro desde «Hoy», desde el detalle de una tarea no hecha y desde un bloque reservado de una tarea no hecha o de un elemento no archivado. SHALL abrir un diálogo con el elemento, la tarea opcional y la duración. Desde una tarea o su bloque SHALL venir con ambos puestos; desde el bloque de un elemento, con el elemento y sin tarea; desde «Hoy», con el ámbito del filtro o, sin filtro, el último usado en ese dispositivo. Si falla, el diálogo SHALL seguir abierto con lo elegido y el error.

#### Scenario: Desde un bloque
- **WHEN** un usuario pulsa en «Calendario» el bloque de «Práctica 2» y elige empezar un pomodoro
- **THEN** el diálogo se abre con «Cálculo» y «Práctica 2», y basta con confirmar

#### Scenario: Desde el rato de un ámbito
- **WHEN** un usuario pulsa en «Calendario» el rato de «Universidad» y elige empezar un pomodoro
- **THEN** el diálogo se abre con «Universidad», sin tarea, y permite elegir una de las suyas

#### Scenario: Solo ámbito
- **WHEN** un usuario elige «Universidad» en «Hoy» y deja la tarea vacía
- **THEN** puede empezar el pomodoro

#### Scenario: Cambiar de elemento
- **WHEN** un usuario con una tarea elegida cambia el elemento por otro
- **THEN** la tarea se vacía y solo se ofrecen las no hechas del elemento nuevo y sus descendientes

#### Scenario: Ya hay uno en marcha
- **WHEN** un usuario con un pomodoro en marcha pulsa empezar en otra tarea
- **THEN** la web muestra el que está en marcha en lugar del diálogo

### Requirement: [FRONT] Temporizador visible
Con un pomodoro en marcha o en pausa, toda página con la sesión iniciada SHALL mostrar el tiempo que queda y en qué se trabaja, con acciones para pausar o seguir, terminar y descartar. Descartar SHALL pedir confirmación. El tiempo SHALL ser correcto tras recargar, suspender el equipo o volver a la pestaña, y el título de la pestaña SHALL mostrarlo. No SHALL tapar la navegación ni el contenido a 375px.

#### Scenario: Recargar
- **WHEN** un usuario recarga la página a los 10 minutos de un pomodoro de 25
- **THEN** el temporizador sigue en 15 minutos

#### Scenario: Navegar
- **WHEN** un usuario pasa de «Hoy» a una nota con un pomodoro en marcha
- **THEN** sigue viendo el temporizador

#### Scenario: Cambiado en otro dispositivo
- **WHEN** un usuario pausa en el móvil y vuelve a la pestaña del ordenador
- **THEN** el temporizador aparece en pausa

#### Scenario: Sin conexión
- **WHEN** falla la petición de pausar
- **THEN** la web muestra el error y el temporizador sigue como estaba

#### Scenario: Lector de pantalla
- **WHEN** un usuario usa un lector de pantalla con un pomodoro en marcha
- **THEN** puede leer el tiempo que queda y usar las acciones, sin que se anuncie cada segundo

### Requirement: [FRONT] Al terminar un pomodoro
Al cumplirse la duración con la web abierta, SHALL avisar en pantalla y con un sonido, que respeta «Sonido al completar», y vibrar donde se pueda. SHALL ofrecer descansar, empezar otro igual y, si tiene tarea, marcarla como hecha. Ninguna SHALL ocurrir sin que el usuario la elija.

#### Scenario: Marcar la tarea
- **WHEN** termina un pomodoro de «Práctica 2» y el usuario elige marcarla como hecha
- **THEN** la tarea queda hecha, con el mismo efecto que desde su detalle

#### Scenario: No elegir nada
- **WHEN** el usuario cierra el aviso
- **THEN** la sesión queda guardada y la tarea no cambia

#### Scenario: Sonido desactivado
- **WHEN** «Sonido al completar» está desactivado
- **THEN** el aviso aparece sin sonido

#### Scenario: Terminó con la web cerrada
- **WHEN** el usuario abre la web horas después de que terminara
- **THEN** ve la sesión en «Hoy», sin sonido ni temporizador

### Requirement: [FRONT] Descansos
Tras un pomodoro completo, la web SHALL proponer un descanso corto o, cada cierto número de pomodoros completos seguidos, uno largo. El descanso SHALL mostrarse como cuenta atrás en lugar del temporizador, avisar al acabar y poder saltarse. No SHALL guardarse ni contar como tiempo dedicado. La serie SHALL llevarse en ese dispositivo y empezar de nuevo tras un descanso largo o dos horas sin pomodoros.

#### Scenario: Descanso corto
- **WHEN** termina el primer pomodoro y el usuario elige descansar
- **THEN** empieza una cuenta atrás de 5 minutos

#### Scenario: Descanso largo
- **WHEN** termina el cuarto pomodoro completo seguido
- **THEN** la web propone un descanso de 15 minutos

#### Scenario: Empezar sin esperar
- **WHEN** el usuario empieza un pomodoro durante el descanso
- **THEN** el descanso acaba y empieza el pomodoro

### Requirement: [FRONT] Ajustar el ciclo
La web SHALL permitir cambiar la duración del pomodoro, de 10 a 120 minutos; la del descanso corto, de 1 a 30; la del largo, de 5 a 60; y cada cuántos pomodoros llega el largo, de 2 a 8. SHALL empezar en 25, 5, 15 y 4, y recordarse en ese dispositivo. Cambiarlos no SHALL afectar al pomodoro en marcha.

#### Scenario: Ciclo recordado
- **WHEN** un usuario pone pomodoros de 50 minutos y descansos de 10, y otro día abre el diálogo
- **THEN** el diálogo propone 50 minutos

#### Scenario: Valor fuera de rango
- **WHEN** un usuario escribe un pomodoro de 200 minutos
- **THEN** la web indica el máximo y no lo guarda
