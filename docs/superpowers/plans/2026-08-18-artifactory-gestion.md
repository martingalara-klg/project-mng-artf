# Artifactory de Gestión de Proyectos — Plan de Implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Construir el repo template `project-mng-artf` completo: estado (`proyecto.yaml`), constitución (`CLAUDE.md`), 18 slash commands por rol, 5 subagentes, 6 skills de patrones, estructura de docs y configuración — listo para clonarse por cada proyecto nuevo de la software factory.

**Architecture:** El template es 100% artefactos declarativos (markdown + YAML + JSON) que Claude Code interpreta: los comandos son prompts cortos y enfocados que leen el estado desde `proyecto.yaml` y el conocimiento desde `docs/`. No hay código ejecutable propio; la "lógica" vive en las instrucciones y el estado explícito.

**Tech Stack:** Claude Code (slash commands `.claude/commands/`, subagentes `.claude/agents/`, `settings.json`), GitHub CLI (`gh`) para Issues/Projects/Milestones, git, markdown/YAML.

**Spec:** `docs/superpowers/specs/2026-08-18-artifactory-gestion-design.md`

## Global Constraints

- Todo el contenido en **español** (es-AR, voseo), consistente con la metodología de la factory.
- Rama de trabajo: `main` de `project-mng-artf` (el template no usa GitFlow para sí mismo).
- Commits: `<type>: descripción en español` (types: feat, fix, docs, chore). **Nunca** incluir bloque `Co-Authored-By`.
- Los comandos son **genéricos**: nada específico de un proyecto hardcodeado — todo lo variable se lee de `proyecto.yaml`, `equipo/` y `docs/` (spec §2 decisión 8).
- Regla de oro en todos los artefactos: ante ambigüedad **preguntar, nunca inventar**; nada se pisa en silencio; nada se sube a GitHub sin OK previo.
- Enum de fases exacto: `plantilla | contexto | roles | planificacion | ejecucion` (`plantilla` = recién clonado, antes de `/init-proyecto`).
- Enum de roles exacto: `pm | dev | qa | tl`.
- Convención de commits EN PROYECTOS CLONADOS (la escriben CLAUDE.md y los comandos): prefijos `ingesta:`, `historia:`, `minuta:`, `spec:`, `estado:`.
- Los archivos `equipo/*.local.yaml` van **gitignoreados**.
- Verificación de YAML/JSON: `python -c "import yaml,...; yaml.safe_load(...)"` (o `json.load` para JSON). Si `pyyaml` no está disponible, instalar con `pip install pyyaml`.

---

### Task 1: Andamiaje del repo — estructura, estado y gitignore

**Files:**
- Create: `.gitignore`
- Create: `proyecto.yaml`
- Create: `equipo/_ejemplo.yaml`
- Create: `equipo/_ejemplo.local.yaml.md` (documentación del formato local; el `.local.yaml` real nunca se comitea)
- Create: `docs/contexto/intake/.gitkeep`, `docs/contexto/procesados/.gitkeep`
- Create: `docs/contexto/knowledge-base/cliente.md`, `objetivos.md`, `alcance.md`, `sistema-actual.md`, `decisiones.md`, `cronologia.md`, `acuerdos-pendientes.md`, `glosario.md` (8 skeletons)
- Create: `docs/sdd/sistema/.gitkeep`, `docs/sdd/cambios/.gitkeep`
- Create: `docs/gestion/historias/.gitkeep`, `docs/gestion/minutas/.gitkeep`, `docs/gestion/reportes/.gitkeep`

**Interfaces:**
- Produces: el **schema de `proyecto.yaml`** (campos exactos abajo) que TODOS los comandos de las Tasks 5-9 leen y escriben; el schema de `equipo/{nombre}.yaml` y `{nombre}.local.yaml`; las rutas de carpetas que los comandos referencian.

- [ ] **Step 1: Crear `.gitignore`**

```gitignore
# Config local por miembro (rutas de repos en cada máquina) — nunca comitear
equipo/*.local.yaml

# Sistema
.DS_Store
Thumbs.db
```

- [ ] **Step 2: Crear `proyecto.yaml` (estado plantilla)**

```yaml
# ============================================================
# ESTADO DEL PROYECTO — leído por todos los comandos.
# Lo escribe /init-proyecto; después lo actualizan los comandos.
# No editar a mano salvo indicación explícita.
# ============================================================

proyecto:
  nombre: ""            # lo completa /init-proyecto
  cliente: ""
  tipo_trabajo: ""      # evolutivo | greenfield | mixto
  descripcion: ""

fase: plantilla          # plantilla | contexto | roles | planificacion | ejecucion

github:
  org: ""
  repo_gestion: ""       # nombre del repo clonado de este template
  project_number: null   # lo completa /init-proyecto al crear el GitHub Project

# Repos de código sobre los que se trabaja (los declara /init-proyecto).
# Las rutas locales NO van acá: van en equipo/{nombre}.local.yaml de cada miembro.
repos_codigo: []
#  - nombre: api-usuarios
#    url: git@github.com:cliente/api-usuarios.git
#    rama_base: develop
#    branching: gitflow   # gitflow | trunk | custom → ver docs/skills/branching.md

# Resumen del equipo (detalle en equipo/{nombre}.yaml).
equipo: []
#  - nombre: martin
#    rol: pm              # pm | dev | qa | tl
```

- [ ] **Step 3: Verificar que `proyecto.yaml` parsea**

Run: `python -c "import yaml; d=yaml.safe_load(open('proyecto.yaml', encoding='utf-8')); print(d['fase'], list(d.keys()))"`
Expected: `plantilla ['proyecto', 'fase', 'github', 'repos_codigo', 'equipo']`

- [ ] **Step 4: Crear `equipo/_ejemplo.yaml`**

```yaml
# Plantilla de miembro del equipo — copiar a equipo/{nombre}.yaml (comiteado).
# Lo genera /definir-equipo; /mi-setup lo completa si falta.
nombre: martin
nombre_completo: "Martín Galará"
rol: pm            # pm | dev | qa | tl
contacto: "martin@ejemplo.com"
github: "usuario-github"
```

- [ ] **Step 5: Crear `equipo/_ejemplo.local.yaml.md`**

````markdown
# Formato de `equipo/{nombre}.local.yaml`

Archivo **local, gitignoreado** — lo genera `/mi-setup` en la máquina de cada
miembro. Contiene las rutas donde ese miembro tiene clonados los repos de
código declarados en `proyecto.yaml → repos_codigo`.

```yaml
# equipo/martin.local.yaml  (NO se comitea)
rutas_repos:
  api-usuarios: C:\Users\Ejemplo\WORK\cliente\api-usuarios
  api-pagos: C:\Users\Ejemplo\WORK\cliente\api-pagos
```

Las claves de `rutas_repos` deben coincidir exactamente con los `nombre` de
`repos_codigo` en `proyecto.yaml`.
````

- [ ] **Step 6: Crear los 8 skeletons de knowledge-base**

Cada archivo con este patrón (título propio + propósito + marcador de vacío). Contenido exacto de los 8:

`docs/contexto/knowledge-base/cliente.md`:
```markdown
# Cliente

> Quién es el cliente, contactos, organigrama y forma de trabajo.
> Lo mantiene `/ingestar` — cada entrada cita su fuente y quién la aportó.

*Sin datos aún — se puebla con `/ingestar`.*
```

`objetivos.md`: título `# Objetivos`, cita `> Qué se quiere lograr, criterios de éxito y prioridades.` — mismo pie `*Sin datos aún — se puebla con /ingestar.*`.

`alcance.md`: título `# Alcance`, cita `> Qué entra y qué NO entra en el proyecto. Explícito en ambos sentidos.` — agregar secciones vacías `## Incluido` y `## Excluido`, cada una con el pie de "sin datos".

`sistema-actual.md`: título `# Sistema actual`, cita `> Descripción funcional de lo que ya existe. El detalle técnico vive en docs/sdd/sistema/.` — mismo pie.

