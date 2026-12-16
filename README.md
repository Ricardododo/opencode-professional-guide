# OpenCode Professional Guide

> Guía de referencia en español para desarrollar software profesionalmente con **OpenCode Desktop** y agentes de IA.
> Todo lo que se documenta aquí se construye de forma progresiva, verificable y reproducible.

| Campo | Valor |
| --- | --- |
| **Fase actual** | Foundation v0.1.0 |
| **Fecha de la fase** | 2026-12-16 |
| **Estado** | Estructura documental inicial creada |
| **Licencia** | MIT (titular y año **pendientes**: ver [Licencia](#8-licencia)) |
| **Idioma de la documentación** | Español |
| **Nombres de archivos y carpetas** | Inglés (kebab-case) |

---

## 1. Misión

Este repositorio tiene dos objetivos:

1. **Documentar cómo utilizar OpenCode profesionalmente**: entorno, modelos y proveedores, agentes y subagentes, skills, comandos, tools y permisos, MCP, workflows, Git, testing, seguridad y CI/CD.
2. **Construir una aplicación real llamada DevFlow**, aplicando todos los conocimientos adquiridos en la guía.

La guía y la aplicación avanzan por fases. Cada fase solo declara como *verificado* lo que realmente se ha comprobado.

## 2. Contexto del desarrollador

| Componente | Valor observado | Estado de verificación |
| --- | --- | --- |
| Sistema operativo | Windows 11 (build 26100, deducido de la versión de PowerShell) | ✅ Verificado con salida capturada |
| Shell predeterminado | Windows PowerShell 5.1.26100.10248 | ✅ Verificado con salida capturada |
| OpenCode Desktop | Entradas «OpenCode 2.3.2» y «OpenCode 1.2.27» en el registro de desinstalación de Windows | ✅ Verificado con salida capturada (versión exacta en uso: pendiente de confirmar) |
| OpenCode CLI (`opencode`) | No disponible en `PATH` | ✅ Verificado con salida capturada |
| Git | `2.52.0.windows.1` | ✅ Verificado con salida capturada |
| GitHub CLI | `2.89.0` (2026-03-26) | ✅ Verificado con salida capturada |
| Autenticación de GitHub | Cuenta `<USUARIO>`, protocolo HTTPS, permisos `gist`, `read:org`, `repo` (token oculto por GitHub CLI) | ✅ Verificado con salida capturada |
| Lenguaje y framework objetivo | Java y Spring Boot | Contexto declarado por el desarrollador |
| Proveedores gratuitos disponibles | `opencode/mimo-v2.6-flash-free`, modelos DeepSeek (`deepseek-v4.1-flash-free`, `deepseek-v4.1-flash-fast`, `deepseek-v4-pro`), modelos Nemotron (`nemotron-3.5-super-vl-free`, `nemotron-3.5-lightning-free`) | ✅ Verificado con la herramienta de modelos de OpenCode |

> Los detalles del entorno, incluidas las salidas reales de los comandos, están en
> [docs/01-environment-setup/windows-11-setup.md](docs/01-environment-setup/windows-11-setup.md).

## 3. Leyenda de estados de verificación

Esta leyenda se usa de forma consistente en todos los documentos:

| Estado | Significado |
| --- | --- |
| ✅ **Verificado con salida capturada** | Comprobado en la sesión de Foundation v0.1.0 (2026-12-16) con la salida real registrada en la documentación. |
| ✅ **Verificado por el desarrollador** | Comprobado en sesiones previas por el desarrollador; la salida exacta no está archivada en este repositorio. |
| ⬜ **No probado** | Procedimiento documentado como referencia, pero **sin comprobación real**. Tratar siempre como pendiente. |
| ⚠️ **Limitación conocida** | Falta información que no está disponible; se documenta en lugar de inventar datos. |

**Regla de oro:** una funcionalidad jamás se declara probada si no existe una comprobación real que lo respalde.

## 4. Estructura del repositorio

```text
opencode-professional-guide/
├── README.md                  # Este archivo: misión, contexto, índice
├── AGENTS.md                  # Reglas obligatorias para los agentes que trabajen aquí
├── ROADMAP.md                 # Fases del proyecto (Foundation v0.1.0 → DevFlow)
├── CHANGELOG.md               # Historial de cambios (formato Keep a Changelog)
├── CONTRIBUTING.md            # Reglas de calidad y de contribución
├── LICENSE                    # Licencia MIT (titular y año pendientes)
├── .gitignore                 # Qué NO se versiona (temporales, secretos, compilación)
├── .gitattributes             # Finales de línea (LF) y marcado de binarios
├── docs/
│   ├── README.md              # Índice maestro de la documentación
│   ├── 00-introduction/       # Introducción al proyecto
│   ├── 01-environment-setup/  # Instalación y configuración de Windows 11
│   │   └── windows-11-setup.md
│   ├── 02-opencode-fundamentals/
│   ├── 03-models-and-providers/
│   ├── 04-agents-and-subagents/
│   ├── 05-skills/
│   ├── 06-custom-commands/
│   ├── 07-tools-and-permissions/
│   ├── 08-mcp/
│   ├── 09-professional-workflows/
│   ├── 10-git-and-github/
│   ├── 11-testing-and-quality/
│   ├── 12-security/
│   └── 13-cicd-and-deployment/
├── architecture/
│   ├── README.md              # Qué es la documentación de arquitectura
│   └── decisions/
│       └── README.md          # Qué son los ADR y cómo se registrarán
└── .opencode/
    ├── README.md              # Estructura reservada para la fase de agentes/skills/comandos
    ├── agents/                # Vacío a propósito (fase futura)
    ├── skills/                # Vacío a propósito (fase futura)
    └── commands/              # Vacío a propósito (fase futura)
```

## 5. Índice de documentación

| Documento | Contenido | Estado |
| --- | --- | --- |
| [AGENTS.md](AGENTS.md) | Reglas de trabajo para los agentes de IA | ✅ Creado |
| [ROADMAP.md](ROADMAP.md) | Fases del proyecto y estado de cada una | ✅ Creado |
| [CHANGELOG.md](CHANGELOG.md) | Historial de cambios | ✅ Creado |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Reglas de calidad y contribución | ✅ Creado |
| [LICENSE](LICENSE) | Licencia MIT | ✅ Creado (titular/año pendientes) |
| [.gitignore](.gitignore) | Reglas de exclusión: temporales, secretos y salidas de compilación | ✅ Creado |
| [.gitattributes](.gitattributes) | Política de finales de línea y marcado de binarios | ✅ Creado |
| [docs/README.md](docs/README.md) | Índice maestro de la guía | ✅ Creado |
| [docs/00-introduction/](docs/00-introduction/README.md) | Introducción al proyecto | ✅ Índice creado · contenido pendiente |
| [docs/01-environment-setup/](docs/01-environment-setup/README.md) | Instalación y configuración de Windows 11, con [windows-11-setup.md](docs/01-environment-setup/windows-11-setup.md) | ✅ Documento principal creado |
| [docs/02-opencode-fundamentals/](docs/02-opencode-fundamentals/README.md) | Fundamentos de OpenCode | ⬜ Pendiente |
| [docs/03-models-and-providers/](docs/03-models-and-providers/README.md) | Modelos y proveedores | ⬜ Pendiente |
| [docs/04-agents-and-subagents/](docs/04-agents-and-subagents/README.md) | Agentes y subagentes | ⬜ Pendiente |
| [docs/05-skills/](docs/05-skills/README.md) | Skills | ⬜ Pendiente |
| [docs/06-custom-commands/](docs/06-custom-commands/README.md) | Comandos personalizados | ⬜ Pendiente |
| [docs/07-tools-and-permissions/](docs/07-tools-and-permissions/README.md) | Tools y permisos | ⬜ Pendiente |
| [docs/08-mcp/](docs/08-mcp/README.md) | MCP (Model Context Protocol) | ⬜ Pendiente |
| [docs/09-professional-workflows/](docs/09-professional-workflows/README.md) | Workflows profesionales | ⬜ Pendiente |
| [docs/10-git-and-github/](docs/10-git-and-github/README.md) | Git y GitHub | ⬜ Pendiente |
| [docs/11-testing-and-quality/](docs/11-testing-and-quality/README.md) | Testing y calidad | ⬜ Pendiente |
| [docs/12-security/](docs/12-security/README.md) | Seguridad | ⬜ Pendiente |
| [docs/13-cicd-and-deployment/](docs/13-cicd-and-deployment/README.md) | CI/CD y despliegue | ⬜ Pendiente |
| [architecture/decisions/README.md](architecture/decisions/README.md) | Registros de decisiones de arquitectura (ADR) | ✅ Explicación creada · ADRs pendientes |
| [.opencode/README.md](.opencode/README.md) | Estructura reservada para agentes, skills y comandos | ✅ Creado (contenido vacío a propósito) |

## 6. Reglas de calidad

Resumen (el detalle está en [CONTRIBUTING.md](CONTRIBUTING.md)):

1. Documentación en **español**; nombres de archivos y carpetas en **inglés**.
2. Markdown bien estructurado: encabezados jerárquicos, tablas, bloques de código con lenguaje.
3. Ejemplos **reales y reproducibles**, con comandos copiables.
4. **No inventar funcionalidades de OpenCode**: todo rasgo funcional debe enlazarse a su fuente oficial.
5. Diferenciar siempre **características nativas** de **configuraciones personalizadas**.
6. Incluir enlaces a documentación oficial.
7. **No afirmar que una funcionalidad ha sido probada si no lo ha sido** (usar la leyenda de la sección 3).
8. Mantener la documentación actualizable: fase, fecha y estado al inicio de cada documento.
9. **Nunca** incluir credenciales, tokens ni secretos.

## 7. Cómo empezar

### 7.1 Requisitos previos

**Solo para consultar la documentación:** no necesitas instalar nada. La guía es Markdown
y se puede leer en cualquier navegador o editor.

**Para seguir los ejercicios prácticos con OpenCode:**

| Herramienta | Para qué | Clave | Detalle |
| --- | --- | --- | --- |
| Git | Clonar y gestionar el repositorio | **Obligatoria** | [`windows-11-setup.md`](docs/01-environment-setup/windows-11-setup.md) §1.1 |
| OpenCode Desktop | Ejercicios con un agente de IA | **Obligatoria para practicar** | [`windows-11-setup.md`](docs/01-environment-setup/windows-11-setup.md) §2.2 |
| GitHub CLI (`gh`) | Ejercicios de la fase v0.11 (Git y GitHub) | Opcional (según fase) | [`ROADMAP.md`](ROADMAP.md) |
| CLI de OpenCode en `PATH` | Uso por consola | Opcional · ⬜ no disponible hoy | [`windows-11-setup.md`](docs/01-environment-setup/windows-11-setup.md) §2.4 |
| Java y Spring Boot | Ejercicios de DevFlow (fases v1.x) | Opcional, futura | [`ROADMAP.md`](ROADMAP.md) |

### 7.2 Primeros pasos

1. Clona el repositorio (⬜ *no probado*: no hay salida archivada de este comando):

   ```powershell
   git clone https://github.com/Ricardododo/opencode-professional-guide.git
   cd opencode-professional-guide
   ```

2. Abre la carpeta en OpenCode Desktop (detalle en [`windows-11-setup.md`](docs/01-environment-setup/windows-11-setup.md) §3).
3. Lee en orden este [README](README.md), luego [AGENTS.md](AGENTS.md) y [ROADMAP.md](ROADMAP.md), y comprueba el estado real en [CHANGELOG.md](CHANGELOG.md).
4. Avanza por los documentos de `docs/` en orden numérico y aplica cada concepto en los ejercicios prácticos de la guía y, cuando corresponda, en DevFlow.
5. Cuando trabajes con un agente de IA, comprueba que el agente ha recibido y sigue las instrucciones de [AGENTS.md](AGENTS.md).

### 7.3 Detalle del entorno

> Las versiones exactas, los comandos con sus salidas reales y las limitaciones conocidas están en
> [docs/01-environment-setup/windows-11-setup.md](docs/01-environment-setup/windows-11-setup.md).
> Esta sección solo sirve de puerta de entrada: no duplica ese contenido.

## 8. Licencia

Este proyecto se distribuye bajo la **Licencia MIT**, cuyo texto oficial se encuentra en [LICENSE](LICENSE).

> ⚠️ **Pendiente:** el texto oficial de la MIT utiliza los marcadores `<YEAR>` y `<COPYRIGHT HOLDER>`.
> El año y el titular de los derechos **se dejarán en esos marcadores hasta que el titular real confirme sus datos**.
> No se ha inventado información de titularidad. Fuente oficial: <https://opensource.org/licenses/MIT>.

## 9. Referencias oficiales

| Tema | Enlace oficial |
| --- | --- |
| Documentación de OpenCode | <https://opencode.ai/docs/> |
| Agentes | <https://opencode.ai/docs/agents/> |
| Skills | <https://opencode.ai/docs/skills/> |
| Comandos | <https://opencode.ai/docs/commands/> |
| Herramientas (tools) | <https://opencode.ai/docs/tools/> |
| Permisos | <https://opencode.ai/docs/permissions/> |
| Proveedores | <https://opencode.ai/docs/providers/> |
| Modelos | <https://opencode.ai/docs/models/> |
| MCP | <https://opencode.ai/docs/mcp-servers/> |
| Configuración | <https://opencode.ai/docs/config/> |
| Instrucciones del proyecto | <https://opencode.ai/docs/instructions/> |
| Solución de problemas | <https://opencode.ai/docs/troubleshooting/> |
| Git | <https://git-scm.com/doc> |
| GitHub CLI | <https://cli.github.com/manual/> |
| Documentación de GitHub (CLI) | <https://docs.github.com/en/github-cli> |
