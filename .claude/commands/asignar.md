---
description: Asigna issues a miembros del equipo balanceando carga contra las fechas de milestone.
argument-hint: [numero-issue miembro] (sin args propone un plan de asignación)
---

**Rol:** pm. **Fase requerida:** `ejecucion`.

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después:

1. Si vino $ARGUMENTS (issue + miembro): validá que el miembro existe y su rol
   corresponde al tipo del issue, mostrá el cambio y con OK asigná con gh.
2. Sin argumentos: relevá con gh los issues abiertos sin asignar y la carga
   actual por miembro (issues In Progress + estimaciones), y proponé un plan
   de asignación que cierre con las fechas de milestone. Mostralo como tabla:
   issue / estimación / milestone / asignado propuesto / carga resultante.
3. Con OK, aplicá las asignaciones con gh (--add-assignee) y comentá cada
   issue con el motivo si no es obvio.
4. Nada se asigna sin OK.