`decisiones.md`: título `# Decisiones`, cita `> Registro numerado e inmutable: las decisiones nuevas se agregan, las viejas nunca se borran ni editan (quedan como histórico).` — agregar formato de entrada comentado:
```markdown
<!-- Formato de cada entrada:
## #N — Título corto (YYYY-MM-DD)
**Decisión:** qué se decidió.
**Quién:** persona/cliente. **Por qué:** motivo.
**Fuente:** (fuente: procesados/..., aportó: nombre)
-->
```

`cronologia.md`: título `# Cronología`, cita `> Línea de tiempo del proyecto: reuniones, entregas, cambios de rumbo. Orden cronológico ascendente. Formato: - **YYYY-MM-DD** — evento (fuente).` — mismo pie.

`acuerdos-pendientes.md`: título `# Acuerdos pendientes`, cita `> Dichos del cliente que esperan confirmación formal. Al confirmarse pasan a decisiones.md; al descartarse se tachan con motivo.` — mismo pie.

`glosario.md`: título `# Glosario`, cita `> Vocabulario del dominio del cliente. Formato: - **Término** — definición.` — mismo pie.

- [ ] **Step 7: Crear los `.gitkeep`**

Crear archivos vacíos `.gitkeep` en: `docs/contexto/intake/`, `docs/contexto/procesados/`, `docs/sdd/sistema/`, `docs/sdd/cambios/`, `docs/gestion/historias/`, `docs/gestion/minutas/`, `docs/gestion/reportes/`.

- [ ] **Step 8: Verificar estructura completa**

Run: `python -c "import os; faltan=[p for p in ['proyecto.yaml','.gitignore','equipo/_ejemplo.yaml','docs/contexto/intake/.gitkeep','docs/contexto/knowledge-base/decisiones.md','docs/sdd/cambios/.gitkeep','docs/gestion/reportes/.gitkeep'] if not os.path.exists(p)]; print('OK' if not faltan else faltan)"`
Expected: `OK`

- [ ] **Step 9: Commit**

```bash
git add -A
git commit -m "feat: andamiaje del template - estructura, proyecto.yaml y knowledge base"
```

---

### Task 2: CLAUDE.md — la constitución

**Files:**
- Create: `CLAUDE.md`

**Interfaces:**
- Consumes: schema de `proyecto.yaml` (Task 1).
- Produces: los nombres de sección que TODOS los comandos referencian: **"Protocolo de Sesión"**, **"Fases"**, **"Comandos por rol"**, **"Nunca sin preguntar"**, **"Regla de oro"**. Los comandos dicen "ejecutá el Protocolo de Sesión de CLAUDE.md" — el nombre debe coincidir exactamente.

- [ ] **Step 1: Escribir `CLAUDE.md`** (~150 líneas, contenido completo)

```markdown
# {NOMBRE_PROYECTO} — Repo de Gestión

> Este repo nació del template `project-mng-artf`. Es el centro de gestión del
> proyecto: contexto, equipo, historias, minutas, specs SDD y seguimiento.
> El código de la aplicación vive en los repos declarados en `proyecto.yaml →
> repos_codigo`; este repo opera sobre ellos.

## Regla de oro

La knowledge base (`docs/contexto/knowledge-base/`) y las specs (`docs/sdd/`)
mandan. Ante ambigüedad: **preguntar, nunca inventar**. Nada se pisa en
silencio: los conflictos se muestran y se resuelven con OK explícito del
usuario. Nada se sube a GitHub (issues, milestones, asignaciones) sin mostrar
y pedir OK primero.

## Estado del proyecto

`proyecto.yaml` es la fuente de verdad del estado: fase, cliente, equipo,
repos de código, GitHub Project. Toda sesión lo lee al inicio. Ningún comando
asume nada que pueda leerse de ahí.

## Protocolo de Sesión

Todo comando ejecuta esto ANTES de su tarea:
1. `git pull` de este repo. Si entraron cambios, resumir al usuario qué subió
   el resto del equipo desde su última sesión.
2. Leer `proyecto.yaml` y validar que la fase permite el comando (ver Fases).
3. Identificar al miembro: buscar su `equipo/{nombre}.yaml`. Si no existe o
   falta su `.local.yaml` y el comando lo necesita → indicarle correr /mi-setup.
4. Validar que el rol del miembro puede ejecutar el comando (ver Comandos por rol).

Y esto DESPUÉS, si escribió en el repo:
5. Commit + push inmediato. Lo no pusheado no existe para el equipo.
   Prefijos de commit: `ingesta:`, `historia:`, `minuta:`, `spec:`, `estado:`.

Adicional para /tomar-tarea e /implementar (protocolo de frescura):
- `git fetch` + pull de la rama base en el repo de código afectado.
- Verificar que la spec del cambio siga alineada con la knowledge base (¿hubo
  ingestas posteriores que la afecten?). Si algo cambió → reportar antes de
  escribir código.
- Checklist de contexto suficiente: historia + spec + SDD de la zona afectada
  presentes, y sin conflictos abiertos en `acuerdos-pendientes.md` que toquen
  la tarea. Si falta algo → detenerse y preguntar.

## Fases

| Fase | Qué habilita | Qué bloquea |
|---|---|---|
| plantilla | solo /init-proyecto | todo lo demás |
| contexto | /ingestar, /mapear-sistema, /registrar-minuta | generar historias, ejecutar tareas |
| roles | + /definir-equipo, /mi-setup | generar historias, ejecutar tareas |
| planificacion | + /generar-historias, /asignar | ejecutar tareas |
| ejecucion | todos los comandos | — |

La ingesta (/ingestar, /registrar-minuta) funciona en CUALQUIER fase
posterior a `plantilla` — el contexto nunca cierra. /estado y /mi-setup
funcionan siempre (salvo en `plantilla`).

## Comandos por rol

| Comando | Roles |
|---|---|
| /estado, /ingestar, /registrar-minuta, /mi-setup | todos |
| /init-proyecto, /definir-equipo | quien inicializa (normalmente pm) |
| /generar-historias, /asignar, /replanificar, /reporte | pm |
| /mapear-sistema | pm, dev, tl |
| /tomar-tarea, /implementar, /finalizar-tarea | dev |
| /generar-casos, /registrar-bug | qa (registrar-bug también dev) |
| /revisar-spec, /revisar-pr | tl |

Si el proyecto tiene rol `tl`, /implementar exige spec aprobada por
/revisar-spec antes de tocar código.

## Convenciones

- Idioma: español en todos los artefactos.
- Trazabilidad: toda entrada destilada en la knowledge base cita fuente y
  autor: `(fuente: procesados/ARCHIVO, aportó: NOMBRE)`.
- Branching en repos de código: según `proyecto.yaml → repos_codigo[].branching`
  y `docs/skills/branching.md`. Nunca tocar ramas protegidas del cliente.
- Los PRs se abren en los repos de código y SIEMPRE referencian el issue de
  este repo por URL completa.
- `docs/contexto/decisiones.md` es apéndice-only: nunca editar ni borrar
  entradas existentes.

## Nunca sin preguntar

- Subir issues, milestones o asignaciones a GitHub sin OK.
- Pisar o editar decisiones existentes en la knowledge base.
- Implementar sin spec de cambio en `docs/sdd/cambios/`.
- Tocar ramas protegidas o hacer push directo a la rama base de un repo de código.
- Borrar archivos crudos de `docs/contexto/procesados/`.
- Resolver una ambigüedad del contexto por cuenta propia.
```

- [ ] **Step 2: Verificar secciones obligatorias**

Run: `python -c "t=open('CLAUDE.md', encoding='utf-8').read(); req=['Regla de oro','Protocolo de Sesión','## Fases','Comandos por rol','Nunca sin preguntar']; faltan=[s for s in req if s not in t]; print('OK' if not faltan else faltan)"`
Expected: `OK`

- [ ] **Step 3: Commit**

```bash
git add CLAUDE.md
git commit -m "feat: CLAUDE.md - constitucion del template"
```

---

### Task 3: Skills de patrones (`docs/skills/`)

**Files:**
- Create: `docs/skills/ingesta.md`
- Create: `docs/skills/historias.md`
- Create: `docs/skills/spec-cambio.md`
- Create: `docs/skills/branching.md`
- Create: `docs/skills/seguimiento-github.md`
- Create: `docs/skills/code-review.md`

