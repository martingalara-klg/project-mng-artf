---
description: Foto del proyecto - fase, milestones vs fechas, tareas por persona, bloqueantes, últimos hitos.
---

**Rol:** todos. **Fase requerida:** cualquiera posterior a `plantilla`.

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después mostrá, en este orden:

1. **Proyecto:** nombre, cliente, fase actual (proyecto.yaml).
2. **Milestones:** tabla nombre / fecha / issues done vs total / en riesgo
   (sí, si la estimación restante no entra antes de la fecha) — datos de gh.
3. **Por persona:** issues In Progress y Todo asignados, con estimación.
4. **Bloqueantes:** issues con label status:blocked y conflictos abiertos en
   acuerdos-pendientes.md.
5. **Últimos hitos:** últimas 5 entradas de cronologia.md y últimas decisiones.
6. Si la fase no es `ejecucion`: en vez de milestones, mostrar el checklist de
   la fase (qué falta para avanzar a la siguiente).

Solo lectura: este comando no escribe nada (omite el paso 5 del Protocolo).
