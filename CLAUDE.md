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
- `docs/contexto/knowledge-base/decisiones.md` es apéndice-only: nunca editar ni borrar
  entradas existentes.

## Nunca sin preguntar

- Subir issues, milestones o asignaciones a GitHub sin OK.
- Pisar o editar decisiones existentes en la knowledge base.
- Implementar sin spec de cambio en `docs/sdd/cambios/`.
- Tocar ramas protegidas o hacer push directo a la rama base de un repo de código.
- Borrar archivos crudos de `docs/contexto/procesados/`.
- Resolver una ambigüedad del contexto por cuenta propia.
