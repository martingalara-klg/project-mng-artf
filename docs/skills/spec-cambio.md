# Spec de cambio

## Cuándo leer este skill

Lo lee `/tomar-tarea` al generar la spec de un cambio, y `/revisar-spec` al
aprobarla o pedirle ajustes.

## El patrón

Antes de tocar código, todo cambio tiene una spec en
`docs/sdd/cambios/YYYY-MM-DD-{numero-issue}-{slug}.md`. La spec es el
puente entre la historia (el "qué") y el diseño técnico (el "cómo") — se
escribe antes de implementar, no después.

Template exacto:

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

El campo **Estado** avanza en un solo sentido: `borrador` → `aprobada` →
`implementada`. `/revisar-spec` es quien mueve de `borrador` a `aprobada`;
`/finalizar-tarea` es quien mueve a `implementada`, una vez que el código y
los tests están mergeados.

### Regla de divergencia (verbatim de la spec de diseño §7)

Si al implementar el código real no coincide con el SDD base, el dev no
improvisa: reporta la divergencia, se actualiza el SDD base, y recién
entonces sigue con la implementación.

## Antipatrones

- Escribir la spec después de haber escrito el código (documentar lo que ya
  se hizo en vez de diseñar antes de hacerlo).
- Specs que repiten la historia palabra por palabra sin agregar diseño
  técnico real.
- No listar riesgos, o listarlos de forma genérica sin relación al cambio
  concreto.
