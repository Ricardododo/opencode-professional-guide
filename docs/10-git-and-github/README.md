# 10 — Git y GitHub

| | |
| --- | --- |
| **Tema** | Git y GitHub |
| **Estado** | ⬜ Pendiente (verificación inicial del entorno en la sección 01) |
| **Fase prevista** | v0.11.0 (ver [`ROADMAP.md`](../../ROADMAP.md)) |

## Propósito

Documentar el flujo de control de versiones con Git y GitHub CLI tal como se usa en este entorno
(Windows 11), y cómo integrarlo con el trabajo asistido por agentes.

## Contenido previsto

- [ ] Estado del entorno: versiones de `git` y `gh`, autenticación.
- [ ] Flujo de repositorio: crear, clonar, `origin`, ramas, commits, push.
- [ ] GitHub CLI para repositorios, *issues* y *pull requests*.
- [ ] Revisiones de código con agentes sobre *diffs* reales.
- [ ] Buenas prácticas de commit y sincronización con `CHANGELOG.md`.
- [ ] Trabajo con varios directorios: `git -C` y *worktrees* (sin salir del flujo).

## Estado de las comprobaciones realizadas

| Comprobación | Estado | Dónde |
| --- | --- | --- |
| Versión de Git | ✅ Verificado con salida capturada | [`01-environment-setup/windows-11-setup.md`](../01-environment-setup/windows-11-setup.md) |
| Versión de GitHub CLI y autenticación | ✅ Verificado con salida capturada | ídem |
| Verificación de un repositorio Git (caso negativo) | ✅ Verificado con salida capturada | ídem |
| Creación de repositorio y configuración de `origin` | ✅ Verificado por el desarrollador (salida no archivada) | ídem |
| Commits, push, ramas y PRs | ⬜ No probado | Pendiente |

## Referencias oficiales

- Git: <https://git-scm.com/doc>
- GitHub CLI: <https://cli.github.com/manual/>
- Documentación de GitHub (CLI): <https://docs.github.com/en/github-cli>
