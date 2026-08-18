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
