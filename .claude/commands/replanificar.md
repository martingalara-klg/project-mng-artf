---
description: Recalcula el plan ante cambios de alcance o retrasos - muestra impacto en fechas y propone ajustes.
---

**Rol:** pm. **Fase requerida:** `ejecucion`.

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después:

1. Relevá el estado real: issues por milestone con su estado, estimaciones
   restantes, y fechas de milestone (gh).
2. Preguntá qué disparó la replanificación si no es obvio de la última
   ingesta (nuevo requerimiento, retraso, cambio de alcance del cliente).
3. Delegá al subagente `generador-historias` en modo replanificación: con la
   knowledge base actualizada + el estado real, que proponga: historias
   nuevas/modificadas/descartadas, movimientos entre milestones, y fechas
   nuevas si hacen falta.
4. Mostrá el ANTES vs DESPUÉS: qué milestone se mueve, cuánto, y por qué.
   Impacto en compromisos con el cliente resaltado.
5. Con OK: aplicá en GitHub (milestones, issues) y registrá la decisión de
   replanificación en decisiones.md con su motivo.
6. Commit + push (`historia: replanificacion {motivo corto}`).
