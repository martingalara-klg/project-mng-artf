---
description: Ingeniería inversa de los repos de código - genera el SDD base descriptivo en docs/sdd/sistema/.
argument-hint: [nombre-repo | todos]
---

**Rol:** pm, dev, tl. **Fase requerida:** cualquiera posterior a `plantilla`.
Requiere el .local.yaml del miembro (rutas de los repos).

Ejecutá el Protocolo de Sesión de CLAUDE.md. Después:

1. Determiná el alcance: $ARGUMENTS (un repo) o todos los de repos_codigo.
   Verificá las rutas locales; hacé git pull de la rama base en cada uno.
2. Por cada repo, lanzá un subagente de exploración (en paralelo si son
   varios) que genere:
   - docs/sdd/sistema/{repo}/overview.md — módulos, patrones, convenciones
     detectadas, stack con versiones reales (de los manifests del repo).
   - docs/sdd/sistema/{repo}/contratos.md — endpoints/interfaces públicas a
     nivel resumen (método, ruta, propósito, shapes principales).
   - docs/sdd/sistema/{repo}/deuda-y-riesgos.md — partes frágiles, sin tests,
     hardcodeos, dependencias desactualizadas.
3. Generá o actualizá docs/sdd/sistema/arquitectura.md — mapa general: cómo
   se comunican los repos, stack de cada uno, deploy (lo inferible + lo que
   diga la knowledge base).
4. Este SDD es DESCRIPTIVO: documenta lo que hay, no lo que debería ser.
   Marcá incertidumbres como "(inferido, verificar)".
5. Mostrá el resumen y los huecos (qué no se pudo determinar del código).
6. Commit + push (`spec: sdd base de {repos}`).
