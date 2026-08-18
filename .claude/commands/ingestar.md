---
description: Procesa los archivos nuevos de docs/contexto/intake/ y los destila a la knowledge base. Cualquier rol puede ingerir.
---

**Rol:** todos. **Fase requerida:** cualquiera posterior a `plantilla`.

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después:

1. Listá lo nuevo en docs/contexto/intake/. Si está vacío, decilo y terminá.
2. Delegá el procesamiento al subagente `analista-contexto` (pipeline completo
   de docs/skills/ingesta.md), pasándole el nombre del miembro para la
   trazabilidad.
3. Con su resultado:
   - Si hay CONFLICTOS con la knowledge base: mostralos uno a uno y pedí OK
     antes de aplicar cada actualización (decisión nueva en decisiones.md).
   - Si hay IMPACTOS en issues/milestones/specs activos: listalos y proponé
     acciones (comentar el issue, avisar al PM, marcar spec desactualizada).
4. Mostrá el resumen: archivos procesados, knowledge base actualizada, y los
   HUECOS de contexto que quedan (preguntas abiertas para el usuario/cliente).
5. Commit + push (`ingesta: {resumen corto}`).
