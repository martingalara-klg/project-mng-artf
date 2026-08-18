# Artifactory de Gestión de Proyectos — Diseño

**Fecha:** 2026-08-18
**Estado:** Aprobado en diseño, pendiente de plan de implementación
**Repo:** `project-mng-artf` (este repo ES el template)

---

## 1. Propósito

Repositorio plantilla para una software factory que toma proyectos de **desarrollo evolutivo de aplicaciones ya vivas** (además de greenfield). Por cada proyecto nuevo se clona este template a un repo propio, se inicializa, y desde ahí se opera el 100% del ciclo del proyecto:

1. Ingesta de contexto (PDFs, mails, imágenes, transcripciones) → knowledge base destilada.
2. Definición de equipo con roles y nombres reales (PM, Developers, y opcionalmente QA y Tech Lead).
3. Generación de historias de usuario con criterios de aceptación, estimaciones y plazos (milestones).
4. Ejecución: los devs toman tareas, generan specs de cambio (SDD) y el agente implementa sobre los repos de código.
5. Registro continuo: mails, minutas y transcripciones que **cualquier** miembro sube; nada del proyecto queda fuera del repo.

Principio rector heredado de la metodología SDD de la factory (adminprop/clarix): **la knowledge base y las specs mandan; ante ambigüedad el agente pregunta, nunca inventa; nada se pisa en silencio.**

## 2. Decisiones estructurales

| # | Decisión | Elección |
|---|---|---|
| 1 | Relación con el código | **Repo de gestión separado.** El código vive en sus propios repos (del cliente o propios); este repo los referencia y opera sobre ellos por rutas locales configuradas por cada miembro. Nada se agrega a los repos de código. |
| 2 | Tracking de tareas | **GitHub Issues + Projects** (patrón ya probado en la factory), creados por el comando de inicialización. |
| 3 | Interacción del equipo | **Claude Code + slash commands por rol.** Cada miembro clona el repo de gestión y opera con comandos según su rol. |
| 4 | SDD en apps vivas | **Ingeniería inversa + specs por cambio.** Un SDD base descriptivo generado escaneando los repos de código, más una spec puntual por cada historia/cambio. |
| 5 | Archivos crudos | **Crudos + knowledge base.** Los originales se archivan versionados (trazabilidad); el agente destila a markdown temático. |
| 6 | Plazos | **GitHub Milestones con fecha** = entregas comprometidas; las historias se asignan a milestones y el agente alerta si la carga no cierra. |
| 7 | Roles | PM y Developer completos en el MVP; QA y Tech Lead definidos como roles opcionales (cada rol es configuración, no código hardcodeado). |
| 8 | Empaquetado | Repo template clonable (no plugin). Los comandos son genéricos y leen lo específico de `proyecto.yaml` y `docs/`, para poder migrar a plugin en el futuro sin reescribir. |

## 3. Estructura del repo

```
{proyecto}/
├── CLAUDE.md                     ← constitución: reglas del agente, fases, protocolo de sesión, "nunca sin preguntar"
├── proyecto.yaml                 ← ESTADO: fase actual, cliente, roles+nombres, repos de código,
│                                    milestones, config de GitHub Project, convención de branching
├── .claude/
│   ├── commands/                 ← slash commands por fase y rol (§5)
│   ├── agents/                   ← subagentes: analista-contexto, generador-historias,
│   │                                implementador-sdd, revisor-codigo, redactor-reportes
│   └── settings.json             ← permisos preaprobados (gh, git, lectura de repos hermanos)
├── docs/
│   ├── contexto/
│   │   ├── intake/               ← acá se vuelcan los crudos (PDFs, mails, imágenes, transcripciones)
│   │   ├── procesados/           ← crudos ya procesados, renombrados YYYY-MM-DD-descripcion.ext
│   │   └── knowledge-base/       ← destilado temático (§6)
│   ├── sdd/
│   │   ├── sistema/              ← SDD base descriptivo por ingeniería inversa (§7)
│   │   └── cambios/              ← una spec por historia/cambio evolutivo (§7)
│   ├── gestion/
│   │   ├── historias/            ← historias generadas (fuente, antes de subirse a GitHub)
│   │   ├── minutas/              ← minutas destiladas por fecha
│   │   └── reportes/             ← reportes de avance generados
│   └── skills/                   ← patrones: ingesta.md, historias.md, spec-cambio.md,
│                                    branching.md, seguimiento-github.md, code-review.md
└── equipo/
    ├── {nombre}.yaml             ← comiteado: nombre, rol, contacto
    └── {nombre}.local.yaml       ← gitignoreado: rutas locales de los repos de código en su máquina
```

- **`proyecto.yaml` es el corazón:** toda sesión lee CLAUDE.md + proyecto.yaml y sabe fase, miembros y repos. Nada se deduce.
- **`equipo/` separa lo compartido de lo local:** rol y nombre se comitean; rutas locales por máquina van gitignoreadas (`.local.yaml`).

