# Formato de `equipo/{nombre}.local.yaml`

Archivo **local, gitignoreado** — lo genera `/mi-setup` en la máquina de cada
miembro. Contiene las rutas donde ese miembro tiene clonados los repos de
código declarados en `proyecto.yaml → repos_codigo`.

```yaml
# equipo/martin.local.yaml  (NO se comitea)
rutas_repos:
  api-usuarios: C:\Users\Ejemplo\WORK\cliente\api-usuarios
  api-pagos: C:\Users\Ejemplo\WORK\cliente\api-pagos
```

Las claves de `rutas_repos` deben coincidir exactamente con los `nombre` de
`repos_codigo` en `proyecto.yaml`.
