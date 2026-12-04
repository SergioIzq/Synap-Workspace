# Reglas del repositorio de specs multi-repo (AGENTS.md)

Este repositorio contiene **solo especificación**: specs, changes y comandos OpenSpec de un cliente. El código se edita en los repositorios hermanos. OpenCode lo carga directamente; Claude Code llega mediante `CLAUDE.md`.

## Datos del cliente: `workspace.yaml`

Todo lo específico del cliente está en [`workspace.yaml`](workspace.yaml): nombre, ramas, repos de código (id, ruta, URL, stack, alcance, build, regla de documentación `revision_docs`, modo de `grafo`), exclusiones del grafo y lo que queda fuera de alcance. **Léelo antes de actuar.** Los comandos `/montrel:*` y este fichero son genéricos: nunca escribas en ellos datos de un cliente.

Sesión de trabajo: abrir Claude Code en este repo con un `--add-dir <ruta>` por cada repo de `workspace.yaml`.

## Dónde viven las specs

- **Todas las specs y changes viven solo en `openspec/` de este repo.** Specs por capacidad de negocio, no por repo; lo exclusivo de un repo se marca con su id en mayúsculas (`[<ID>]`).
- El `openspec/` de un repo de código, si existe, **nunca se lee, se edita ni se usa como contexto**. Si contradice una spec de este repo, manda este repo.
- Las specs empiezan de cero y crecen con los changes: si un change toca comportamiento que ya existe pero aún no tiene spec, se describe como `ADDED` con el comportamiento resultante.
- Si un trabajo cae en `fuera_de_alcance`, se trabaja con el flujo propio de ese repo, no con este.

## Normas

- Specs y changes **solo** se editan en este repo; el código, solo en los repos de `workspace.yaml`.
- Gitflow en todos los repos: `ramas.integracion` es la base y las ramas de `ramas.protegidas` no reciben push directo. Cambios de rama solo con árbol limpio; actualizaciones `pull --ff-only`; nunca forzar, descartar ni hacer stash automático.
- Paso a producción en todos los repos, incluido este: lo fusionado en `ramas.integracion` llega a `main` solo con la PR `develop → main` (merge commit), que crea el tag `vX.Y.Z` y, en los repos de código, despliega. Un trabajo no está terminado mientras siga solo en `develop`; en los repos de código, el back va antes que un front que dependa de él. Al fusionarla, el workflow «Sincronizar develop con main» (`.github/workflows/sync-develop.yml`) abre y fusiona la PR `main → develop` para que las dos ramas no diverjan; si no puede (conflictos o reglas), la deja abierta para hacerlo a mano.
- Misma rama `feature/<change>` en cada repo afectado. Referencia el change y su seguimiento en commits y PRs (ver «Seguimiento»).
- Las ramas de trabajo viven lo que su PR: los repos tienen activado *Automatically delete head branches*, así que GitHub borra la remota al fusionar, y la «Reconciliación» borra la local.
- `tasks.md` se agrupa por repo con cabeceras `## N. <nombre> (<id>)` tomadas de `workspace.yaml`.
- Archivar un change cuando su implementación esté terminada y sus PRs de código fusionadas: `/montrel:archive` abre o completa las PRs de código y espera a que estén fusionadas; después archiva, abre la PR del repo de specs, cierra el issue y reconcilia los repos.
- Idioma de documentación, comentarios y mensajes: español. En los repos con `revision_docs`, esa regla se revisa en los ficheros tocados antes del commit.
- Commits con rutas explícitas y mensaje UTF-8 sin BOM mediante `git commit -F <fichero>`; nunca `git commit -m`, `git add -A` ni `--no-verify`. Verifica con `git log -1 --format=%B`. Cada repo se comitea en su propio repo; nunca mezcles ficheros de repos distintos. No incluyas líneas `Co-Authored-By`.

## Seguimiento

`seguimiento` de `workspace.yaml` decide dónde se sigue cada funcionalidad: **1 change = 1 issue o work item**. El repo guarda el qué y el porqué (specs, proposal, design, tasks); el issue, quién, cuándo y en qué estado. Las tareas no se duplican en el issue: viven en `tasks.md`.

- La referencia `<ref>` (`<repo>#<n>` en `github`, `AB#<n>` en `azure-boards`) es la primera línea del `proposal.md`: `Seguimiento: <ref>`.
- `github`: `propose` crea o vincula el issue y le pone la etiqueta de propuesta; `apply` lo marca en curso y lo asigna; `archive` lo deja cerrado, con un comentario que resume sus PRs y commits.
  - **Vínculo con las PRs.** Las PRs de los repos de código y la PR de specs de `archive` terminan con `Closes <ref>`: así aparecen en *Development* del issue y en «Linked pull requests» del Project, y la primera que se fusiona en `ramas.integracion` (rama por defecto) cierra el issue. Las demás PRs del repo de specs (la de la propuesta, por ejemplo) llevan `Refs <ref>`, porque fusionarlas no termina el change. Los commits llevan siempre `Refs <ref>`: un `Closes` en un commit cerraría el issue al subirlo.
