# CHANGELOG.md

> Historial de cambios de este proyecto.
> Formato basado en [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) y versionado según [Semantic Versioning](https://semver.org/lang/es/).

Las versiones de este archivo corresponden a las **fases del proyecto** descritas en [`ROADMAP.md`](ROADMAP.md),
no a versiones de OpenCode.

---

## [Unreleased]

### Added

### Changed

- `README.md`: la sección 7 pasa de «Cómo usar esta guía» a «Cómo empezar» y se convierte en puerta
  de entrada: requisitos separados entre **consultar la guía** (sin instalar nada) y **practicar con
  OpenCode** (Git y OpenCode Desktop como obligatorios; GitHub CLI, el CLI en `PATH` y Java/Spring
  como opcionales), comando `git clone` con la URL pública real del repositorio (decisión explícita
  del desarrollador: es información pública y el comando debe ser copiable), y enlaces al detalle en
  `windows-11-setup.md` sin duplicar su contenido. Las secciones 1-6 y 8-9 y sus anclas quedan intactas.

### Fixed

---

## [0.1.0] — 2026-12-16

Fase **Foundation v0.1.0**: estructura documental inicial y archivos fundamentales.

### Added

- `README.md` con misión, contexto del desarrollador, leyenda de estados, árbol del repositorio e índice.
- `AGENTS.md` con las reglas obligatorias para los agentes de IA (lectura previa, investigación, planificación,
  alcance, decisiones, verificación, documentación, no invención de resultados y aprobación para operaciones sensibles).
- `ROADMAP.md` con las fases del proyecto (Foundation → documentación temática → DevFlow).
- `CHANGELOG.md` (este archivo).
- `CONTRIBUTING.md` con las reglas de calidad y el flujo de verificación.
- `LICENSE` con el texto oficial de la Licencia MIT.
  - ⚠️ Los marcadores `<YEAR>` y `<COPYRIGHT HOLDER>` se mantienen **pendientes** de confirmación.
- Índice maestro `docs/README.md` y carpetas de las 14 secciones temáticas:
  `00-introduction`, `01-environment-setup`, `02-opencode-fundamentals`, `03-models-and-providers`,
  `04-agents-and-subagents`, `05-skills`, `06-custom-commands`, `07-tools-and-permissions`, `08-mcp`,
  `09-professional-workflows`, `10-git-and-github`, `11-testing-and-quality`, `12-security`,
  `13-cicd-and-deployment`.
- `docs/01-environment-setup/windows-11-setup.md` con la experiencia real verificada en Windows 11:
  instalación de OpenCode Desktop, apertura de carpetas, Git, GitHub CLI, autenticación, creación del repositorio,
  configuración de `origin`, diferencia entre el directorio de trabajo de OpenCode y el de sus herramientas,
  uso de `workdir` y `git -C`, diagnóstico del código de salida 1 y verificación de un repositorio Git.
- Estructura OpenCode preparada (vacía): `.opencode/agents/`, `.opencode/skills/`, `.opencode/commands/`
  con `.opencode/README.md` que explica su finalidad.
- `architecture/README.md` y `architecture/decisions/README.md` con la explicación de los ADR
  (Architecture Decision Records) y la convención que se seguirá.
- `.gitignore` para excluir solo artefactos locales, temporales y configuraciones con posibles
  secretos (variables de entorno, claves, cachés de IDE y dependencias generadas), sin excluir
  documentación ni ajustes de editor pensados para compartir.
- `.gitattributes` con una única regla global de finales de línea (`* text=auto eol=lf`),
  entrega en CRLF de los scripts de Windows y marcado `binary` de imágenes, documentos,
  archivadores, ejecutables, fuentes y audio/vídeo.
- Secciones 13 a 15 de `AGENTS.md`: verificación de la raíz del repositorio y de la identidad del
  proyecto antes de trabajar, prohibición de trabajar en otros proyectos o de crear duplicados,
  lista de operaciones Git que exigen autorización, y bloque de entorno local separado de las reglas.

### Changed

- `AGENTS.md`: las secciones 1 a 12 se mantienen intactas; la 13 a 15 se reescriben para separar
  las **reglas generales** del repositorio de los **datos del entorno** del desarrollador.
- `AGENTS.md`: corrección documental para uso público — se retiran rutas absolutas, carpetas
  personales, identificador del remoto y nombres de proyectos ajenos de la máquina, conservando
  íntegras las reglas que impiden trabajar en el proyecto equivocado o crear duplicados.
- `.gitignore`: se acotan patrones demasiado amplios que podían excluir configuración compartible
  o documentos (`.vscode/`, `*.code-workspace`, `env/`, `vendor/`, `bower_components/`, `*.local*`)
  y se eliminan líneas redundantes ya cubiertas por `*.log`.
- `.gitattributes`: se eliminan 30 declaraciones `eol=lf` redundantes con la regla global y se
  unifica el marcado de binarios.

### Notes

- **No** se ha creado código de aplicación ni se ha implementado DevFlow.
- **No** se han creado agentes, skills ni comandos personalizados.
- **No** se han instalado dependencias ni modificado la configuración global de OpenCode.
- **No** se han realizado commits ni push: los cambios existen solo en el sistema de archivos.
- El texto de la licencia MIT procede de la fuente oficial <https://opensource.org/licenses/MIT>.

---

## Guía de formato

Para cada fase futura, añadir una sección nueva así:

```markdown
## [0.2.0] — AAAA-MM-DD

### Added
- ...

### Changed
- ...

### Fixed
- ...
```

- `Added` → funcionalidades o documentos nuevos.
- `Changed` → cambios en lo ya existente.
- `Fixed` → correcciones.
- Mantener siempre visible lo que queda **pendiente o no probado**.