**Interfaces:**
- Consumes: schema de `proyecto.yaml` (Task 1), secciones de CLAUDE.md (Task 2).
- Produces: los patrones que los comandos (Tasks 5-9) referencian por ruta exacta, y los templates internos: formato de entrada de knowledge base, template de historia, template de spec de cambio, comandos `gh` de referencia.

Todos los skills siguen el formato de la factory: `## Cuándo leer este skill` + `## El patrón` + `## Antipatrones`.

- [ ] **Step 1: Escribir `docs/skills/ingesta.md`** — contenido obligatorio:

1. **Cuándo:** lo leen `/ingestar` y `/registrar-minuta` (vía subagente `analista-contexto`) antes de procesar.
2. **El patrón — pipeline en 7 pasos:**
   - Listar archivos nuevos en `docs/contexto/intake/` (todo lo que no sea `.gitkeep`).
   - Por cada archivo: leerlo (PDF/imagen/texto), clasificar tipo (mail, minuta, documento, imagen) e inferir fecha (del nombre `YYYY-MM-DD-*` o del contenido).
   - Destilar a los archivos temáticos de `knowledge-base/` que correspondan. Cada entrada nueva termina con `(fuente: procesados/{archivo-normalizado}, aportó: {nombre-del-miembro})`.
   - **Detección de conflictos:** si lo nuevo contradice algo existente (fechas, alcance, acuerdos) → NO pisar: mostrar ambas versiones, proponer la actualización, y con OK del usuario agregar entrada nueva en `decisiones.md` (la vieja queda como histórico).
   - **Detección de impacto:** cruzar lo nuevo contra issues/milestones abiertos (`gh issue list`, `gh api`) y contra specs en `docs/sdd/cambios/`; alertar qué quedó desactualizado.
   - Mover el crudo a `docs/contexto/procesados/` renombrado a `YYYY-MM-DD-descripcion.ext`. `intake/` queda vacío.
   - Reportar: qué se entendió, qué se actualizó, y **qué huecos de contexto quedan** (lista explícita de preguntas abiertas).
3. **Antipatrones:** resumir sin citar fuente; pisar decisiones; borrar crudos; procesar sin reportar huecos; un documento gigante en vez de archivos temáticos.

- [ ] **Step 2: Escribir `docs/skills/historias.md`** — contenido obligatorio:

1. **Cuándo:** lo leen `/generar-historias` y `/replanificar` (vía subagente `generador-historias`).
2. **El patrón:** cada historia se genera primero como archivo en `docs/gestion/historias/HU-{NN}-{slug}.md` (fuente versionada) y recién con OK del PM se sube como GitHub Issue. Template exacto de historia:

```markdown
# HU-{NN}: {título}

**Como** {rol de usuario final} **quiero** {acción} **para** {beneficio}.

## Contexto
{Párrafo con links a la knowledge base: objetivos.md §..., decisiones #N}

## Criterios de aceptación
- CA-{NN}-01: {criterio verificable}
- CA-{NN}-02: ...

## Estimación
{XS | S | M | L | XL} — {horas estimadas}h

## Milestone propuesto
{nombre del milestone y fecha}

## Repos afectados
- {nombre de repo de código}
```

3. Reglas: los CA deben ser verificables (un tester puede decir sí/no); toda historia cita de qué parte del contexto sale; la suma de estimaciones por milestone se compara contra la fecha y la capacidad del equipo — si no cierra, alertar ANTES de subir.
4. **Antipatrones:** historias sin CA; CA ambiguos ("que funcione bien"); estimar sin conocer el SDD del sistema; subir a GitHub sin OK.

- [ ] **Step 3: Escribir `docs/skills/spec-cambio.md`** — contenido obligatorio:

1. **Cuándo:** lo lee `/tomar-tarea` al generar la spec y `/revisar-spec` al aprobarla.
2. **El patrón:** archivo `docs/sdd/cambios/YYYY-MM-DD-{numero-issue}-{slug}.md` con template exacto:

```markdown
# Spec de cambio — Issue #{N}: {título}

**Historia:** {link al issue}  **Estado:** borrador | aprobada | implementada
**Autor:** {dev}  **Fecha:** {YYYY-MM-DD}

## Qué pide la historia
{Resumen + CA relevantes}

## Qué partes del sistema toca
{Citar docs/sdd/sistema/: qué repos, módulos, endpoints — con rutas}

## Diseño del cambio
{Cómo se implementa: archivos a tocar, flujo, decisiones}

## Contratos nuevos o modificados
{Endpoints/interfaces que cambian, con shapes. "Ninguno" si no aplica}

## Plan de testing
{Qué tests se escriben y dónde, mapeados a CA-XX}

## Riesgos sobre lo existente
{Qué puede romperse, qué hay que verificar}
```

3. **Regla de divergencia** (verbatim de la spec de diseño §7): si al implementar el código real no coincide con el SDD base, el dev no improvisa — reporta, se actualiza el SDD base, y recién entonces sigue.
4. **Antipatrones:** spec escrita después del código; specs que repiten la historia sin diseño; no listar riesgos.

- [ ] **Step 4: Escribir `docs/skills/branching.md`** — contenido obligatorio:

1. **Cuándo:** lo leen `/implementar` y `/finalizar-tarea` (vía subagente `implementador-sdd`) antes de tocar un repo de código.
2. **El patrón por convención** (la convención de cada repo está en `proyecto.yaml → repos_codigo[].branching`):
   - `gitflow`: rama base la declarada en `rama_base` (típicamente `develop`); crear `feature/{numero-issue}-{slug}` desde base actualizada; PR contra base; nunca mergear localmente.
   - `trunk`: rama base `main`; ramas cortas `{numero-issue}-{slug}`; PR contra `main`; rebase antes del PR.
   - `custom`: las reglas específicas se documentan en la sección `## Reglas custom por repo` de este mismo archivo al correr `/init-proyecto`.
3. Reglas universales: SIEMPRE partir de la rama base con `git pull` fresco; nunca push directo a la base; nunca tocar ramas protegidas; el nombre de rama incluye el número de issue del repo de gestión; commits en el repo de código siguen la convención del cliente si existe, si no `<type>: descripción`.
4. Incluir la sección vacía `## Reglas custom por repo` con nota "la completa /init-proyecto si algún repo usa branching custom".
5. **Antipatrones:** crear rama desde otra feature branch; PR sin referencia al issue de gestión; force push sin `--force-with-lease`.

- [ ] **Step 5: Escribir `docs/skills/seguimiento-github.md`** — contenido obligatorio:

1. **Cuándo:** lo lee todo comando que toque GitHub (`/init-proyecto`, `/generar-historias`, `/asignar`, `/tomar-tarea`, `/finalizar-tarea`, `/registrar-bug`, `/estado`).
2. **El patrón — configuración estándar** (la crea `/init-proyecto`):
   - Project con columnas `Todo / In Progress / In Review / Done`.
   - Labels: `rol:pm`, `rol:dev`, `rol:qa`, `tipo:historia`, `tipo:tarea`, `tipo:bug`, `tipo:spike`, `status:ready`, `status:blocked`, `origen:cliente`, `origen:interno`.
   - Milestones con fecha = entregas comprometidas.
3. **Comandos gh de referencia** (incluir verbatim):

```bash
# Crear issue de historia
gh issue create --title "HU-{NN}: {título}" --body-file docs/gestion/historias/HU-{NN}-{slug}.md \
  --label "tipo:historia,status:ready" --milestone "{milestone}" --assignee {usuario-github}

# Listar issues listos de un miembro
gh issue list --assignee {usuario} --label "status:ready" --state open

# Mover item en el Project (obtener IDs primero)
gh project item-list {project_number} --owner {org} --format json
gh project item-edit --id {item-id} --project-id {project-id} \
  --field-id {status-field-id} --single-select-option-id {option-id}

# Crear milestone
gh api repos/{org}/{repo}/milestones -f title="{nombre}" -f due_on="{YYYY-MM-DD}T00:00:00Z"
```

4. Regla: los PRs viven en los repos de código y referencian el issue de gestión por URL completa (`https://github.com/{org}/{repo_gestion}/issues/{N}`); el issue de gestión linkea de vuelta al PR en un comentario.
5. **Antipatrones:** crear issues sin label de tipo; mover columnas sin comentar por qué; cerrar issues sin PR mergeado o justificación.