- **Project (`github`, si existe `seguimiento.project`).** Cada cambio de fase del issue (etiqueta o cierre) también lo mueve en el Project, en el mismo paso: `gh project item-add <numero> --owner <owner> --url <url del issue> --format json --jq .id` (si ya está, devuelve su item) y `gh project item-edit --id <item> --project-id <id> --field-id <id de Status> --single-select-option-id <id de la opción>`. El id del Project sale de `gh project view <numero> --owner <owner> --format json --jq .id`; los de Status y su opción `project.estados.<fase>`, de `gh project field-list <numero> --owner <owner> --format json` buscando por nombre. No guardes ids en ficheros. Si la opción no existe o falla, avisa y sigue: la etiqueta manda.
  - **Fases del Project.** `idea` → `propuesta` (`propose`) → `en_curso` (`apply`) → `en_develop` (`archive`: todo fusionado en `ramas.integracion`) → `hecho` (la «Reconciliación», cuando todas sus PRs han llegado a `main`). Un trabajo no está hecho mientras siga solo en `develop`.
- `azure-boards`: el work item es del tipo `seguimiento.tipo_work_item`; `propose` lo crea o vincula con la etiqueta de tipo de change y, al proponer, lo pasa a `estados.en_curso` y lo asigna; `apply` solo corrige lo que falte (estado o asignado); las PRs de código llevan `#<n>` (Azure Repos lo enlaza); la PR de specs de `archive` lleva `Fixes #<n>` y, al completarse con *Complete associated work items*, lo pasa a `estados.cerrado`. `<n>` sale de `Seguimiento: AB#<n>` (se acepta también `#<n>`).
- **Tipo de change.** Cada change tiene **un** tipo, con el mismo vocabulario que los commits: comportamiento nuevo `feature`, corrección de un defecto o bug `fix`, reestructurar sin cambiar comportamiento `refactor`, solo documentación `docs`, solo pruebas `test`, tooling/dependencias/CI/procesos `chore`, publicación `release`. Se infiere de la descripción y, cuando existe, del `Why` del `proposal.md`; si es ambiguo, se elige el más cercano y se dice.
- **Tipo de issue (`github`, si existe `seguimiento.tipos`).** El issue lleva el Issue Type nativo `seguimiento.tipos.<tipo de change>`, que debe existir en el owner (los commands no lo crean). `gh` no tiene flag para el tipo, así que va por GraphQL: el id del issue sale de `gh issue view <n> --repo <repo> --json id --jq .id`; el del tipo, de `gh api graphql -f query='{repository(owner:"<owner>",name:"<nombre>"){issueTypes(first:25){nodes{id name}}}}'` buscando por nombre; y se pone con `gh api graphql -f query='mutation($i:ID!,$t:ID!){updateIssueIssueType(input:{issueId:$i,issueTypeId:$t}){issue{issueType{name}}}}' -f i=<id del issue> -f t=<id del tipo>`. No guardes ids en ficheros. Si el issue ya tiene tipo, no lo cambies; si el tipo no existe o falla, avisa y sigue.
- **Tipo de change (etiqueta, `azure-boards`).** El proceso Basic no distingue bug de feature en el tipo de work item, así que el tipo de change va como **una** etiqueta con su nombre. Al reconciliar etiquetas, quita cualquier otra etiqueta de este vocabulario y conserva las demás. Azure sustituye la lista entera: escríbela separada por `; `.
- **Asignado (`azure-boards`).** La cuenta de Azure autenticada: `az account show --query user.name -o tsv`. Nunca uses el email de git (puede no ser el de la cuenta de Azure). Tras actualizar, lee `System.AssignedTo`; si Azure rechazó la cuenta o el campo sigue vacío, no reintentes con otro valor: avisa y sigue sin asignar. Si el work item ya tiene asignado, no lo cambies.
- Las escrituras en el issue o work item (crear, comentar, etiquetar, asignar, cambiar de estado) son parte del gitflow automático: se hacen sin preguntar y se informan. Las etiquetas no se crean desde los commands.

## Reconciliación

Procedimiento común con el que empiezan `propose`, `apply` y `archive`, y con el que termina `archive`. Recorre este repo (ruta `.`) y cada repo de `workspace.yaml`, lo ejecuta sin preguntar y muestra una tabla con lo que hizo. Nunca borra trabajo que no esté en `origin/<ramas.integracion>` ni toca un árbol con cambios sin commitear.

