# docs/ — Índice maestro de la guía

> Aquí vive todo el contenido de la guía `opencode-professional-guide`.
> Ordena tu lectura por el número de cada carpeta.

| | |
| --- | --- |
| **Fase actual** | Foundation v0.1.0 |
| **Fecha** | 2026-12-16 |
| **Estado** | Estructura creada · contenido temático pendiente |

---

## Secciones

| # | Carpeta | Tema | Documentos | Estado |
| --- | --- | --- | --- | --- |
| 00 | [`00-introduction/`](00-introduction/README.md) | Introducción al proyecto | `README.md` | ✅ Índice · contenido pendiente |
| 01 | [`01-environment-setup/`](01-environment-setup/README.md) | Instalación y configuración de Windows 11 | `README.md` · [`windows-11-setup.md`](01-environment-setup/windows-11-setup.md) | ✅ Documento principal creado |
| 02 | [`02-opencode-fundamentals/`](02-opencode-fundamentals/README.md) | Fundamentos de OpenCode | `README.md` | ⬜ Pendiente |
| 03 | [`03-models-and-providers/`](03-models-and-providers/README.md) | Modelos y proveedores | `README.md` | ⬜ Pendiente |
| 04 | [`04-agents-and-subagents/`](04-agents-and-subagents/README.md) | Agentes y subagentes | `README.md` | ⬜ Pendiente |
| 05 | [`05-skills/`](05-skills/README.md) | Skills | `README.md` | ⬜ Pendiente |
| 06 | [`06-custom-commands/`](06-custom-commands/README.md) | Comandos personalizados | `README.md` | ⬜ Pendiente |
| 07 | [`07-tools-and-permissions/`](07-tools-and-permissions/README.md) | Tools y permisos | `README.md` | ⬜ Pendiente |
| 08 | [`08-mcp/`](08-mcp/README.md) | MCP (Model Context Protocol) | `README.md` | ⬜ Pendiente |
| 09 | [`09-professional-workflows/`](09-professional-workflows/README.md) | Workflows profesionales | `README.md` | ⬜ Pendiente |
| 10 | [`10-git-and-github/`](10-git-and-github/README.md) | Git y GitHub | `README.md` | ⬜ Pendiente |
| 11 | [`11-testing-and-quality/`](11-testing-and-quality/README.md) | Testing y calidad | `README.md` | ⬜ Pendiente |
| 12 | [`12-security/`](12-security/README.md) | Seguridad | `README.md` | ⬜ Pendiente |
| 13 | [`13-cicd-and-deployment/`](13-cicd-and-deployment/README.md) | CI/CD y despliegue | `README.md` | ⬜ Pendiente |

## Fuera de `docs/`

| Documento | Tema |
| --- | --- |
| [`../README.md`](../README.md) | Misión, contexto, estructura e índice general |
| [`../AGENTS.md`](../AGENTS.md) | Reglas para los agentes de IA |
| [`../ROADMAP.md`](../ROADMAP.md) | Fases del proyecto |
| [`../CHANGELOG.md`](../CHANGELOG.md) | Historial de cambios |
| [`../CONTRIBUTING.md`](../CONTRIBUTING.md) | Reglas de calidad y contribución |
| [`../LICENSE`](../LICENSE) | Licencia MIT (titular y año pendientes) |
| [`../.gitignore`](../.gitignore) | Qué no se versiona: temporales, secretos y compilación |
| [`../.gitattributes`](../.gitattributes) | Finales de línea y marcado de binarios |
| [`../architecture/README.md`](../architecture/README.md) | Qué es la documentación de arquitectura |
| [`../architecture/decisions/README.md`](../architecture/decisions/README.md) | Decisiones de arquitectura (ADR) |
| [`../.opencode/README.md`](../.opencode/README.md) | Estructura reservada de OpenCode |

## Cómo usar este índice

1. Empieza por la sección **00** y avanza en orden.
2. La sección **01** ya tiene contenido real: es la referencia del entorno de desarrollo.
3. Cada carpeta tiene su propio `README.md` con el propósito, el contenido previsto y su estado.
4. Antes de dar por bueno un tema, comprueba su estado en la tabla anterior y en [`../CHANGELOG.md`](../CHANGELOG.md).

## Comprobación de enlaces

Los enlaces internos de esta guía se verifican ejecutando, desde la raíz del repositorio:

```powershell
Get-ChildItem -Recurse -Filter *.md |
  Select-String -Pattern '\]\(([^)#]+)(#[^)]*)?\)' |
  ForEach-Object { $_.Matches } |
  ForEach-Object { $_.Groups[1].Value } |
  Where-Object { $_ -notmatch '^(https?|mailto):' } |
  Sort-Object -Unique
```

La salida debe contener solo rutas relativas que **existan** en el repositorio.
El detalle de esta comprobación y su resultado en Foundation v0.1.0 se registran en la
[verificación final de la fase](../README.md#5-índice-de-documentación).
