# .opencode/ — estructura reservada de OpenCode

| | |
| --- | --- |
| **Fase** | Foundation v0.1.0 |
| **Estado** | ✅ Directorios creados · ⬜ **Vacíos a propósito** |
| **Regla** | **No se ha creado ningún agente, skill ni comando personalizado** |

---

## Propósito

Este directorio agrupa la configuración **de proyecto** de OpenCode (frente a la configuración global
del usuario, que vive fuera del repositorio). En Foundation v0.1.0 solo se han creado los tres
subdirectorios vacíos, para que la estructura esté lista cuando toque cada fase.

```text
.opencode/
├── README.md     # este archivo
├── agents/       # vacío — agentes en fase futura
├── skills/       # vacío — skills en fase futura
└── commands/     # vacío — comandos en fase futura
```

## Qué irá en cada directorio

| Directorio | Contenido previsto | Fase | Estado |
| --- | --- | --- | --- |
| `agents/` | Archivos Markdown de agentes propios (`.md` con *frontmatter*) | v0.5.0 · [`docs/04-agents-and-subagents/`](../docs/04-agents-and-subagents/README.md) | ⬜ Vacío |
| `skills/` | Skills del proyecto (`<skill-id>/SKILL.md`) | v0.6.0 · [`docs/05-skills/`](../docs/05-skills/README.md) | ⬜ Vacío |
| `commands/` | Comandos personalizados (`<nombre>.md`) | v0.7.0 · [`docs/06-custom-commands/`](../docs/06-custom-commands/README.md) | ⬜ Vacío |

## Base documental (documentación oficial de OpenCode)

Las rutas anteriores coinciden con las rutas de proyecto que publica la documentación oficial:

| Tipo | Ruta de proyecto | Documentación oficial |
| --- | --- | --- |
| Agentes | `.opencode/agents/<nombre>.md` | <https://opencode.ai/docs/agents/> |
| Skills | `.opencode/skills/<skill-id>/SKILL.md` | <https://opencode.ai/docs/skills/> |
| Comandos | `.opencode/commands/<nombre>.md` | <https://opencode.ai/docs/commands/> |

Además, OpenCode descubre automáticamente directorios compatibles (por ejemplo `.claude/…` y `.agents/…`)
y fuentes globales (`~/.config/opencode/…`). **En este proyecto solo se usará `.opencode/`**, para mantener
un único punto de entrada documentado.

## Reglas mientras esté vacío

1. **No** crear agentes, skills ni comandos hasta la fase que les corresponde.
2. **No** tratar los directorios como configuración activa: hoy no aportan nada a la sesión.
3. Cada contenido nuevo debe documentarse antes en su sección de `docs/` y registrarse en `CHANGELOG.md`.
4. No incluir aquí ningún archivo con credenciales, tokens ni secretos.

## Relación con otros archivos

- [`../AGENTS.md`](../AGENTS.md) reglas de trabajo de los agentes en este repositorio (a diferencia de
  `.opencode/agents/`, que definiría **perfiles de agente** de OpenCode; es un concepto distinto).
- [`../docs/04-agents-and-subagents/`](../docs/04-agents-and-subagents/README.md),
  [`../docs/05-skills/`](../docs/05-skills/README.md) y [`../docs/06-custom-commands/`](../docs/06-custom-commands/README.md)
  son donde se documentará cada contenido antes de crearlo.
