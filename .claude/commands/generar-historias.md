---
description: Genera las historias de usuario con CA, estimaciones y milestones desde la knowledge base. Con OK las sube a GitHub.
---

**Rol:** pm. **Fase requerida:** `planificacion` o `ejecucion` (si la fase es
`roles`, preguntar si el equipo ya está definido; con OK, actualizar
`fase: planificacion` y seguir).

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después:

1. Delegá al subagente `generador-historias`. Su salida: archivos
   HU-{NN}-{slug}.md en docs/gestion/historias/ + resumen con estimaciones,
   milestones propuestos (con fechas) y alertas de capacidad.
2. Mostrá al PM el resumen completo: historias, CA, estimaciones, y el plan
   de milestones. Si la carga no cierra con las fechas, mostrá la alerta y
   opciones (mover historias, ajustar fechas, sumar gente).
3. Iterá con el PM hasta el OK (editar/agregar/quitar historias).
4. Con OK explícito:
   - Creá los milestones (docs/skills/seguimiento-github.md).
   - Creá un issue por historia (labels tipo:historia + status:ready,
     milestone, body = el archivo de la historia) y agregalo al Project en Todo.
   - Si la fase era `planificacion`, actualizá `fase: ejecucion`.
5. Commit + push (`historia: generacion inicial` o `historia: {resumen}`).
