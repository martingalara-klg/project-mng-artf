---
description: Registra un bug como issue vinculado a su historia.
---

**Rol:** qa (también dev si encuentra un bug fuera de su tarea).
**Fase requerida:** `ejecucion`.

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después:

1. Pedí: qué historia/funcionalidad afecta, pasos para reproducir, resultado
   esperado vs actual, severidad (bloqueante | alta | media | baja), y
   evidencia (capturas al intake si hay).
2. Mostrá el issue propuesto: título `BUG: {resumen}`, labels tipo:bug +
   status:ready, body con lo relevado + link a la historia afectada + caso de
   prueba TC que falló si aplica.
3. Con OK: creá el issue con gh, agregalo al Project en Todo, y si es
   bloqueante etiquetá también la historia afectada con status:blocked.
4. Commit + push si hubo evidencia ingerida (`ingesta: evidencia bug #{N}`).
