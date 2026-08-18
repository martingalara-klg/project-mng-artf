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
