---
description: Genera casos de prueba desde los criterios de aceptación de una historia.
argument-hint: [numero-issue o HU-NN]
---

**Rol:** qa. **Fase requerida:** `ejecucion`.

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después:

1. Ubicá la historia (por issue o HU-NN) y leé sus CA + la spec de cambio si
   existe.
2. Por cada CA-{NN}-{MM} generá casos de prueba con formato:
   - **TC-{NN}-{MM}-{k}**: precondiciones / pasos / resultado esperado.
   Cubrir happy path Y flujos alternativos (errores, límites, permisos).
3. Agregá los casos como sección `## Casos de prueba` al final del archivo de
   la historia en docs/gestion/historias/ y como comentario en el issue.
4. Commit + push (`historia: casos de prueba HU-{NN}`).
