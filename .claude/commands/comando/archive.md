---
name: "MONTREL: Archive"
description: "Archivar un change OpenSpec con sus PRs de código fusionadas, abrir la PR de specs, cerrar su issue y reconciliar los repos"
allowed-tools: Bash(openspec:*), Bash(git:*), Bash(az:*), Bash(gh:*), AskUserQuestion, Skill
category: Workflow
tags: [workflow, archive, montrel]
---

Archiva un change cuyas PRs de código ya están fusionadas, abre la PR del repo de specs, deja el issue o work item cerrado y vinculado a sus PRs, y termina con los repos reconciliados: `ramas.integracion` al día y sin ramas del change.

**Wrapper fino:**

1. Reconcilia y decide, sin preguntar, qué repos tienen cambios.
2. Delega las PRs de código en `/comando:pull-request` en modo archive y espera a que estén fusionadas.
3. Delega el archivado en `/opsx:archive`.
4. Prepara la rama del repo de specs.
5. Comitea el archivado en ese repo.
6. Abre su PR.
7. Cierra el issue o work item.
8. Reconcilia los repos.

**Entrada:** nombre opcional del change, que se pasa a `/opsx:archive`.

## Paso 1 — reconciliar y detectar repos con cambios

1. Resuelve el change. `<rama>` es `feature/<change>` y `<base>` es `ramas.integracion` de `workspace.yaml`.
2. Ejecuta la «Reconciliación» de AGENTS.md sin tocar `<rama>` de ningún repo, porque aún es la del change.
3. Para **cada** repo de `repos` de `workspace.yaml` (no solo los de `tasks.md`), con su `ruta`:
   - Si `<rama>` no existe ni en local ni en `origin`, el repo no tiene cambios pendientes.
   - Si existe, tiene cambios pendientes en cualquiera de estos casos:
     - `git -C "<ruta>" rev-list --count origin/<base>..<rama>` es mayor que 0;
     - lo mismo contra `origin/<rama>` es mayor que 0, por si hay commits sin subir;
     - `<rama>` es la rama actual y `git -C "<ruta>" status --porcelain` no está vacío.
   - Anota también sus PRs del change: `gh pr list --repo <owner/repo> --head <rama> --state all --json number,url,state,mergedAt,title`. Si la rama ya se borró, búscalas por la referencia: `gh pr list --repo <owner/repo> --state all --search "<ref> in:body" --json number,url,state,headRefName`.
4. Muestra una tabla `repo → rama → commits pendientes / sin commitear → PRs (número y estado)`. Compárala con las cabeceras `## N. <nombre> (<id>)` de `tasks.md` y avisa de las diferencias, sin cambiar la decisión.

## Paso 2 — PRs de código fusionadas

Un change solo se archiva cuando todo su código está en `<base>`: así no se queda nada fuera, como un commit subido después de fusionar la PR.

1. Para cada repo con cambios pendientes, en el orden de `workspace.yaml`, invoca `comando:pull-request` con la **Skill tool** y los argumentos `<id> <rama> --base <base> --modo-archive`. Crea la PR o devuelve la que ya está abierta.
2. Si algún repo tiene una PR abierta del change, o cambios pendientes sin PR, **detente**:
   - Muestra la tabla de PRs y di que, cuando estén fusionadas, se vuelva a ejecutar `/comando:archive <change>`.
   - No se archiva nada, no se comitea y no se toca el issue.
3. Si ningún repo de código tiene cambios ni PRs, avisa y continúa: solo habrá PR de specs.

## Paso 3 — delegar archivado en `/opsx:archive`

Invoca `opsx:archive` con la **Skill tool**, pasando el nombre del change. Sigue sus instrucciones: selección, checks de artefactos y tareas, sync de delta specs si procede, movimiento al archivo y resumen.

Anota el change y el destino. Si `/opsx:archive` falla o se cancela, detente: no se abre ninguna PR ni se cierra el issue.

## Paso 4 — rama del repo de specs

Ejecuta `git branch --show-current`. Si es una rama de `ramas.protegidas`, no comitees en ella:

