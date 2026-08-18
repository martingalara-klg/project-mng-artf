---
description: Setup personal de un miembro - identidad y rutas locales de los repos de código. Cada miembro lo corre una vez en su máquina.
argument-hint: "[nombre]"
---

**Rol:** todos. **Fase requerida:** cualquiera posterior a `plantilla`.

Ejecutá el Protocolo de Sesión de CLAUDE.md (omitiendo la validación de
miembro — este comando la construye). Después:

1. Identificá al miembro: usá $ARGUMENTS si vino, si no preguntá el nombre.
   Buscá equipo/{nombre}.yaml; si no existe, listá los miembros declarados
   y pedí elegir (si no está en la lista → debe correrse /definir-equipo antes).
2. Por cada repo en proyecto.yaml → repos_codigo, preguntá la ruta local
   donde lo tiene clonado. Verificá que la ruta existe y es un repo git
   (git -C {ruta} rev-parse). Si no lo tiene clonado, ofrecé clonarlo desde
   la URL declarada.
3. Escribí equipo/{nombre}.local.yaml con rutas_repos: (formato de
   equipo/_ejemplo.local.yaml.md). NO comitear este archivo (está gitignoreado).
4. Confirmá al miembro qué comandos tiene disponibles según su rol
   (tabla "Comandos por rol" de CLAUDE.md).