## 4. Ciclo de vida (fases)

Registrado en `proyecto.yaml` → `fase: contexto | roles | planificacion | ejecucion`. Cada comando valida la fase antes de correr y guía si no corresponde. Las fases marcan qué es **bloqueante**, no una secuencia rígida: la ingesta funciona en cualquier fase; lo que no se puede es generar historias sin contexto mínimo ni ejecutar tareas sin historias aprobadas.

| Fase | Comando disparador | Salida |
|---|---|---|
| 0. Inicialización | `/init-proyecto` (una vez) | Entrevista inicial: nombre, cliente, tipo de trabajo, repos de código (nombres+URLs), org GitHub, convención de branching del proyecto. Crea el GitHub Project (columnas+labels) y escribe `proyecto.yaml`. Pasa a `contexto`. |
| 1. Contexto | `/ingestar` (iterativo) + `/mapear-sistema` | Knowledge base poblada + SDD base de los repos de código. Cada corrida reporta qué entendió y qué **huecos** de contexto quedan. El usuario declara el contexto suficiente → pasa a `roles`. |
| 2. Equipo | `/definir-equipo` + `/mi-setup` (cada miembro) | `equipo/{nombre}.yaml` por miembro; cada uno registra sus rutas locales con `/mi-setup`. |
| 3. Planificación | `/generar-historias` (PM) | Historias con CA, estimaciones y milestones con fecha; con OK del PM se suben como GitHub Issues. Pasa a `ejecucion`. |
| 4. Ejecución | comandos por rol (§5) | Día a día. La ingesta sigue abierta siempre. |

## 5. Comandos por rol

**Comunes (cualquier rol, incluido dev):**

| Comando | Qué hace |
|---|---|
| `/estado` | Foto del proyecto: fase, milestones vs fechas, tareas por persona y estado, bloqueantes, últimos hitos. |
| `/ingestar` | Procesa lo nuevo en `intake/` → knowledge base + archivo en `procesados/`. Registra el autor del aporte. Alerta impactos sobre historias/milestones activos. **Todos los roles ingieren** — los devs suben sus propios mails y minutas de reuniones donde el PM no estuvo. |
| `/registrar-minuta` | Atajo para reuniones: destila acuerdos + action items de una transcripción/notas, propone crear issues por los compromisos detectados. |
| `/mi-setup` | Primera sesión de cada miembro: identidad, rol, rutas locales de los repos de código. |

**PM:** `/generar-historias`, `/asignar` (balancea carga vs milestones), `/replanificar` (recalcula plan ante cambios, muestra impacto en fechas), `/reporte` (interno o en lenguaje cliente).

**Developer:** `/tomar-tarea` (elige issue `ready`, lee historia+contexto+SDD, genera la spec del cambio, mueve a In Progress), `/implementar` (ejecuta la spec sobre el repo de código por la ruta local: rama según convención, implementación por capas, tests, PR referenciando el issue), `/finalizar-tarea` (checklist de cierre + aprendizajes a la knowledge base).

**QA (opcional):** `/generar-casos` (casos de prueba desde los CA de una historia), `/registrar-bug`.

**Tech Lead (opcional):** `/revisar-spec` (si el rol existe, `/implementar` exige spec aprobada), `/revisar-pr`.

Reglas transversales:
- Cada comando identifica al miembro y **valida que su rol puede ejecutarlo**.
- Nada se sube a GitHub sin mostrar y pedir OK primero.
- El branching respeta `docs/skills/branching.md`, adaptado por proyecto en `/init-proyecto` (GitFlow, trunk-based, o lo que use el cliente).

## 6. Ingesta y knowledge base

**Entrada:** PDF, imágenes, .eml/.msg o texto de mails, transcripciones, Word/Excel, en `docs/contexto/intake/`. Nombre sugerido `YYYY-MM-DD-descripcion.ext`; si falta, el agente infiere la fecha y renombra al archivar.

**Destilado — archivos temáticos, nunca un documento gigante:**

