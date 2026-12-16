# 06 — Comandos personalizados

| | |
| --- | --- |
| **Tema** | Comandos personalizados (`/comando`) |
| **Estado** | ⬜ Pendiente |
| **Fase prevista** | v0.7.0 (ver [`ROADMAP.md`](../../ROADMAP.md)) |

## Propósito

Explicar cómo crear comandos propios que transformen un *prompt* corto en una instrucción completa.

## Contenido previsto

- [ ] Qué es un comando y cómo se invoca desde la interfaz.
- [ ] Comandos en Markdown: `.opencode/commands/<nombre>.md`.
- [ ] Comandos en JSON dentro de la configuración del proyecto.
- [ ] Campos de *frontmatter*: `description`, `agent`, `model`, `subagent`.
- [ ] Argumentos: `$ARGUMENTS` y posiciones `$1`, `$2`…
- [ ] Bloques de shell con `` !`comando` `` y sus riesgos de seguridad.
- [ ] Prioridad entre comandos globales y de proyecto.

## Nota de veridad

- El directorio `.opencode/commands/` existe desde Foundation v0.1.0, pero **no se ha creado ningún comando**.
- Ningún ejemplo de esta sección está probado todavía.

## Referencias oficiales

- Comandos: <https://opencode.ai/docs/commands/>
- Configuración: <https://opencode.ai/docs/config/>