1. `git -C "<ruta>" fetch origin --prune`.
2. **Rama actual.** Si es `ramas.integracion` y el árbol está limpio, `git -C "<ruta>" pull --ff-only`. Si es una rama de trabajo ya fusionada (`git -C "<ruta>" rev-list --count origin/<integracion>..HEAD` es 0) y su remota ya no existe, cambia a `ramas.integracion` y actualízala. Con cambios sin commitear, no cambia de rama: solo lo informa.
3. **Ramas locales.** Borra con `git -C "<ruta>" branch -D <rama>` las ramas de trabajo que no son la actual y cuyo `rev-list --count origin/<integracion>..<rama>` es 0. Se usa `-D` porque `-d` compara con la remota, que puede seguir apuntando a un commit anterior; la comprobación del `rev-list` es la garantía. Una rama con commits que no están en `origin/<integracion>` no se borra nunca: se avisa (es trabajo sin fusionar o sin PR).
4. **Ramas remotas.** Una `origin/<rama>` de trabajo con `rev-list` 0 y sin PR abierta (`gh pr list --repo <repo> --head <rama> --state open`) se borra con `git -C "<ruta>" push origin --delete <rama>`. Normalmente no queda ninguna: GitHub las borra al fusionar.
5. **Paso a producción.** Si `git -C "<ruta>" rev-list --count origin/main..origin/<integracion>` es mayor que 0, informa de que ese repo tiene trabajo pendiente de la PR `develop → main`.
6. **Fase `hecho` (`github` con `seguimiento.project`).** Para cada issue del Project en `project.estados.en_develop`, busca sus PRs fusionadas en cada repo (`gh pr list --repo <repo> --state merged --search "<ref> in:body" --json number,mergeCommit`). Si los merge commits de todas están en `origin/main` (`git merge-base --is-ancestor <sha> origin/main`), pásalo a `project.estados.hecho` según «Project».

## Gitflow automático

Los commands ejecutan el gitflow **sin pedir confirmación**, y al terminar cada paso informan de lo que hicieron (rama, commit, PR, issue y Project, con sus URLs):

- crear ramas `feature/<change>` o cambiar a ellas, con el árbol limpio;
- commitear con la convención Montrel, hacer push, crear PRs con el título y el cuerpo que redactan y fusionarlas;
- escribir en el issue o work item y en el Project;
- compilar antes de implementar, revisar `revision_docs` y reconciliar los repos.

**Fusión de PRs.** Toda PR que crea un command se fusiona con merge commit (`gh pr merge --merge`) en cuanto pasan sus checks obligatorios (`gh pr checks --watch --required`).

- **Checks y reglas:** nunca se saltan, ni con `--admin` ni con nada parecido. Si un check falla, se para y se informa.
- **Paso a producción** (`develop → main`): despliega, así que se abre solo cuando el usuario lo pide («llévalo a producción»). Una vez abierto, se fusiona igual, y después se comprueba el despliegue: el workflow de CI de `main` termina en verde y crea su tag.

Siguen preguntando con AskUserQuestion solo en estos casos:

- **Ambigüedad real:** qué change, qué construir, qué repo cuando no se deduce, o una decisión de diseño.
- **Algo falla o choca:** una build o un test, un conflicto, un push rechazado, una PR ya abierta que no es la esperada.
- **Trabajo que no es del gitflow:** cambios sin commitear ajenos al change, ramas con commits sin fusionar, instalar software o cambiar ajustes de GitHub.

Las reglas de seguridad no cambian: nunca `--force`, `--no-verify`, `--amend`, `git add -A`, stash automático ni borrar trabajo que no esté en `ramas.integracion`.

## Comandos Montrel

| Fase | Comando |
|---|---|
| Explorar | `/montrel:explore` |
| Proponer | `/montrel:propose` |
| Aplicar | `/montrel:apply` |
| Actualizar planificación | `/montrel:update` |
| Sincronizar specs | `/montrel:sync` |
| Pull request (por repo) | `/montrel:pull-request` |
| Archivar | `/montrel:archive` |
| Grafo de código unificado | `/montrel:graph` |

No invoques `opsx-*` directamente en el flujo normal; cada wrapper delega en el suyo.

## graphify

`graphify-out/graph.json` de este repo es un grafo unificado de todos los repos de `workspace.yaml` (artefacto local, generado con `/montrel:graph`). El campo `repo` de cada nodo indica su repo.

- Para preguntas sobre el código, usa primero `graphify query "<pregunta>"`, `graphify path "<A>" "<B>"` o `graphify explain "<concepto>"` desde este repo. Lee ficheros o usa grep solo si el grafo no basta.
- El grafo propio de un repo de código (`<ruta>/graphify-out/`) es de ese repo: se lee, pero **nunca se regenera ni se modifica** desde aquí. Nunca ejecutes `graphify update`, `extract` sin `--out` ni `hook install` en los repos de código.
- Tras modificar código, recomienda `/montrel:graph`; no lo ejecutes sin que el usuario lo pida.
- graphify es opcional. Si no está instalado (falla `graphify --version` y `python -m graphify --version`), trabaja con grep y lectura de ficheros y sugiere `/montrel:graph`, que ofrece instalarlo. Nunca instales nada sin confirmación explícita.