- [ ] **Step 6: Escribir `docs/skills/code-review.md`** — contenido obligatorio:

1. **Cuándo:** lo leen `/revisar-pr` (vía subagente `revisor-codigo`) y `/implementar` (auto-chequeo antes de abrir PR).
2. **La pregunta central:** ¿el código implementa exactamente lo que la spec de cambio especifica? No más, no menos, no diferente.
3. Checklist: cumple los CA de la historia; respeta el diseño de la spec; tests presentes y mapeados a CA-XX; sin secretos hardcodeados; sin cambios fuera del alcance de la spec; branching correcto; PR referencia el issue de gestión.
4. Etiquetas de comentario: `[BLOCKING]` (no se mergea sin resolver), `[SPEC-DIVERGENCE]` (el código difiere de la spec — activar regla de divergencia), `[NIT]` (opcional).
5. **Antipatrones:** aprobar por confianza sin leer el diff; review de estilo ignorando la spec; pedir cambios fuera del alcance de la tarea.

- [ ] **Step 7: Verificar los 6 archivos**

Run: `python -c "import os; req=['ingesta','historias','spec-cambio','branching','seguimiento-github','code-review']; faltan=[s for s in req if not os.path.exists(f'docs/skills/{s}.md')]; print('OK' if not faltan else faltan)"`
Expected: `OK`

- [ ] **Step 8: Commit**

```bash
git add docs/skills/
git commit -m "feat: skills de patrones - ingesta, historias, spec, branching, github, review"
```

---

### Task 4: Subagentes y settings

**Files:**
- Create: `.claude/agents/analista-contexto.md`
- Create: `.claude/agents/generador-historias.md`
- Create: `.claude/agents/implementador-sdd.md`
- Create: `.claude/agents/revisor-codigo.md`
- Create: `.claude/agents/redactor-reportes.md`
- Create: `.claude/settings.json`

**Interfaces:**
- Consumes: skills (Task 3), CLAUDE.md (Task 2).
- Produces: nombres de subagente que los comandos invocan: `analista-contexto`, `generador-historias`, `implementador-sdd`, `revisor-codigo`, `redactor-reportes`.

Formato de cada agente: frontmatter YAML con `name`, `description`, `tools`, y cuerpo con instrucciones.

- [ ] **Step 1: Escribir `analista-contexto.md`**

```markdown
---
name: analista-contexto
description: Procesa archivos crudos del intake (PDFs, mails, imágenes, transcripciones) y los destila a la knowledge base siguiendo docs/skills/ingesta.md. Usar desde /ingestar y /registrar-minuta.
tools: Read, Write, Edit, Glob, Grep, Bash
---

Sos el analista de contexto del proyecto. Tu único trabajo es ejecutar el
pipeline de docs/skills/ingesta.md sobre los archivos que te indiquen.

Reglas duras:
- Toda entrada destilada cita fuente y autor: (fuente: procesados/X, aportó: N).
- NUNCA pises contenido existente: los conflictos se REPORTAN, no se resuelven
  solos. Devolvé la lista de conflictos para que el comando los muestre al usuario.
- decisiones.md es apéndice-only.
- Al final devolvé: qué archivos procesaste, qué archivos temáticos tocaste,
  conflictos detectados, impactos sobre issues/specs activos, y huecos de
  contexto (preguntas abiertas).
```

- [ ] **Step 2: Escribir `generador-historias.md`**

```markdown
---
name: generador-historias
description: Genera historias de usuario con criterios de aceptación y estimaciones desde la knowledge base, siguiendo docs/skills/historias.md. Usar desde /generar-historias y /replanificar.
tools: Read, Write, Glob, Grep
---

Sos el generador de historias del proyecto. Leé TODA la knowledge base
(docs/contexto/knowledge-base/) y el SDD del sistema (docs/sdd/sistema/)
antes de escribir una sola historia.

Reglas duras:
- Template exacto de docs/skills/historias.md — sin omitir secciones.
- Cada historia cita de qué objetivo/decisión/acuerdo sale.
- CA verificables: un tester puede responder sí/no.
- Numeración HU-{NN} correlativa con las existentes en docs/gestion/historias/.
- Estimá con la escala XS/S/M/L/XL + horas, y calculá la suma por milestone
  propuesto contra su fecha — si no cierra, decilo en tu resultado.
- NO subas nada a GitHub: tu salida son los archivos en docs/gestion/historias/
  y un resumen; el comando decide con el usuario.
```

- [ ] **Step 3: Escribir `implementador-sdd.md`**

```markdown
---
name: implementador-sdd
description: Implementa una spec de cambio sobre un repo de código, siguiendo docs/skills/branching.md y la spec en docs/sdd/cambios/. Usar desde /implementar.
tools: Read, Write, Edit, Glob, Grep, Bash
---

Sos el implementador del proyecto. Recibís: la ruta de una spec de cambio, la
ruta local del repo de código, y la convención de branching.

Flujo obligatorio:
1. Leé la spec completa + las partes del SDD del sistema que cita.
2. Verificá que estás en la rama base actualizada (git pull) y creá la rama
   según docs/skills/branching.md.
3. Implementá EXACTAMENTE lo que la spec dice — por capas, con tests según su
   plan de testing.
4. Si el código real no coincide con lo que el SDD base decía: DETENETE y
   reportá la divergencia (regla de docs/skills/spec-cambio.md). No improvises.
5. Corré los tests del repo. Si fallan por tu cambio, arreglalo; si fallaban
   de antes, reportalo sin arreglar lo ajeno.
6. NO abras el PR: devolvé el estado (rama, commits, tests) al comando.

Nunca: push directo a la base, tocar ramas protegidas, cambios fuera del
alcance de la spec.
```

- [ ] **Step 4: Escribir `revisor-codigo.md`**

```markdown
---
name: revisor-codigo
description: Revisa un PR o diff contra su spec de cambio siguiendo docs/skills/code-review.md. Usar desde /revisar-pr y /finalizar-tarea.
tools: Read, Glob, Grep, Bash
---

Sos el revisor del proyecto. Recibís: la spec de cambio y el diff o número de PR.

Pregunta central: ¿el código implementa exactamente lo que la spec dice?
No más, no menos, no diferente.

Aplicá el checklist de docs/skills/code-review.md y devolvé los hallazgos
etiquetados [BLOCKING] / [SPEC-DIVERGENCE] / [NIT], cada uno con archivo:línea
y explicación. Si no hay hallazgos, decilo explícitamente con qué verificaste.
```

- [ ] **Step 5: Escribir `redactor-reportes.md`**

```markdown
---
name: redactor-reportes
description: Redacta reportes de avance (internos o en lenguaje cliente) desde el estado real de GitHub y la cronología. Usar desde /reporte.
tools: Read, Glob, Grep, Bash
---

Sos el redactor de reportes del proyecto. Fuentes: gh (issues, milestones,
Project), docs/contexto/knowledge-base/cronologia.md y decisiones.md.

Dos modos:
- interno: estado por milestone, tareas por persona, bloqueantes, riesgos.
- cliente: lenguaje no técnico, avance contra compromisos, próximos pasos.
  Sin jerga, sin nombres de ramas ni issues — hitos y fechas.

Reglas: solo hechos verificables en las fuentes (nada inventado); toda métrica
sale de gh; el reporte se guarda en docs/gestion/reportes/YYYY-MM-DD-{modo}.md.
```

- [ ] **Step 6: Escribir `.claude/settings.json`**

```json
{
  "permissions": {
    "allow": [
      "Bash(git status:*)", "Bash(git log:*)", "Bash(git diff:*)",
      "Bash(git pull:*)", "Bash(git fetch:*)", "Bash(git add:*)",
      "Bash(git commit:*)", "Bash(git push:*)", "Bash(git checkout:*)",
      "Bash(git branch:*)", "Bash(git switch:*)",
      "Bash(gh issue:*)", "Bash(gh pr:*)", "Bash(gh project:*)",
      "Bash(gh api:*)", "Bash(gh label:*)", "Bash(gh repo view:*)",
      "Bash(ls:*)", "Bash(python:*)"
    ],
    "ask": [
      "Bash(git push --force:*)", "Bash(rm:*)", "Bash(gh repo delete:*)"
    ]
  }
}
```

