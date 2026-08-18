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
