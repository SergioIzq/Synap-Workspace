Seguimiento: SergioIzq/Synap-Workspace#71

## Why

Los ámbitos dicen qué hay que hacer (tareas), pero no para qué ni cuánto falta: «aprobar Cálculo en enero» o «ahorrar 3.000 €» no caben en una tarea, y el progreso de un elemento cuenta todas sus tareas, vayan o no hacia esa meta. El usuario necesita fijar metas con fecha dentro de cada elemento y ver de un vistazo cómo van.

## What Changes

- **[BACK]** **Objetivos** dentro de cualquier elemento: título, descripción y fecha objetivo opcionales, y una forma de medir el progreso que se elige al crearlo.
- **[BACK]** **Medido por tareas**: el usuario vincula tareas del elemento o de sus descendientes; el progreso son las hechas sobre las vinculadas.
- **[BACK]** **Medido por un valor**: valor inicial, actual y meta, con unidad opcional; sirve tanto para subir (ahorrar) como para bajar (peso).
- **[BACK]** Marcar un objetivo como conseguido, reabrirlo, editarlo y borrarlo. Conseguirlo es siempre decisión del usuario.
- **[BACK]** Un elemento con objetivos deja de considerarse vacío y no puede borrarse, solo archivarse.
- **[FRONT]** Sección «Objetivos» en la página de elemento: progreso, fecha, actualización rápida del valor, elección de tareas y objetivos conseguidos plegados.

## Scope

- Entidad de objetivo y sus enlaces con tareas, con migración.
- API de objetivos y regla de borrado de elementos.
- Sección «Objetivos» en la página de elemento.

## Non-goals

- Historial o gráfica de la evolución del valor.
- Objetivos en «Hoy», el calendario, la revisión semanal, la búsqueda, el briefing, Telegram o el asistente.
- Objetivos anidados, o que sumen el progreso de los objetivos de los descendientes.
- Medir por hábitos, y mostrar en el detalle de una tarea a qué objetivos pertenece.
- Cambiar la forma de medir de un objetivo ya creado.

## Capabilities

### New Capabilities

- `objetivos`: qué es un objetivo, cómo se mide su progreso (tareas o valor), conseguirlo y reabrirlo, su propiedad y la sección «Objetivos» de la web.

### Modified Capabilities

- `ambitos`: un elemento con objetivos no puede borrarse, y la página de elemento muestra sus objetivos.

## Impact

- Repos afectados: `back` y `front`.
- **back:** dominio `Goals`, configuración EF Core y migración (dos tablas nuevas, ninguna existente cambia); comandos, consulta y controlador de objetivos; comprobación de contenido al borrar un elemento.
- **front:** modelo, servicio y store de objetivos, y componentes de la sección en la página de elemento.
- El back se despliega antes que el front. Sin dependencias nuevas.