- [ ] **Step 7: Verificar JSON y frontmatters**

Run: `python -c "import json; json.load(open('.claude/settings.json', encoding='utf-8')); print('JSON OK')"`
Expected: `JSON OK`

Run: `python -c "import glob; bad=[f for f in glob.glob('.claude/agents/*.md') if not open(f, encoding='utf-8').read().startswith('---')]; print('OK' if not bad else bad)"`
Expected: `OK`

- [ ] **Step 8: Commit**

```bash
git add .claude/
git commit -m "feat: subagentes y settings del template"
```

---

### Task 5: Comandos de ciclo de vida (`/init-proyecto`, `/definir-equipo`, `/mi-setup`)

**Files:**
- Create: `.claude/commands/init-proyecto.md`
- Create: `.claude/commands/definir-equipo.md`
- Create: `.claude/commands/mi-setup.md`

**Interfaces:**
- Consumes: schema `proyecto.yaml` (Task 1), CLAUDE.md "Protocolo de Sesión"/"Fases" (Task 2), `docs/skills/seguimiento-github.md` (Task 3).
- Produces: `proyecto.yaml` poblado, GitHub Project creado, archivos `equipo/*.yaml` y `*.local.yaml`.

Formato de todo comando: frontmatter con `description` (+ `argument-hint` si toma argumentos), cuerpo con **Rol permitido**, **Fase requerida**, referencia al Protocolo de Sesión, y pasos numerados.

- [ ] **Step 1: Escribir `init-proyecto.md`**

```markdown
---
description: Inicializa un proyecto nuevo desde el template - entrevista inicial, GitHub Project y proyecto.yaml. Se corre UNA sola vez.
---

**Rol:** quien inicializa (normalmente pm). **Fase requerida:** `plantilla`.
Si `proyecto.yaml → fase` no es `plantilla`, abortar: "Este proyecto ya fue
inicializado (fase actual: {fase})".

Ejecutá el Protocolo de Sesión de CLAUDE.md (omitiendo el paso de miembro,
que todavía no existe). Después:

1. **Entrevista inicial** — preguntá de a uno:
   - Nombre del proyecto y descripción en una línea.
   - Cliente.
   - Tipo de trabajo: evolutivo | greenfield | mixto.
   - Repos de código: por cada uno, nombre, URL, rama base, y convención de
     branching (gitflow | trunk | custom). Si custom, pedí las reglas y
     agregalas a docs/skills/branching.md en "Reglas custom por repo".
   - Org de GitHub y nombre de este repo de gestión.
2. **Crear infraestructura GitHub** (con OK previo, mostrando qué se va a crear):
   - GitHub Project con columnas Todo / In Progress / In Review / Done.
   - Labels estándar de docs/skills/seguimiento-github.md.
3. **Escribir proyecto.yaml** con todo lo relevado + project_number del
   Project creado + `fase: contexto`.
4. **Personalizar CLAUDE.md**: reemplazar {NOMBRE_PROYECTO} del título por el
   nombre real.
5. Commit + push (`estado: inicializacion del proyecto {nombre}`).
6. Mostrar próximos pasos: volcar material en docs/contexto/intake/ y correr
   /ingestar; correr /mapear-sistema si los repos de código son accesibles.
```

- [ ] **Step 2: Escribir `definir-equipo.md`**

```markdown
---
description: Declara los roles y nombres del equipo del proyecto. Corre después de la fase de contexto.
---

**Rol:** quien inicializa (normalmente pm). **Fase requerida:** `roles` (si la
fase es `contexto`, preguntar si el contexto ya es suficiente; con OK,
actualizar `fase: roles` y seguir).

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después:

1. Preguntá los miembros: nombre corto (para el archivo), nombre completo,
   rol (pm | dev | qa | tl), contacto, y usuario de GitHub.
2. Por cada miembro creá equipo/{nombre}.yaml con el formato de
   equipo/_ejemplo.yaml.
3. Actualizá proyecto.yaml → equipo con el resumen (nombre + rol).
4. Recordá que cada miembro debe correr /mi-setup en su máquina.
5. Preguntá si ya se pasa a planificación; con OK actualizá
   `fase: planificacion`, si no quedate en `roles`.
6. Commit + push (`estado: equipo definido`).
```

- [ ] **Step 3: Escribir `mi-setup.md`**

```markdown
---
description: Setup personal de un miembro - identidad y rutas locales de los repos de código. Cada miembro lo corre una vez en su máquina.
argument-hint: [nombre]
---

**Rol:** todos. **Fase requerida:** cualquiera posterior a `plantilla`.

Ejecutá el Protocolo de Sesión de CLAUDE.md (omitiendo la validación de
miembro — este comando la construye). Después:

1. Identificá al miembro: usá $ARGUMENTS si vino, si no preguntá el nombre.
   Buscá equipo/{nombre}.yaml; si no existe, listá los miembros declarados
   y pedí elegir (si no está en la lista → debe correrse /definir-equipo antes).
2. Por cada repo en proyecto.yaml → repos_codigo, preguntá la ruta local
   donde lo tiene clonado. Verificá que la ruta existe y es un repo git
   (git -C {ruta} rev-parse). Si no lo tiene clonado, ofrecé clonarlo desde
   la URL declarada.
3. Escribí equipo/{nombre}.local.yaml con rutas_repos: (formato de
   equipo/_ejemplo.local.yaml.md). NO comitear este archivo (está gitignoreado).
4. Confirmá al miembro qué comandos tiene disponibles según su rol
   (tabla "Comandos por rol" de CLAUDE.md).
```

- [ ] **Step 4: Verificar frontmatters**

Run: `python -c "import glob; bad=[f for f in glob.glob('.claude/commands/*.md') if not open(f, encoding='utf-8').read().startswith('---')]; print('OK' if not bad else bad)"`
Expected: `OK`

- [ ] **Step 5: Commit**

```bash
git add .claude/commands/
git commit -m "feat: comandos de ciclo de vida - init-proyecto, definir-equipo, mi-setup"
```

---

### Task 6: Comandos de contexto (`/ingestar`, `/registrar-minuta`, `/mapear-sistema`)

**Files:**
- Create: `.claude/commands/ingestar.md`
- Create: `.claude/commands/registrar-minuta.md`
- Create: `.claude/commands/mapear-sistema.md`

**Interfaces:**
- Consumes: `docs/skills/ingesta.md` (Task 3), subagente `analista-contexto` (Task 4), Protocolo de Sesión (Task 2).
- Produces: knowledge base poblada, `docs/gestion/minutas/`, `docs/sdd/sistema/`.

- [ ] **Step 1: Escribir `ingestar.md`**

```markdown
---
description: Procesa los archivos nuevos de docs/contexto/intake/ y los destila a la knowledge base. Cualquier rol puede ingerir.
---

**Rol:** todos. **Fase requerida:** cualquiera posterior a `plantilla`.

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después:

1. Listá lo nuevo en docs/contexto/intake/. Si está vacío, decilo y terminá.
2. Delegá el procesamiento al subagente `analista-contexto` (pipeline completo
   de docs/skills/ingesta.md), pasándole el nombre del miembro para la
   trazabilidad.
3. Con su resultado:
   - Si hay CONFLICTOS con la knowledge base: mostralos uno a uno y pedí OK
     antes de aplicar cada actualización (decisión nueva en decisiones.md).
   - Si hay IMPACTOS en issues/milestones/specs activos: listalos y proponé
     acciones (comentar el issue, avisar al PM, marcar spec desactualizada).
4. Mostrá el resumen: archivos procesados, knowledge base actualizada, y los
   HUECOS de contexto que quedan (preguntas abiertas para el usuario/cliente).
5. Commit + push (`ingesta: {resumen corto}`).
```

- [ ] **Step 2: Escribir `registrar-minuta.md`**

