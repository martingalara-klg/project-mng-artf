# Branching en repos de código

## Cuándo leer este skill

Lo leen `/implementar` y `/finalizar-tarea` (vía el subagente
`implementador-sdd`) antes de tocar cualquier repo de código.

## El patrón

La convención de cada repo de código está declarada en
`proyecto.yaml → repos_codigo[].branching` (`gitflow | trunk | custom`),
junto con `repos_codigo[].rama_base`. El comportamiento cambia según cuál sea:

- **`gitflow`**: la rama base es la declarada en `rama_base` (típicamente
  `develop`). Se crea `feature/{numero-issue}-{slug}` desde la base
  actualizada. El PR va contra la base. Nunca se mergea localmente.
- **`trunk`**: la rama base es `main`. Las ramas son cortas:
  `{numero-issue}-{slug}`. El PR va contra `main`. Se rebasea antes de abrir
  el PR para mantener el historial lineal.
- **`custom`**: las reglas específicas de ese repo no viven en este archivo
  de forma genérica — se documentan en la sección `## Reglas custom por
  repo` de este mismo skill, y las completa `/init-proyecto` al declarar el
  repo.

### Reglas universales

- Siempre partir de la rama base con `git pull` fresco antes de crear una
  rama nueva — nunca ramificar desde el estado local viejo.
- Nunca push directo a la rama base de un repo de código.
- Nunca tocar ramas protegidas del cliente.
- El nombre de la rama siempre incluye el número de issue del repo de
  gestión (no del repo de código), para poder rastrear el trabajo desde el
  tablero.
- Los commits en el repo de código siguen la convención del cliente si
  existe documentada; si no existe, se usa `<type>: descripción`.

## Reglas custom por repo

(la completa `/init-proyecto` si algún repo usa branching custom)

## Antipatrones

- Crear una rama nueva desde otra feature branch en vez de desde la base
  actualizada.
- Abrir un PR sin referencia al issue del repo de gestión.
- Force push sin `--force-with-lease`.
