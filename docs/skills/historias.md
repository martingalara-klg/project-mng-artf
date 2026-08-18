# Historias de usuario

## Cuándo leer este skill

Lo leen `/generar-historias` y `/replanificar` (vía el subagente
`generador-historias`) antes de escribir o modificar cualquier historia.

## El patrón

Cada historia se genera primero como archivo versionado en
`docs/gestion/historias/HU-{NN}-{slug}.md`. Esa es la fuente de verdad; recién
con el OK explícito del PM se sube como GitHub Issue (ver
`docs/skills/seguimiento-github.md`). Nunca al revés.

Template exacto de historia:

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

### Reglas

- Los CA tienen que ser verificables: un tester tiene que poder responder
  sí/no sobre cada uno sin margen de interpretación.
- Toda historia cita explícitamente de qué parte de la knowledge base sale
  (archivo y sección, o número de entrada de `decisiones.md`). Si no hay de
  dónde citar, la historia no está lista para generarse — hay que preguntar.
- Antes de subir un lote de historias, sumar las estimaciones por milestone
  y compararlas contra la fecha comprometida y la capacidad del equipo (según
  `equipo/{nombre}.yaml`). Si no cierra, alertar ANTES de subir — nunca subir
  y avisar después.
- La estimación de una historia asume que quien estima conoce el SDD del
  sistema afectado (`docs/sdd/sistema/`); si no existe SDD de esa zona,
  primero hay que generarlo o marcarlo como hueco de contexto.

## Antipatrones

- Historias sin criterios de aceptación.
- CA ambiguos ("que funcione bien", "que sea rápido") en lugar de
  condiciones verificables.
- Estimar una historia sin conocer el SDD del sistema que toca.
- Subir historias a GitHub sin el OK explícito del PM.