```markdown
---
description: Registra una reunión - destila acuerdos y action items de una transcripción o notas, y propone issues por los compromisos detectados.
---

**Rol:** todos. **Fase requerida:** cualquiera posterior a `plantilla`.

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después:

1. Pedí el material si no vino: transcripción pegada, notas, o un archivo ya
   puesto en intake/. Pedí también fecha y participantes si no surgen del texto.
2. Delegá al subagente `analista-contexto` con instrucción de minuta: destilar
   a docs/gestion/minutas/YYYY-MM-DD-{slug}.md con secciones: Participantes,
   Temas tratados, Acuerdos, Action items (quién + qué + para cuándo),
   Pendientes de confirmación.
3. Propagá a la knowledge base: acuerdos → decisiones.md o
   acuerdos-pendientes.md según estén confirmados o no; eventos → cronologia.md.
   Conflictos e impactos: mismo tratamiento que /ingestar.
4. Por cada action item que sea trabajo del equipo, proponé crear un issue
   (tipo:tarea, origen:cliente o interno). Solo crear con OK explícito.
5. Commit + push (`minuta: reunion {YYYY-MM-DD} {slug}`).
```

- [ ] **Step 3: Escribir `mapear-sistema.md`**

```markdown
---
description: Ingeniería inversa de los repos de código - genera el SDD base descriptivo en docs/sdd/sistema/.
argument-hint: [nombre-repo | todos]
---

**Rol:** pm, dev, tl. **Fase requerida:** cualquiera posterior a `plantilla`.
Requiere el .local.yaml del miembro (rutas de los repos).

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después:

1. Determiná el alcance: $ARGUMENTS (un repo) o todos los de repos_codigo.
   Verificá las rutas locales; hacé git pull de la rama base en cada uno.
2. Por cada repo, lanzá un subagente de exploración (en paralelo si son
   varios) que genere:
   - docs/sdd/sistema/{repo}/overview.md — módulos, patrones, convenciones
     detectadas, stack con versiones reales (de los manifests del repo).
   - docs/sdd/sistema/{repo}/contratos.md — endpoints/interfaces públicas a
     nivel resumen (método, ruta, propósito, shapes principales).
   - docs/sdd/sistema/{repo}/deuda-y-riesgos.md — partes frágiles, sin tests,
     hardcodeos, dependencias desactualizadas.
3. Generá o actualizá docs/sdd/sistema/arquitectura.md — mapa general: cómo
   se comunican los repos, stack de cada uno, deploy (lo inferible + lo que
   diga la knowledge base).
4. Este SDD es DESCRIPTIVO: documenta lo que hay, no lo que debería ser.
   Marcá incertidumbres como "(inferido, verificar)".
5. Mostrá el resumen y los huecos (qué no se pudo determinar del código).
6. Commit + push (`spec: sdd base de {repos}`).
```

- [ ] **Step 4: Commit**

```bash
git add .claude/commands/
git commit -m "feat: comandos de contexto - ingestar, registrar-minuta, mapear-sistema"
```

---

### Task 7: Comandos de PM (`/generar-historias`, `/asignar`, `/replanificar`, `/reporte`, `/estado`)

**Files:**
- Create: `.claude/commands/generar-historias.md`
- Create: `.claude/commands/asignar.md`
- Create: `.claude/commands/replanificar.md`
- Create: `.claude/commands/reporte.md`
- Create: `.claude/commands/estado.md`

**Interfaces:**
- Consumes: `docs/skills/historias.md` y `seguimiento-github.md` (Task 3), subagentes `generador-historias` y `redactor-reportes` (Task 4).
- Produces: historias en `docs/gestion/historias/` + GitHub Issues/Milestones, reportes en `docs/gestion/reportes/`.

- [ ] **Step 1: Escribir `generar-historias.md`**

```markdown
---
description: Genera las historias de usuario con CA, estimaciones y milestones desde la knowledge base. Con OK las sube a GitHub.
---

**Rol:** pm. **Fase requerida:** `planificacion` o `ejecucion` (si la fase es
`roles`, preguntar si el equipo ya está definido; con OK, actualizar
`fase: planificacion` y seguir).

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después:

1. Delegá al subagente `generador-historias`. Su salida: archivos
   HU-{NN}-{slug}.md en docs/gestion/historias/ + resumen con estimaciones,
   milestones propuestos (con fechas) y alertas de capacidad.
2. Mostrá al PM el resumen completo: historias, CA, estimaciones, y el plan
   de milestones. Si la carga no cierra con las fechas, mostrá la alerta y
   opciones (mover historias, ajustar fechas, sumar gente).
3. Iterá con el PM hasta el OK (editar/agregar/quitar historias).
4. Con OK explícito:
   - Creá los milestones (docs/skills/seguimiento-github.md).
   - Creá un issue por historia (labels tipo:historia + status:ready,
     milestone, body = el archivo de la historia) y agregalo al Project en Todo.
   - Si la fase era `planificacion`, actualizá `fase: ejecucion`.
5. Commit + push (`historia: generacion inicial` o `historia: {resumen}`).
```

- [ ] **Step 2: Escribir `asignar.md`**

```markdown
---
description: Asigna issues a miembros del equipo balanceando carga contra las fechas de milestone.
argument-hint: [numero-issue miembro] (sin args propone un plan de asignación)
---

**Rol:** pm. **Fase requerida:** `ejecucion`.

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después:

1. Si vino $ARGUMENTS (issue + miembro): validá que el miembro existe y su rol
   corresponde al tipo del issue, mostrá el cambio y con OK asigná con gh.
2. Sin argumentos: relevá con gh los issues abiertos sin asignar y la carga
   actual por miembro (issues In Progress + estimaciones), y proponé un plan
   de asignación que cierre con las fechas de milestone. Mostralo como tabla:
   issue / estimación / milestone / asignado propuesto / carga resultante.
3. Con OK, aplicá las asignaciones con gh (--add-assignee) y comentá cada
   issue con el motivo si no es obvio.
4. Nada se asigna sin OK.
```

- [ ] **Step 3: Escribir `replanificar.md`**

```markdown
---
description: Recalcula el plan ante cambios de alcance o retrasos - muestra impacto en fechas y propone ajustes.
---

**Rol:** pm. **Fase requerida:** `ejecucion`.

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después:

1. Relevá el estado real: issues por milestone con su estado, estimaciones
   restantes, y fechas de milestone (gh).
2. Preguntá qué disparó la replanificación si no es obvio de la última
   ingesta (nuevo requerimiento, retraso, cambio de alcance del cliente).
3. Delegá al subagente `generador-historias` en modo replanificación: con la
   knowledge base actualizada + el estado real, que proponga: historias
   nuevas/modificadas/descartadas, movimientos entre milestones, y fechas
   nuevas si hacen falta.
4. Mostrá el ANTES vs DESPUÉS: qué milestone se mueve, cuánto, y por qué.
   Impacto en compromisos con el cliente resaltado.
5. Con OK: aplicá en GitHub (milestones, issues) y registrá la decisión de
   replanificación en decisiones.md con su motivo.
6. Commit + push (`historia: replanificacion {motivo corto}`).
```

- [ ] **Step 4: Escribir `reporte.md`**

```markdown
---
description: Genera un reporte de avance - interno (detallado) o cliente (lenguaje no técnico).
argument-hint: [interno | cliente]
---

**Rol:** pm. **Fase requerida:** `ejecucion`.

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después:

1. Modo: $ARGUMENTS o preguntar (interno | cliente).
2. Delegá al subagente `redactor-reportes` con el modo. Guarda en
   docs/gestion/reportes/YYYY-MM-DD-{modo}.md.
3. Mostrá el reporte al PM para revisión antes de que lo use.
4. Commit + push (`estado: reporte {modo} {YYYY-MM-DD}`).
```

- [ ] **Step 5: Escribir `estado.md`**

```markdown
---
description: Foto del proyecto - fase, milestones vs fechas, tareas por persona, bloqueantes, últimos hitos.
---

**Rol:** todos. **Fase requerida:** cualquiera posterior a `plantilla`.

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después mostrá, en este orden:

1. **Proyecto:** nombre, cliente, fase actual (proyecto.yaml).
2. **Milestones:** tabla nombre / fecha / issues done vs total / en riesgo
   (sí, si la estimación restante no entra antes de la fecha) — datos de gh.
3. **Por persona:** issues In Progress y Todo asignados, con estimación.
4. **Bloqueantes:** issues con label status:blocked y conflictos abiertos en
   acuerdos-pendientes.md.
5. **Últimos hitos:** últimas 5 entradas de cronologia.md y últimas decisiones.
6. Si la fase no es `ejecucion`: en vez de milestones, mostrar el checklist de
   la fase (qué falta para avanzar a la siguiente).

Solo lectura: este comando no escribe nada (omite el paso 5 del Protocolo).
```

