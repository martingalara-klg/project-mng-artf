---
description: Inicializa un proyecto nuevo desde el template - entrevista inicial, GitHub Project y proyecto.yaml. Se corre UNA sola vez.
---

**Rol:** quien inicializa (normalmente pm). **Fase requerida:** `plantilla`.
Si `proyecto.yaml → fase` no es `plantilla`, abortar: "Este proyecto ya fue
inicializado (fase actual: {fase})".

Ejecutá el Protocolo de Sesión de CLAUDE.md (omitiendo el paso de miembro,
que todavía no existe). Después:

1. **Entrevista inicial** — preguntá de a uno:
   - Nombre del proyecto y descripción en una línea.
   - Cliente.
   - Tipo de trabajo: evolutivo | greenfield | mixto.
   - Repos de código: por cada uno, nombre, URL, rama base, y convención de
     branching (gitflow | trunk | custom). Si custom, pedí las reglas y
     agregalas a docs/skills/branching.md en "Reglas custom por repo".
   - Org de GitHub y nombre de este repo de gestión.
2. **Crear infraestructura GitHub** (con OK previo, mostrando qué se va a crear):
   - GitHub Project con columnas Todo / In Progress / In Review / Done.
   - Labels estándar de docs/skills/seguimiento-github.md.
3. **Escribir proyecto.yaml** con todo lo relevado + project_number del
   Project creado + `fase: contexto`.
4. **Personalizar CLAUDE.md**: reemplazar {NOMBRE_PROYECTO} del título por el
   nombre real.
5. Commit + push (`estado: inicializacion del proyecto {nombre}`).
6. Mostrar próximos pasos: volcar material en docs/contexto/intake/ y correr
   /ingestar; correr /mapear-sistema si los repos de código son accesibles.
