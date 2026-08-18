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
