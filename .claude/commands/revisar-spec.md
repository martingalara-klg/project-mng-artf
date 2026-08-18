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