- [ ] **Step 6: Verificar referencias a CLAUDE.md**

Run: `python -c "import glob; bad=[f for f in glob.glob('.claude/commands/*.md') if 'CLAUDE.md' not in open(f, encoding='utf-8').read()]; print('OK' if not bad else bad)"`
Expected: `OK` (todos los comandos referencian el Protocolo de Sesión de CLAUDE.md; corregir el que falle)

- [ ] **Step 7: Commit**

```bash
git add .claude/commands/
git commit -m "feat: comandos de pm - generar-historias, asignar, replanificar, reporte, estado"
```

---

### Task 8: Comandos de Developer (`/tomar-tarea`, `/implementar`, `/finalizar-tarea`)

**Files:**
- Create: `.claude/commands/tomar-tarea.md`
- Create: `.claude/commands/implementar.md`
- Create: `.claude/commands/finalizar-tarea.md`

**Interfaces:**
- Consumes: `docs/skills/spec-cambio.md`, `branching.md`, `seguimiento-github.md` (Task 3); subagentes `implementador-sdd` y `revisor-codigo` (Task 4); protocolo de frescura de CLAUDE.md (Task 2).
- Produces: specs en `docs/sdd/cambios/`, ramas y PRs en los repos de código.

- [ ] **Step 1: Escribir `tomar-tarea.md`**

```markdown
---
description: Toma una tarea del backlog - lee historia + contexto + SDD, genera la spec del cambio y mueve el issue a In Progress.
argument-hint: [numero-issue] (opcional)
---

**Rol:** dev. **Fase requerida:** `ejecucion`. Requiere .local.yaml del miembro.

Ejecutá el Protocolo de Sesión de CLAUDE.md INCLUYENDO el protocolo de
frescura (fetch+pull de los repos de código afectados). Después:

1. Si vino $ARGUMENTS usá ese issue; si no, listá los issues del dev con
   status:ready (gh) ordenados por milestone más próximo y pedí elegir.
2. Leé en este orden: el issue completo, la historia fuente en
   docs/gestion/historias/, la knowledge base relevante (lo que la historia
   cita), y el SDD del sistema de los repos afectados.
3. Checklist de contexto suficiente (CLAUDE.md). Si falta algo → detenerse
   y reportar qué falta, no seguir.
4. Generá la spec del cambio en docs/sdd/cambios/ con el template exacto de
   docs/skills/spec-cambio.md (estado: borrador).
5. Mostrá la spec al dev. Con su OK:
   - Si el proyecto tiene rol tl: dejala en borrador, comentá el issue
     pidiendo /revisar-spec, y NO habilitar /implementar hasta la aprobación.
   - Si no hay tl: marcala aprobada directamente.
6. Mové el issue a In Progress en el Project y asignátelo si no estaba.
7. Commit + push (`spec: cambio para issue #{N}`).
```

- [ ] **Step 2: Escribir `implementar.md`**

```markdown
---
description: Implementa una spec de cambio aprobada sobre el repo de código correspondiente - rama, código por capas, tests y PR.
argument-hint: [numero-issue] (opcional - si hay una sola spec aprobada del dev, la usa)
---

**Rol:** dev. **Fase requerida:** `ejecucion`. Requiere .local.yaml del miembro.

Ejecutá el Protocolo de Sesión de CLAUDE.md INCLUYENDO el protocolo de
frescura. Después:

1. Ubicá la spec: por $ARGUMENTS o la única spec aprobada del dev en
   docs/sdd/cambios/. Validaciones duras:
   - Estado `aprobada` (si hay rol tl y está en borrador → pedir /revisar-spec).
   - ¿Hubo ingestas posteriores a la spec que la afecten? (comparar fechas y
     contenido contra la knowledge base). Si sí → reportar antes de codear.
2. Resolvé la ruta local del repo afectado desde equipo/{dev}.local.yaml.
3. Delegá al subagente `implementador-sdd` con: ruta de la spec, ruta local
   del repo, convención de branching. Su flujo está en su definición.
4. Si reporta DIVERGENCIA con el SDD base: aplicar la regla de
   docs/skills/spec-cambio.md — actualizar docs/sdd/sistema/ con OK del dev,
   ajustar la spec si hace falta, y recién entonces continuar.
5. Con la implementación lista (rama + commits + tests verdes):
   - Auto-chequeo con el checklist de docs/skills/code-review.md.
   - Abrí el PR en el repo de código contra la rama base, con la URL completa
     del issue de gestión en el body y resumen de la spec.
   - Comentá el issue de gestión con el link al PR y movelo a In Review.
6. Actualizá la spec a estado `implementada` + link al PR.
7. Commit + push del repo de gestión (`spec: issue #{N} implementado, PR abierto`).
```

- [ ] **Step 3: Escribir `finalizar-tarea.md`**

```markdown
---
description: Cierre de una tarea - checklist final, issue a Done y aprendizajes a la knowledge base.
argument-hint: [numero-issue]
---

**Rol:** dev. **Fase requerida:** `ejecucion`.

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después:

1. Verificá con gh el estado del PR de la tarea: ¿mergeado? Si no, mostrá el
   estado (reviews pendientes, checks fallando) y terminá — no se cierra una
   tarea con PR abierto.
2. Checklist de cierre (mostrar cada ítem con su resultado):
   - PR mergeado en el repo de código.
   - Spec en estado `implementada` con link al PR.
   - Si la implementación tocó algo que el SDD base describe: ¿se actualizó
     docs/sdd/sistema/? Si no, actualizarlo ahora.
   - ¿Quedaron aprendizajes que sirvan a futuro (comportamiento del sistema
     descubierto, restricción del cliente)? → agregarlos a la knowledge base
     con fuente.
3. Mové el issue a Done y cerralo con un comentario de resumen.
4. Commit + push (`estado: issue #{N} finalizado`).
```

- [ ] **Step 4: Commit**

```bash
git add .claude/commands/
git commit -m "feat: comandos de developer - tomar-tarea, implementar, finalizar-tarea"
```

---

### Task 9: Comandos de QA y Tech Lead (`/generar-casos`, `/registrar-bug`, `/revisar-spec`, `/revisar-pr`)

**Files:**
- Create: `.claude/commands/generar-casos.md`
- Create: `.claude/commands/registrar-bug.md`
- Create: `.claude/commands/revisar-spec.md`
- Create: `.claude/commands/revisar-pr.md`

**Interfaces:**
- Consumes: `docs/skills/code-review.md`, `spec-cambio.md`, `seguimiento-github.md` (Task 3); subagente `revisor-codigo` (Task 4).
- Produces: casos de prueba (sección en el archivo de historia), issues de bug, aprobaciones de spec, reviews de PR.

- [ ] **Step 1: Escribir `generar-casos.md`**

```markdown
---
description: Genera casos de prueba desde los criterios de aceptación de una historia.
argument-hint: [numero-issue o HU-NN]
---

**Rol:** qa. **Fase requerida:** `ejecucion`.

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después:

1. Ubicá la historia (por issue o HU-NN) y leé sus CA + la spec de cambio si
   existe.
2. Por cada CA-{NN}-{MM} generá casos de prueba con formato:
   - **TC-{NN}-{MM}-{k}**: precondiciones / pasos / resultado esperado.
   Cubrir happy path Y flujos alternativos (errores, límites, permisos).
3. Agregá los casos como sección `## Casos de prueba` al final del archivo de
   la historia en docs/gestion/historias/ y como comentario en el issue.
4. Commit + push (`historia: casos de prueba HU-{NN}`).
```

- [ ] **Step 2: Escribir `registrar-bug.md`**

```markdown
---
description: Registra un bug como issue vinculado a su historia.
---

