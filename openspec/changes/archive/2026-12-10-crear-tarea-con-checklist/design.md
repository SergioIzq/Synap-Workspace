## Context

- **[BACK]** Los ítems de la checklist ya forman parte del agregado `WorkTask`.
  - `WorkTask.AddItem` (`Synap.Domain/Tasks/WorkTask.cs:133`) valida el límite de 100 ítems y delega en `ChecklistItem.Create` la validación del texto.
  - Los handlers de checklist (`Synap.Application/Features/Tasks/ChecklistCommands.cs`) solo cambian el agregado y llaman a `SaveChangesAsync`: EF persiste los ítems por la navegación.
  - La creación (`CreateTaskCommandHandler`, `TaskCommands.cs`) hace `WorkTask.Create`, después `CreateAsync` y un único `SaveChangesAsync`.
- **[FRONT]**
  - El formulario rápido (`area-tasks.component.ts:194`) tiene un único input, y `add()` envía `{ title }`.
  - `AreaTasksStore.create` hace el POST, avisa y recarga la lista y los contadores.
  - `TaskInput` (`core/models/task.model.ts:74`) no tiene checklist.
  - En el detalle, la fecha se edita con `<input type="date">` y la prioridad con `p-select`.

Ver proposal.md (Why) y la delta spec de `tareas` para el comportamiento.

## Goals / Non-Goals

**Goals:**
- Que crear una tarea con N pasos sea una sola petición y una sola transacción.
- Reutilizar en la creación la validación de ítems que ya existe, sin duplicar reglas.

**Non-Goals:**
- Cambiar el esquema de base de datos.
- Que la herramienta de crear tareas del asistente (`AssistantAgent`) acepte la checklist: puede hacerse después, porque el contrato ya lo permitirá.
- Rediseñar la página de elemento (eso es `pantallas-a-pantalla-completa`).

## Decisions

### D1. Se valida en el dominio y se persiste como un solo agregado
`WorkTask.Create` recibe un parámetro opcional `IReadOnlyList<string>? checklist`. Después de construir la tarea, añade cada texto con `AddItem`. Si alguno falla, devuelve ese error y no se crea la tarea. Como el handler solo llama a `CreateAsync` si el resultado es correcto, y todo se guarda en un único `SaveChangesAsync`, la operación es atómica sin transacción explícita.

- *Alternativa descartada:* crear la tarea y añadir los ítems en el handler con llamadas separadas. Reparte la regla entre capas y obliga a deshacer si falla a mitad.
- *Alternativa descartada:* que el front haga una petición por ítem. No es atómica y cuesta N+1 peticiones.

El límite de 100 se comprueba antes de crear ningún ítem (`checklist.Count > MaxChecklistItems` → `ChecklistFull`), para no construir 100 ítems y fallar en el 101.

### D2. Contrato de la API
`CreateTaskRequest` y `CreateTaskCommand` ganan `IReadOnlyList<string>? Checklist = null`.
- `null` o lista vacía significa «sin checklist».
- La respuesta no cambia: sigue devolviendo el id de la tarea.
- El back no ignora textos vacíos: los rechaza (spec «Ítem inicial no válido»). Filtrar los pasos vacíos es cosa del front (D4), y así un cliente que envíe un ítem vacío se entera de que lo ha hecho mal.

### D3. Formulario ampliado
Sigue siendo un `<form>` dentro de `area-tasks.component.ts`, con estado local en signals: título, `steps: string[]`, prioridad y fecha.

- **Plegado:** se despliega cuando el título no está vacío y se pliega al crear o al vaciar el título y los pasos.
- **Prioridad:** `p-selectbutton` baja/media/alta, que por defecto es media.
- **Fecha:** `<input type="date">`, como en el detalle.
- **Pasos:** una lista de inputs. La lista arranca con un paso vacío al desplegarse.
- **Enter en el título:** envía el formulario (comportamiento actual).
- **Enter en un paso:** se intercepta con `preventDefault`, se inserta un paso vacío en `index + 1` y se le da el foco por `viewChildren`.
- **Pegar:** se intercepta el evento `paste` con `clipboardData.getData('text')`. Si el texto tiene saltos de línea, se divide y cada línea no vacía (recortada) se inserta a partir de ese paso, sin pasar de 100. Si no los tiene, se deja pegar normal.
- **Límites:** `maxlength` de 200 en cada paso. Al llegar a 100 pasos se deja de ofrecer «Añadir paso» y Enter deja de añadir.
- **Borrar un paso:** botón de borrar en cada uno. Retroceso en un paso vacío lo borra y lleva el foco al anterior.

El formulario se coloca por encima de las dos vistas, igual que hoy, así que vale para lista y tablero sin duplicarlo.

### D4. Store
`AreaTasksStore.create(input)` no cambia de firma: `TaskInput` gana `checklist?: string[]`. El componente envía la checklist ya recortada y sin vacíos, omitiendo el campo si queda vacía. El store ya relanza el error para que el componente conserve lo escrito (spec «Fallo al crear»).

## Risks / Trade-offs

- **El formulario crece en móvil y empuja la lista.** → Solo se despliega con título escrito, y se pliega al crear.
- **Intercepción de Enter y pegar frente a la entrada con IME o el autocorrector de iOS.** → Se ignora Enter cuando `event.isComposing` es verdadero, y en `paste` solo se actúa si el texto contiene `\n`.
- **Choque con los atajos del change `atajos-de-teclado`.** → Las teclas de este formulario solo actúan con el foco dentro de él, y el atajo global `n` ya se ignora dentro de inputs. Ese change las recogerá en su panel de ayuda.

## Migration Plan

Sin migración de datos. Orden de despliegue: el back primero, porque el campo es opcional y compatible con el front actual, y después el front. Para volver atrás basta con revertir el front: el back sigue aceptando peticiones sin checklist.
