# Seguimiento en GitHub

## Cuándo leer este skill

Lo lee todo comando que toque GitHub: `/init-proyecto`, `/generar-historias`,
`/asignar`, `/tomar-tarea`, `/finalizar-tarea`, `/registrar-bug`, `/estado`.

## El patrón — configuración estándar

`/init-proyecto` crea esta configuración una sola vez, al arrancar el
proyecto:

- Un GitHub Project con columnas `Todo / In Progress / In Review / Done`.
- Labels fijas: `rol:pm`, `rol:dev`, `rol:qa`, `tipo:historia`, `tipo:tarea`,
  `tipo:bug`, `tipo:spike`, `status:ready`, `status:blocked`,
  `origen:cliente`, `origen:interno`.
- Milestones con fecha, una por cada entrega comprometida con el cliente.

Ningún comando inventa labels o columnas nuevas por fuera de esta lista sin
que el usuario lo pida explícitamente.

### Comandos `gh` de referencia

```bash
# Crear issue de historia
gh issue create --title "HU-{NN}: {título}" --body-file docs/gestion/historias/HU-{NN}-{slug}.md \
  --label "tipo:historia,status:ready" --milestone "{milestone}" --assignee {usuario-github}

# Listar issues listos de un miembro
gh issue list --assignee {usuario} --label "status:ready" --state open

# Mover item en el Project (obtener IDs primero)
gh project item-list {project_number} --owner {org} --format json
gh project item-edit --id {item-id} --project-id {project-id} \
  --field-id {status-field-id} --single-select-option-id {option-id}

# Crear milestone
gh api repos/{org}/{repo}/milestones -f title="{nombre}" -f due_on="{YYYY-MM-DD}T00:00:00Z"
```

### Regla de referencia cruzada

Los PRs viven en los repos de código, nunca en el repo de gestión, y siempre
referencian el issue de gestión por URL completa:
`https://github.com/{org}/{repo_gestion}/issues/{N}`. El issue de gestión, a
su vez, linkea de vuelta al PR en un comentario — la trazabilidad va en las
dos direcciones.

## Antipatrones

- Crear issues sin label de tipo (`tipo:historia`, `tipo:tarea`, `tipo:bug`,
  `tipo:spike`).
- Mover un item de columna en el Project sin comentar por qué.
- Cerrar un issue sin un PR mergeado o sin justificación explícita de por
  qué se cierra sin PR.
