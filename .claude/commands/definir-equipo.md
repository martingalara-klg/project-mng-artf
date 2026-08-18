---
description: Declara los roles y nombres del equipo del proyecto. Corre después de la fase de contexto.
---

**Rol:** quien inicializa (normalmente pm). **Fase requerida:** `roles` (si la
fase es `contexto`, preguntar si el contexto ya es suficiente; con OK,
actualizar `fase: roles` y seguir).

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después:

1. Preguntá los miembros: nombre corto (para el archivo), nombre completo,
   rol (pm | dev | qa | tl), contacto, y usuario de GitHub.
2. Por cada miembro creá equipo/{nombre}.yaml con el formato de
   equipo/_ejemplo.yaml.
3. Actualizá proyecto.yaml → equipo con el resumen (nombre + rol).
4. Recordá que cada miembro debe correr /mi-setup en su máquina.
5. Preguntá si ya se pasa a planificación; con OK actualizá
   `fase: planificacion`, si no quedate en `roles`.
6. Commit + push (`estado: equipo definido`).