| Archivo | Contenido |
|---|---|
| `cliente.md` | Quién es el cliente, contactos, organigrama, forma de trabajo |
| `objetivos.md` | Qué se quiere lograr, criterios de éxito, prioridades |
| `alcance.md` | Qué entra y qué NO entra (explícito) |
| `sistema-actual.md` | Descripción funcional de lo existente (complementa el SDD técnico) |
| `decisiones.md` | Registro numerado (#1, #2…): qué, cuándo, quién, por qué |
| `cronologia.md` | Línea de tiempo: reuniones, entregas, cambios de rumbo |
| `acuerdos-pendientes.md` | Dichos del cliente que esperan confirmación formal |
| `glosario.md` | Vocabulario del dominio del cliente |

**Reglas del pipeline:**
1. **Trazabilidad:** cada entrada destilada cita su fuente y quién la aportó: `(fuente: procesados/2026-08-12-mail-secretaria.pdf, aportó: Martín)`.
2. **Conflictos:** si algo nuevo contradice la knowledge base, el agente NO pisa en silencio — muestra el conflicto, propone la actualización, y con OK registra la nueva decisión (la vieja queda como histórico).
3. **Impacto:** tras cada ingesta cruza lo nuevo contra historias/milestones activos y alerta desactualizaciones.
4. `intake/` queda vacío tras procesar; los crudos viven en `procesados/`.

## 7. SDD evolutivo

**SDD base (`/mapear-sistema`, ingeniería inversa):** para cada repo de código, un subagente genera en `docs/sdd/sistema/`:
- `arquitectura.md` — mapa general: repos, comunicación entre ellos, stack, deploy.
- `{repo}/overview.md` — módulos, patrones, convenciones detectadas.
- `{repo}/contratos.md` — endpoints/interfaces públicas (nivel resumen, profundidad ajustada a app viva).
- `{repo}/deuda-y-riesgos.md` — partes frágiles, sin tests, hardcodeos.

Es **descriptivo** (documenta lo que hay). Se re-corre parcialmente cuando un cambio grande lo desactualiza.

**Specs por cambio (`docs/sdd/cambios/YYYY-MM-DD-{issue}-{slug}.md`):** qué pide la historia, qué partes del sistema toca (citando el SDD base), diseño del cambio, contratos nuevos/modificados, plan de testing, riesgos sobre lo existente. Unidad de trabajo del dev; aprobable por Tech Lead si el rol existe.

**Regla de divergencia:** si al implementar el código real no coincide con el SDD base, el dev no improvisa — reporta, se actualiza el SDD base, y recién entonces sigue.

## 8. Protocolo de sesión y sincronización

Todo comando ejecuta al inicio el mismo ritual (definido en CLAUDE.md):

1. **`git pull` del repo de gestión.** Si hay cambios entrantes, resumir qué subió el resto del equipo desde la última sesión.
2. **Frescura para implementar:** antes de `/tomar-tarea` o `/implementar`, además del pull de gestión, `git fetch` + pull de la rama base en el repo de código, y verificación de que la spec siga alineada con la knowledge base (¿hubo ingestas posteriores que la afecten?). Si algo cambió → reportar antes de escribir código.
3. **Checklist de contexto suficiente** antes de decisiones de implementación: historia + spec + SDD de la zona afectada presentes, y sin conflictos abiertos en `acuerdos-pendientes.md` que toquen la tarea. Si falta algo → detenerse y preguntar.
4. **Commit + push inmediato** al final de todo comando que escriba en el repo de gestión — lo no pusheado no existe para el equipo. Convención de mensajes: `ingesta:`, `historia:`, `minuta:`, `spec:`, `estado:`.

## 9. Tracking en GitHub

Creado por `/init-proyecto`:
- **Project:** columnas `Todo / In Progress / In Review / Done`.
- **Labels:** `rol:pm|dev|qa`, `tipo:historia|tarea|bug|spike`, `status:ready|blocked`, `origen:cliente|interno`.
- **Milestones** con fecha = entregas comprometidas al cliente.
- **Issues de historias** con template: contexto (links a knowledge base), criterios de aceptación CA-XX, estimación, repos afectados.
- Los **PRs se abren en los repos de código** pero siempre referencian el issue del repo de gestión por URL completa (cross-repo).

## 10. CLAUDE.md (constitución)

~150 líneas: identidad del sistema y regla de oro (knowledge base y specs mandan; ante ambigüedad preguntar, nunca inventar), protocolo de sesión (§8), tabla de fases y qué bloquea cada una, tabla de comandos por rol, convenciones (naming, commits, branching por proyecto), y la lista de **"nunca sin preguntar"**: subir issues sin OK, pisar decisiones de la knowledge base, implementar sin spec, tocar ramas protegidas del cliente, borrar crudos.

## 11. Mantenimiento del template

`project-mng-artf` versiona el template. Las mejoras descubiertas en proyectos reales se backportean al template para que los proyectos futuros nazcan mejores. Los comandos son genéricos (leen lo específico de `proyecto.yaml`/`docs/`) para permitir una futura migración a plugin de Claude Code sin reescritura.

## 12. Fuera de alcance (MVP)

- Plugin de Claude Code (evolución futura, §2 decisión 8).
- Integración con herramientas externas de gestión (Jira, Slack, etc.).
- Automatización de ingesta (bandeja de mail conectada, webhooks); la ingesta es manual vía `intake/`.
- Dashboards web; el reporte visual es GitHub Projects + `/reporte`.
- Roles adicionales a PM/Dev/QA/Tech Lead.
