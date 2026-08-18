# Code review contra la spec

## Cuándo leer este skill

Lo leen `/revisar-pr` (vía el subagente `revisor-codigo`) y `/implementar`
como auto-chequeo antes de abrir el PR.

## El patrón

La pregunta central de todo review es una sola: **¿el código implementa
exactamente lo que la spec de cambio especifica? No más, no menos, no
diferente.** Cualquier otro criterio de revisión es secundario a esta
pregunta.

### Checklist

- Cumple los criterios de aceptación (CA-XX) de la historia.
- Respeta el diseño descrito en la spec de cambio
  (`docs/sdd/cambios/`) — archivos, flujo, contratos.
- Hay tests presentes y cada uno se puede mapear a un CA-XX concreto.
- No hay secretos hardcodeados (API keys, passwords, tokens).
- No hay cambios fuera del alcance declarado en la spec — si el PR toca algo
  que la spec no menciona, eso es una divergencia, no un extra bienvenido.
- El branching siguió la convención del repo (`docs/skills/branching.md`).
- El PR referencia el issue de gestión por URL completa.

### Etiquetas de comentario

- `[BLOCKING]`: no se mergea sin resolver.
- `[SPEC-DIVERGENCE]`: el código difiere de lo que dice la spec — esto
  activa la regla de divergencia de `docs/skills/spec-cambio.md`: se
  reporta, se actualiza el SDD base, y recién después se sigue.
- `[NIT]`: comentario opcional, no bloquea el merge.

## Antipatrones

- Aprobar por confianza en el autor sin leer el diff completo.
- Hacer un review de estilo (formato, nombres) mientras se ignora si el
  código cumple la spec.
- Pedir cambios que están fuera del alcance de la tarea en cuestión — eso es
  una historia nueva, no un comentario de review.