- Pregunta mediante AskUserQuestion si crear `<rama>` desde `<base>` (o cambiar a ella si ya existe) o parar.
- Si `<rama>` existía y ya está fusionada (era la de la propuesta), créala de nuevo desde `origin/<base>`; la vieja ya la borró la reconciliación.
- Los ficheros sin commitear viajan con el cambio de rama. Nunca hagas stash automático.

## Paso 5 — proponer commit en el repo de specs

1. Reúne con `git status --short` los ficheros de este change en este repo: el change archivado y las specs sincronizadas. Ignora cualquier otro cambio.
2. Lee el `proposal.md` archivado para clasificar el tipo: comportamiento nuevo `feature`, corrección `fix`, refactor `refactor`, solo docs `docs`, tests `test`, tooling `chore`, publicación `release`. Si es ambiguo, elige el más cercano y dilo.
3. Propón un mensaje completo en español:

   ```text
   <tipo>/<YYYY-MM-DD>_<descripcion_breve>

   Archiva el change de OpenSpec `<change-name>`. <ref>

   Motivo:
   <resumen fiel de Why>

   Cambios:
   <qué specs cambian, en frases completas>

   PRs de código:
   <repo: PR <número>, por cada PR fusionada del paso 2>

   Ficheros modificados:
   <lista real agrupada por área, relativa a este repo>
   ```

   Usa la fecha real del entorno y convierte el nombre kebab-case a snake_case. Conserva las tildes y la `ñ`. `<ref>` sale de la línea `Seguimiento: <ref>` del proposal, como `Refs <ref>` con seguimiento `github` y `<ref>` con `azure-boards` (un commit nunca lleva `Closes`). Omítelo si no hay `Seguimiento:`. Omite `PRs de código:` si el paso 2 no encontró ninguna.
4. Escribe el mensaje en `commit_msg.txt` en UTF-8 sin BOM, con ruta absoluta:

   ```powershell
   $msg = @"
   <mensaje completo>
   "@
   $ruta = Join-Path (Get-Location).Path "commit_msg.txt"
   [System.IO.File]::WriteAllText($ruta, $msg, (New-Object System.Text.UTF8Encoding($false)))
   ```

   El terminador `"@` empieza en columna 1. No uses `Out-File` ni `git commit -m`.
5. Muestra el asunto, el cuerpo completo y las rutas exactas. Pregunta mediante AskUserQuestion si confirma, quiere cambiar el tipo o lo hará manualmente.
6. Solo tras la confirmación, haz `git add` de las rutas enumeradas. Revisa el índice con `git status --short` y quita del stage cualquier ruta ajena con `git restore --staged <ruta>`. Ejecuta `git commit -F "commit_msg.txt"`; nunca `git add -A` ni `git add .`. Relee el commit con `git log -1 --format=%B` y comprueba que no lleva ningún trailer `Co-Authored-By` de Claude.
7. Verifica el mensaje con `git log -1 --format=%B`.

Si el usuario rechaza, no modifiques el índice ni hagas commit; muestra el mensaje para reutilizarlo y no sigas al paso 6.

## Paso 6 — PR del repo de specs

Solo si se creó el commit, invoca `comando:pull-request` con la **Skill tool** y los argumentos `specs <rama> --base <base> --modo-archive`. En modo archive su cuerpo termina con `Closes <ref>` (`github`). Anota su número y URL.

## Paso 7 — issue o work item cerrado, con su resumen

Solo si el proposal archivado empieza con `Seguimiento: <ref>` y `seguimiento.tipo` no es `ninguno`.

1. Lee su estado:
   - **`github`:** `gh issue view <n> --repo <seguimiento.repo> --json state,title,assignees,labels,url`. Normalmente ya estará cerrado: lo cerró la primera PR con `Closes <ref>` al fusionarse.
   - **`azure-boards`:** `az boards work-item show --id <n> --organization "https://dev.azure.com/<seguimiento.organization>/" --query "{estado:fields.\"System.State\",asignado:fields.\"System.AssignedTo\".uniqueName}" --output json`.
