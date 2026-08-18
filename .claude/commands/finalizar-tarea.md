---
description: Cierre de una tarea - checklist final, issue a Done y aprendizajes a la knowledge base.
argument-hint: [numero-issue]
---

**Rol:** dev. **Fase requerida:** `ejecucion`.

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después:

1. Verificá con gh el estado del PR de la tarea: ¿mergeado? Si no, mostrá el
   estado (reviews pendientes, checks fallando) y terminá — no se cierra una
   tarea con PR abierto.
2. Checklist de cierre (mostrar cada ítem con su resultado):
   - PR mergeado en el repo de código.
   - Spec en estado `implementada` con link al PR.
   - Si la implementación tocó algo que el SDD base describe: ¿se actualizó
     docs/sdd/sistema/? Si no, actualizarlo ahora.
   - ¿Quedaron aprendizajes que sirvan a futuro (comportamiento del sistema
     descubierto, restricción del cliente)? → agregarlos a la knowledge base
     con fuente.
3. Mové el issue a Done y cerralo con un comentario de resumen.
4. Commit + push (`estado: issue #{N} finalizado`).
