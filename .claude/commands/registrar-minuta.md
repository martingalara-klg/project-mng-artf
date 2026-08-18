---
description: Registra una reunión - destila acuerdos y action items de una transcripción o notas, y propone issues por los compromisos detectados.
---

**Rol:** todos. **Fase requerida:** cualquiera posterior a `plantilla`.

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después:

1. Pedí el material si no vino: transcripción pegada, notas, o un archivo ya
   puesto en intake/. Pedí también fecha y participantes si no surgen del texto.
2. Delegá al subagente `analista-contexto` con instrucción de minuta: destilar
   a docs/gestion/minutas/YYYY-MM-DD-{slug}.md con secciones: Participantes,
   Temas tratados, Acuerdos, Action items (quién + qué + para cuándo),
   Pendientes de confirmación.
3. Propagá a la knowledge base: acuerdos → decisiones.md o
   acuerdos-pendientes.md según estén confirmados o no; eventos → cronologia.md.
   Conflictos e impactos: mismo tratamiento que /ingestar.
4. Por cada action item que sea trabajo del equipo, proponé crear un issue
   (tipo:tarea, origen:cliente o interno). Solo crear con OK explícito.
5. Commit + push (`minuta: reunion {YYYY-MM-DD} {slug}`).