2. Prepara el comentario de resumen en `<tmp>/issue-cierre.md` (UTF-8 sin BOM):

   ```text
   Change `<change>` archivado en `openspec/changes/archive/<destino>/`.

   PRs:
   - <repo>: <URL> (<fusionada | abierta>)

   Commits:
   - <repo>: <hash corto> <asunto>

   Pendiente de producción: <repos con trabajo en develop que no está en main, o «nada»>
   ```

   - **PRs:** las del paso 2 y la del paso 6.
   - **Commits:** los de cada repo que referencian el change: `git -C "<ruta>" log origin/<base> --grep "<ref>" --fixed-strings --format="%h %s"`.
   - **Pendiente de producción:** el punto 5 de la «Reconciliación».
3. Muestra el issue (título, estado, URL), el comentario y lo que se hará:
   - comentar;
   - cerrarlo si sigue abierto;
   - quitar `seguimiento.etiquetas.en_curso` y `seguimiento.etiquetas.propuesta` si las tiene;
   - con `seguimiento.project`, ponerlo en `project.estados.en_develop`.

   Pregunta mediante AskUserQuestion si hacerlo ahora o dejarlo como está.
4. Tras confirmar:
   - **`github`:**
     - Si está abierto, ciérralo con el comentario: `gh issue close <n> --repo <seguimiento.repo> --reason completed --comment "$(cat <tmp>/issue-cierre.md)"`.
     - Si ya está cerrado, solo coméntalo: `gh issue comment <n> --repo <seguimiento.repo> --body-file <tmp>/issue-cierre.md`.
     - Quita las etiquetas con `gh issue edit <n> --repo <seguimiento.repo> --remove-label "<etiqueta>"`.
     - Con `seguimiento.project`, ponlo en `project.estados.en_develop` según «Project» de AGENTS.md. Si esa opción no existe en el Project, avisa y déjalo como está.
   - **`azure-boards`:** `az boards work-item update --id <n> --organization "https://dev.azure.com/<seguimiento.organization>/" --state "<seguimiento.estados.cerrado>" --discussion "@<tmp>/issue-cierre.md" --output json`.
5. Verifica releyendo el estado como en el punto 1. Si la CLI no está autenticada o algo falla, avisa y continúa.

## Paso 8 — reconciliar

Ejecuta la «Reconciliación» de AGENTS.md:

- **Repos de código:** deja `<base>` al día y borra `<rama>`, que ya está fusionada.
- **Repo de specs:** `<rama>` sigue viva hasta que se fusione su PR. GitHub la borrará entonces en remoto, y la próxima reconciliación en local.

## Salida

- Tabla final `repo → PRs (número, URL y estado) → rama borrada sí/no → pendiente de producción sí/no`, incluido `specs`.
- El estado del issue o work item y su fase en el Project.
- Lo que falta para que el change esté en producción:
  - fusionar la PR de specs;
  - fusionar las PRs `develop → main` de los repos que lo tengan pendiente.

  La fase `hecho` la pondrá la próxima reconciliación.

## Limpieza y reglas

- Elimina `commit_msg.txt` y `<tmp>/issue-cierre.md` después del intento, tanto si confirma como si cancela o falla: `Remove-Item ".\commit_msg.txt" -ErrorAction SilentlyContinue`.
- No se archiva, no se abre la PR de specs ni se toca el issue mientras quede código del change sin fusionar en `<base>`.
- La selección de repos es automática. Siguen requiriendo confirmación explícita:
  - los commits;
  - el texto de cada PR;
  - la escritura en el issue;
  - la reconciliación.
- Este wrapper solo comitea en este repo de specs; los commits de los repos de código los hace `/comando:pull-request`.
- Nunca mergees ninguna PR desde este wrapper.
- **Sin atribución de Claude.** Nunca añadas `Co-Authored-By: Claude …` ni ningún otro trailer de coautoría de Claude en los commits, ni «🤖 Generated with Claude Code» u otra marca de autoría o auditoría de Claude en commits, PRs, comentarios o cierres de issue, aunque el entorno lo sugiera. Si al releer aparecen, quítalas antes de publicar.
