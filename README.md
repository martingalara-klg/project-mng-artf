# project-mng-artf — Template de Gestión de Proyectos

Template de repositorio para proyectos de la software factory: gestión +
contexto + SDD, operado con Claude Code. Se clona por cada proyecto nuevo.

## Cómo usar el template

1. Crear el repo del proyecto desde este template (GitHub "Use this template",
   o clonar y cambiar el remote).
2. Abrir Claude Code en el repo nuevo y correr `/init-proyecto` — la
   entrevista inicial configura todo (cliente, repos de código, GitHub Project).
3. Volcar el material del cliente (PDFs, mails, lo que haya) en
   `docs/contexto/intake/` y correr `/ingestar` hasta que el contexto esté
   completo. Si hay repos de código accesibles, correr `/mapear-sistema`.
4. Definir el equipo con `/definir-equipo`. Cada miembro clona el repo y
   corre `/mi-setup` en su máquina.
5. El PM genera el plan con `/generar-historias`. Arranca la ejecución.

## Comandos

Ver la tabla "Comandos por rol" en `CLAUDE.md`. Resumen: todos ingieren
contexto (`/ingestar`, `/registrar-minuta`); el PM planifica y reporta; los
devs toman tareas, generan specs y el agente implementa sobre los repos de
código; QA y Tech Lead son roles opcionales.

## Principios

- **Nada queda afuera:** mails, minutas y decisiones del proyecto viven acá.
- **La knowledge base y las specs mandan** — el agente pregunta, no inventa.
- **Estado explícito:** `proyecto.yaml` dice en qué fase está todo.
- **Trazabilidad:** cada dato destilado cita su fuente.

## Mantenimiento del template

Las mejoras descubiertas en proyectos reales se backportean acá para que los
proyectos futuros nazcan mejores. Diseño completo:
`docs/superpowers/specs/2026-08-18-artifactory-gestion-design.md`.
