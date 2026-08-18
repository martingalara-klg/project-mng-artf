# Ingesta de contexto

## Cuándo leer este skill

Lo leen `/ingestar` y `/registrar-minuta` (este último vía el subagente
`analista-contexto`) antes de procesar cualquier archivo nuevo de
`docs/contexto/intake/`. Si el comando va a tocar la knowledge base, este
skill se lee primero, sin excepción.

## El patrón

La ingesta es un pipeline de 7 pasos. No se salta ninguno y el reporte final
siempre es el último paso.

1. **Listar lo nuevo.** Revisar `docs/contexto/intake/` y tomar todo archivo
   que no sea `.gitkeep`. Si no hay nada nuevo, terminar y avisarlo.
2. **Leer y clasificar.** Por cada archivo: leerlo (soporta PDF, imagen o
   texto), clasificar su tipo (mail, minuta, documento, imagen) e inferir su
   fecha — primero del nombre si sigue el patrón `YYYY-MM-DD-*`, si no del
   contenido (fecha de envío, fecha de reunión, etc.).
3. **Destilar.** Volcar lo relevante en el o los archivos temáticos de
   `docs/contexto/knowledge-base/` que correspondan (objetivos, alcance,
   cliente, sistema-actual, cronología, decisiones, acuerdos-pendientes,
   glosario). Cada entrada nueva termina siempre con la cita de trazabilidad:
   `(fuente: procesados/{archivo-normalizado}, aportó: {nombre-del-miembro})`.
   Sin esa cita, la entrada no se escribe.
4. **Detectar conflictos.** Si lo nuevo contradice algo que ya está en la
   knowledge base (fechas, alcance, acuerdos), no se pisa nada: se muestran
   ambas versiones al usuario, se propone la actualización, y solo con OK
   explícito se agrega una entrada nueva en `decisiones.md`. La entrada vieja
   queda como histórico — `decisiones.md` es apéndice-only.
5. **Detectar impacto.** Cruzar lo nuevo contra issues y milestones abiertos
   (`gh issue list`, `gh api`) y contra las specs vigentes en
   `docs/sdd/cambios/`. Alertar explícitamente qué quedó desactualizado por
   este nuevo contexto, aunque la ingesta en sí no lo corrija.
6. **Archivar el crudo.** Mover el archivo original a
   `docs/contexto/procesados/`, renombrado como `YYYY-MM-DD-descripcion.ext`.
   Al terminar, `intake/` debe quedar vacío (salvo `.gitkeep`).
7. **Reportar.** Cerrar siempre con tres partes explícitas: qué se entendió
   de cada archivo, qué se actualizó en la knowledge base (y qué conflictos
   se resolvieron), y qué huecos de contexto quedan — una lista concreta de
   preguntas abiertas para el equipo o el cliente, no una frase genérica.

## Antipatrones

- Resumir contenido en la knowledge base sin la cita de fuente y autor.
- Pisar una decisión o dato existente en lugar de mostrar el conflicto y
  pedir OK.
- Borrar o descartar los archivos crudos en vez de moverlos a `procesados/`.
- Terminar la ingesta sin reportar los huecos de contexto que quedan
  abiertos.
- Volcar todo en un único documento gigante en vez de distribuir en los
  archivos temáticos correspondientes de la knowledge base.