**Rol:** qa (también dev si encuentra un bug fuera de su tarea).
**Fase requerida:** `ejecucion`.

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después:

1. Pedí: qué historia/funcionalidad afecta, pasos para reproducir, resultado
   esperado vs actual, severidad (bloqueante | alta | media | baja), y
   evidencia (capturas al intake si hay).
2. Mostrá el issue propuesto: título `BUG: {resumen}`, labels tipo:bug +
   status:ready, body con lo relevado + link a la historia afectada + caso de
   prueba TC que falló si aplica.
3. Con OK: creá el issue con gh, agregalo al Project en Todo, y si es
   bloqueante etiquetá también la historia afectada con status:blocked.
4. Commit + push si hubo evidencia ingerida (`ingesta: evidencia bug #{N}`).
```

- [ ] **Step 3: Escribir `revisar-spec.md`**

```markdown
---
description: Revisión de Tech Lead de una spec de cambio antes de implementar.
argument-hint: [numero-issue]
---

**Rol:** tl. **Fase requerida:** `ejecucion`.

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después:

1. Ubicá la spec en borrador del issue indicado (o listá las specs en
   borrador si no vino argumento).
2. Revisala contra: la historia (¿cubre todos los CA?), el SDD del sistema
   (¿el diseño es coherente con lo que existe?), y docs/skills/spec-cambio.md
   (¿tiene todas las secciones con contenido real?).
3. Veredicto:
   - Aprobada → actualizar `Estado: aprobada` en la spec, comentar el issue.
   - Cambios → listar observaciones etiquetadas [BLOCKING]/[NIT] en un
     comentario del issue y avisar al dev. La spec queda en borrador.
4. Commit + push (`spec: revision issue #{N} - {veredicto}`).
```

- [ ] **Step 4: Escribir `revisar-pr.md`**

```markdown
---
description: Code review de Tech Lead de un PR contra su spec de cambio.
argument-hint: [numero-issue o url-del-pr]
---

**Rol:** tl. **Fase requerida:** `ejecucion`.

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después:

1. Ubicá el PR (por issue → link en el comentario, o URL directa) y su spec
   de cambio.
2. Delegá al subagente `revisor-codigo` con la spec y el PR (gh pr diff).
3. Con sus hallazgos:
   - Sin [BLOCKING] ni [SPEC-DIVERGENCE] → aprobar el PR con gh pr review
     --approve y resumen de lo verificado.
   - Con hallazgos → gh pr review --request-changes con los hallazgos
     etiquetados; si hay [SPEC-DIVERGENCE], activar la regla de divergencia
     de docs/skills/spec-cambio.md.
4. El merge lo hace un humano (o quien el proyecto defina) — este comando
   nunca mergea.
```

- [ ] **Step 5: Verificar los 18 comandos completos**

Run: `python -c "import glob,os; cmds=set(os.path.basename(f) for f in glob.glob('.claude/commands/*.md')); req={'init-proyecto.md','definir-equipo.md','mi-setup.md','ingestar.md','registrar-minuta.md','mapear-sistema.md','generar-historias.md','asignar.md','replanificar.md','reporte.md','estado.md','tomar-tarea.md','implementar.md','finalizar-tarea.md','generar-casos.md','registrar-bug.md','revisar-spec.md','revisar-pr.md'}; print('OK' if req==cmds else ('faltan', req-cmds, 'sobran', cmds-req))"`
Expected: `OK`

- [ ] **Step 6: Commit**

```bash
git add .claude/commands/
git commit -m "feat: comandos de qa y tech lead - casos, bugs, revision de spec y pr"
```

---

### Task 10: README del template y validación cruzada final

**Files:**
- Modify: `README.md` (hoy tiene solo `# project-mng-artf`)

**Interfaces:**
- Consumes: todo lo anterior.

- [ ] **Step 1: Escribir `README.md`**

```markdown
# project-mng-artf — Template de Gestión de Proyectos

Template de repositorio para proyectos de la software factory: gestión +
contexto + SDD, operado con Claude Code. Se clona por cada proyecto nuevo.

## Cómo usar el template

1. Crear el repo del proyecto desde este template (GitHub "Use this template",
   o clonar y cambiar el remote).
2. Abrir Claude Code en el repo nuevo y correr `/init-proyecto` — la
   entrevista inicial configura todo (cliente, repos de código, GitHub Project).
3. Volcar el material del cliente (PDFs, mails, lo que haya) en
   `docs/contexto/intake/` y correr `/ingestar` hasta que el contexto esté
   completo. Si hay repos de código accesibles, correr `/mapear-sistema`.
4. Definir el equipo con `/definir-equipo`. Cada miembro clona el repo y
   corre `/mi-setup` en su máquina.
5. El PM genera el plan con `/generar-historias`. Arranca la ejecución.

## Comandos

Ver la tabla "Comandos por rol" en `CLAUDE.md`. Resumen: todos ingieren
contexto (`/ingestar`, `/registrar-minuta`); el PM planifica y reporta; los
devs toman tareas, generan specs y el agente implementa sobre los repos de
código; QA y Tech Lead son roles opcionales.

## Principios

- **Nada queda afuera:** mails, minutas y decisiones del proyecto viven acá.
- **La knowledge base y las specs mandan** — el agente pregunta, no inventa.
- **Estado explícito:** `proyecto.yaml` dice en qué fase está todo.
- **Trazabilidad:** cada dato destilado cita su fuente.

## Mantenimiento del template

Las mejoras descubiertas en proyectos reales se backportean acá para que los
proyectos futuros nazcan mejores. Diseño completo:
`docs/superpowers/specs/2026-08-18-artifactory-gestion-design.md`.
```

- [ ] **Step 2: Validación cruzada final** — escribir y correr un script temporal de coherencia (en el scratchpad, no en el repo):

El script verifica, imprimiendo `OK` o la lista de errores:
1. Todo comando mencionado en la tabla "Comandos por rol" de CLAUDE.md existe como `.claude/commands/{cmd}.md` (extraer con regex `/([a-z-]+)` y filtrar contra la lista de 18).
2. Toda referencia `docs/skills/{nombre}.md` en comandos y agentes apunta a un archivo existente.
3. Todo subagente nombrado en los comandos (`analista-contexto`, `generador-historias`, `implementador-sdd`, `revisor-codigo`, `redactor-reportes`) existe como `.claude/agents/{nombre}.md`.

Expected: `OK`

- [ ] **Step 3: Revisión manual rápida** — leer CLAUDE.md de punta a punta confirmando que la tabla "Comandos por rol" coincide con los 18 comandos creados y que la tabla de Fases coincide con las validaciones de fase declaradas en cada comando. Corregir cualquier desalineación.

- [ ] **Step 4: Commit final y push**

```bash
git add README.md
git commit -m "docs: readme del template con guia de uso"
git push origin main
```

---

## Self-Review (ejecutada al escribir este plan)

- **Cobertura de spec:** §3 estructura → Task 1; §10 CLAUDE.md → Task 2; skills de §3 → Task 3 (los 6); subagentes de §3 → Task 4 (los 5); §4 fases + §5 comandos → Tasks 5-9 (los 18 comandos de la spec); §6 ingesta → Task 3.1 + Task 6; §7 SDD → Task 3.3 + Tasks 6/8; §8 protocolo de sesión → Task 2 (definición) + referenciado en todos los comandos; §9 GitHub → Task 3.5 + Tasks 5/7; §11 mantenimiento → README (Task 10); §12 fuera de alcance → respetado (sin plugin, sin integraciones externas, ingesta manual).
- **Placeholders:** ninguno — todos los comandos, agentes y skills tienen su contenido completo o sus requisitos de contenido enumerados ítem por ítem.
- **Consistencia de nombres:** enum de fases (`plantilla|contexto|roles|planificacion|ejecucion`) y roles (`pm|dev|qa|tl`) idénticos en Tasks 1, 2, 5-9; nombres de subagentes idénticos en Tasks 4 y 6-9; prefijos de commit (`ingesta:`, `historia:`, `minuta:`, `spec:`, `estado:`) idénticos en Tasks 2 y 5-9; secciones de CLAUDE.md citadas por los comandos ("Protocolo de Sesión", "Comandos por rol") definidas en Task 2.
