# ROADMAP.md — Hoja de ruta del proyecto

> Fases de `opencode-professional-guide`.
> La numeración de versiones (`v0.x.0`) es una **convención propia de este proyecto** para ordenar el trabajo;
> no corresponde a versiones de OpenCode.

| | |
| --- | --- |
| **Fase actual** | Foundation v0.1.0 |
| **Fecha** | 2026-12-16 |
| **Regla** | Una fase solo se cierra cuando todo su contenido está verificado |

---

## Leyenda de estados

| Estado | Significado |
| --- | --- |
| 🟢 En curso | Trabajo activo |
| ⚪ Pendiente | Aún no iniciada |
| ✅ Cerrada | Contenido completo y verificado |

---

## Fases

### v0.1.0 — Foundation (🟢 En curso)

**Objetivo:** crear exclusivamente la estructura documental inicial y los archivos fundamentales.

| Entregable | Estado |
| --- | --- |
| `README.md` con misión, contexto e índice | ✅ Creado |
| `AGENTS.md` con reglas para los agentes | ✅ Creado |
| `ROADMAP.md` (este archivo) | ✅ Creado |
| `CHANGELOG.md` | ✅ Creado |
| `CONTRIBUTING.md` | ✅ Creado |
| `LICENSE` (MIT, oficial) | ✅ Creado · ⚠️ titular y año pendientes |
| Carpetas de `docs/` (14 secciones) | ✅ Creadas con índice |
| `docs/01-environment-setup/windows-11-setup.md` | ✅ Creado |
| Directorios `.opencode/agents/`, `.opencode/skills/`, `.opencode/commands/` | ✅ Creados (vacíos a propósito) |
| `architecture/decisions/` con explicación de ADR | ✅ Creado |
| Verificación final (árbol, enlaces, documentos, resumen) | 🟢 En curso |

**Fuera del alcance de esta fase:** DevFlow, código de aplicación, agentes/skills/comandos, dependencias,
configuración global de OpenCode, commits y push.

---

### Fases siguientes (⚪ Pendiente)

> El orden y el contenido se confirmarán al iniciar cada fase. Nada de lo listado aquí está probado todavía.

| Fase | Tema | Carpeta | Contenido previsto |
| --- | --- | --- | --- |
| v0.2.0 | Introducción al proyecto | `docs/00-introduction/` | Qué es la guía, público objetivo, cómo seguirla, relación guía ↔ DevFlow |
| v0.3.0 | Fundamentos de OpenCode | `docs/02-opencode-fundamentals/` | Qué es OpenCode, Desktop vs TUI vs Web, sesiones, espacios de trabajo, configuración de proyecto |
| v0.4.0 | Modelos y proveedores | `docs/03-models-and-providers/` | Proveedores gratuitos, modelos verificados, variantes, cuándo usar cada uno |
| v0.5.0 | Agentes y subagentes | `docs/04-agents-and-subagents/` | Agentes nativos, agentes propios, modos, lanzamiento de subagentes |
| v0.6.0 | Skills | `docs/05-skills/` | `SKILL.md`, descubrimiento, permisos, buenas prácticas |
| v0.7.0 | Comandos personalizados | `docs/06-custom-commands/` | Comandos Markdown y JSON, argumentos, shell blocks |
| v0.8.0 | Tools y permisos | `docs/07-tools-and-permissions/` | Herramientas disponibles, reglas `allow/ask/deny`, recursos |
| v0.9.0 | MCP | `docs/08-mcp/` | Servidores MCP, configuración, seguridad |
| v0.10.0 | Workflows profesionales | `docs/09-professional-workflows/` | Flujo de trabajo diario con agentes, planificar → ejecutar → verificar → documentar |
| v0.11.0 | Git y GitHub | `docs/10-git-and-github/` | Flujo Git con GitHub CLI, ramas, PRs, revisiones con agentes |
| v0.12.0 | Testing y calidad | `docs/11-testing-and-quality/` | Estrategia de pruebas en Java/Spring Boot, revisión de código con IA |
| v0.13.0 | Seguridad | `docs/12-security/` | Secretos, permisos de OpenCode, supply chain, revisiones de seguridad |
| v0.14.0 | CI/CD y despliegue | `docs/13-cicd-and-deployment/` | Pipelines, GitHub Actions, despliegue de DevFlow |

### Fases de la aplicación DevFlow (⚪ Pendiente)

| Fase | Tema |
| --- | --- |
| v1.0.0 | Diseño de DevFlow (requisitos, ADR iniciales, arquitectura) |
| v1.x.x | Implementación iterativa aplicando los conocimientos de cada fase de la guía |
| v2.0.0 | DevFlow completo: testing, CI/CD y despliegue documentados |

---

## Reglas de avance

1. **No saltarse fases**: cada fase se apoya en la anterior.
2. **Nada de inventar**: antes de documentar una funcionalidad, verificarla en la documentación oficial o en el entorno.
3. **Registrar todo** en `CHANGELOG.md` al cerrar cada fase.
4. **Actualizar este ROADMAP** (estados y fechas) en cada cierre de fase.
5. Una fase no se marca ✅ sin su verificación final.
