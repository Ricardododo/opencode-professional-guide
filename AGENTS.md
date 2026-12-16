# AGENTS.md — Reglas para agentes de IA

> Este archivo es **obligatorio** para cualquier agente (humano o IA) que trabaje en este repositorio.
> Los agentes deben leerlo **antes de ejecutar cualquier tarea**.

Proyecto: `opencode-professional-guide` · Fase actual: **Foundation v0.1.0** (2026-12-16)

---

## 1. Leer las instrucciones del proyecto antes de trabajar

Antes de tocar un solo archivo, el agente debe leer en este orden:

1. [`README.md`](README.md) — misión, contexto, estructura y reglas de calidad.
2. Este archivo [`AGENTS.md`](AGENTS.md) — reglas de trabajo.
3. [`ROADMAP.md`](ROADMAP.md) — en qué fase está el proyecto y qué la fase exige.
4. [`CHANGELOG.md`](CHANGELOG.md) — qué ya se ha hecho.
5. [`CONTRIBUTING.md`](CONTRIBUTING.md) — estándares de formato y calidad.
6. El documento específico de la tarea (por ejemplo `docs/01-environment-setup/windows-11-setup.md`).

Si la tarea corresponde a una fase futura que aún no tiene contenido, el agente debe **detenerse y comunicarlo**, no improvisar.

## 2. Investigar antes de implementar

- Consultar la [documentación oficial de OpenCode](https://opencode.ai/docs/) antes de afirmar cualquier cosa sobre sus funcionalidades.
- Buscar en el repositorio si el tema ya fue tratado (evitar duplicados y contradicciones).
- Verificar el estado real del entorno con comandos cuando la tarea dependa del entorno.
- Distinguir explícitamente entre:
  - **característica nativa** de OpenCode (documentada oficialmente), y
  - **configuración personalizada** propia del proyecto.
- Si la información no existe o no es verificable, **documentar la limitación en lugar de inventar datos**.

## 3. Planificar las tareas complejas

- Tareas con más de tres pasos o con impacto en varios archivos: **planificar primero**, en pasos concretos y comprobables.
- Presentar el plan al usuario antes de ejecutarlo cuando la tarea modifique la estructura del repositorio.
- Dividir el trabajo en unidades pequeñas y verificables por separado.
- No mezclar tareas de fases distintas en una sola ejecución.

## 4. No modificar archivos fuera del alcance

- Trabajar **solo** en los archivos necesarios para la tarea.
- No borrar, renombrar ni sobrescribir archivos existentes sin autorización explícita.
- No tocar proyectos ajenos que compartan la máquina (por ejemplo, cualquier otro repositorio local no relacionado con esta guía).
- No crear código de aplicación en las fases de documentación.
- No instalar dependencias ni modificar configuraciones fuera del repositorio.

## 5. Explicar decisiones técnicas

- Justificar cada decisión relevante: qué alternativas había, por qué se eligió esta y qué implicaciones tiene.
- Registrar las decisiones con impacto arquitectónico como ADR en [`architecture/decisions/`](architecture/decisions/README.md).
- Si se desvía de lo planificado, comunicarlo antes de continuar.

## 6. Ejecutar verificaciones

- Al final de cada tarea, ejecutar las comprobaciones pertinentes y **mostrar la salida real**:
  - existencia de los archivos creados,
  - enlaces internos del Markdown,
  - ausencia de credenciales o secretos,
  - coherencia de los índices y tablas de contenido.
- En Windows (PowerShell 5.1), leer `$LASTEXITCODE` inmediatamente después de un comando nativo para obtener su código real (ver [diagnóstico de códigos de salida](docs/01-environment-setup/windows-11-setup.md#11-diagnóstico-del-código-de-salida-1)).

## 7. Documentar cambios

- Registrar cada cambio en [`CHANGELOG.md`](CHANGELOG.md), en la sección `[Unreleased]`, siguiendo Keep a Changelog.
- Mantener actualizados: índice (`README.md`, `docs/README.md`), fecha de la fase y estado de verificación.
- Indicar en el propio documento qué quedó verificado y qué sigue pendiente.

## 8. No inventar resultados de tests

- **Prohibido** afirmar que una prueba, verificación o funcionalidad «funciona» sin haberla ejecutado.
- Usar la leyenda de estados de [`README.md`](README.md#3-leyenda-de-estados-de-verificación):
  - ✅ Verificado con salida capturada
  - ✅ Verificado por el desarrollador
  - ⬜ No probado
  - ⚠️ Limitación conocida
- Si no se pudo ejecutar una comprobación, decirlo explícitamente y registrar la causa.

## 9. Solicitar aprobación humana para operaciones sensibles

El agente debe **pausar y pedir permiso** antes de:

| Operación | Motivo |
| --- | --- |
| `git commit`, `git push`, `git tag` | Historial compartido del repositorio |
| Crear, eliminar o modificar repositorios remotos | Impacto externo e irreversible |
| Eliminar o renombrar archivos/carpetas | Pérdida de trabajo |
| Instalar dependencias o software en la máquina | Cambio fuera del repositorio |
| Modificar la configuración global de OpenCode (`~/.config/opencode/`, ajustes del escritorio) | Afecta a todos los proyectos |
| Manejar credenciales, tokens o secretos | Riesgo de filtración |
| Cambiar configuración de permisos de OpenCode | Puede ampliar o reducir accesos no de forma reversible |
| Ejecutar comandos destructivos (`Remove-Item -Recurse`, `git reset --hard`, `git clean`, etc.) | Destrucción de datos |

Las operaciones de **solo lectura** (leer archivos, listar directorios, comprobar versiones) no requieren aprobación.

## 10. Restricciones de Foundation v0.1.0

Mientras la fase sea Foundation v0.1.0, está **prohibido**:

1. Implementar la aplicación DevFlow o cualquier código de aplicación.
2. Crear agentes, skills o comandos personalizados (solo se han preparado los directorios).
3. Instalar dependencias.
4. Modificar la configuración global de OpenCode.
5. Realizar commits o push.
6. Eliminar archivos existentes.

## 11. Definición de hecho (Definition of Done)

Una tarea se considera terminada cuando:

- [ ] Los archivos creados/modificados están en las rutas previstas.
- [ ] La documentación está en español y los nombres de archivo en inglés.
- [ ] Los enlaces internos del Markdown se han comprobado y funcionan.
- [ ] No hay credenciales, tokens ni secretos en el contenido.
- [ ] Las afirmaciones sobre funcionalidades enlazan a fuentes oficiales o marcan su estado real.
- [ ] `CHANGELOG.md` refleja el cambio.
- [ ] Se ha entregado un resumen: qué se hizo, qué se verificó con qué salida, qué queda pendiente.

## 12. Formato de trabajo recomendado

1. **Resumen** de la tarea en una frase.
2. **Plan** (si es compleja) en pasos numerados.
3. **Ejecución** por pasos, con comandos visibles.
4. **Verificación** con salida real.
5. **Resumen de cambios** al final: archivos creados, propósito de cada uno, comprobaciones ejecutadas y limitaciones.

---

## 13. Verificación de la raíz del repositorio antes de empezar (regla general)

Aplica a **cualquier** tarea, en cualquier máquina y en cualquier sistema operativo.

1. **Determinar la raíz con un comando, nunca por inferencia.** No deducir la ruta por el nombre
   de la carpeta, por el título de la sesión ni por el mensaje del usuario.
2. **Confirmar que la raíz Git y el directorio de trabajo coinciden.** Comparar la salida de
   `git rev-parse --show-toplevel` con el directorio actual (resolviendo rutas, barra final y
   mayúsculas/minúsculas).
3. **Confirmar la identidad del proyecto:** el repositorio debe ser `opencode-professional-guide`.
   Si el nombre, el remoto o la raíz no corresponden, **no es este proyecto**.
4. **Repetir la comprobación** después de cada cambio de directorio, cada `worktree` y antes de
   cada operación de escritura.
5. **Si la ruta no corresponde al repositorio esperado → detenerse y avisar.** No continuar, no
   «arreglar» la ruta, no crear la carpeta que falte y no tocar archivos a ciegas.

La comprobación concreta de este entorno y sus notas están en la
[sección 15](#15-entorno-local-de-desarrollo-datos-no-reglas-del-repositorio);
esa sección describe el entorno, esta sección describe la regla.
La ruta canónica **no** se escribe en el repositorio: se obtiene en cada sesión con el comando.

## 14. Alcance, duplicados y operaciones Git (regla general)

### 14.1 Alcance

- Trabajar **solo** en los archivos que la tarea autoriza.
- **No trabajar en otros proyectos de la máquina** cuando la tarea corresponda a
  este repositorio (ver también la [sección 4](#4-no-modificar-archivos-fuera-del-alcance)).
- Si la tarea detecta que exige modificar archivos **fuera** de los autorizados → **detenerse y
  consultar antes** de hacerlo.
- Al terminar, declarar exactamente qué archivos se han creado o modificado.

### 14.2 Prohibido crear proyectos duplicados

- **No crear carpetas, proyectos, clones, worktrees ni copias duplicadas sin autorización expresa.**
- Antes de `git init`, `gh repo create`, clonar o crear una carpeta con el nombre del proyecto,
  **buscar primero** si ya existe una copia en los directorios habituales del sistema
  (carpeta del usuario, carpetas de código y descargas).
- Si ya existe una copia, **no se crea otra**: se detiene y se pregunta cuál es la canónica.
- Las copias de respaldo viven **fuera** del repositorio y son de **solo lectura**: nunca se editan
  desde ahí ni se escriben en ellas. Se validan comparando **SHA-256** archivo a archivo
  (0 diferencias, 0 archivos solo-repo, 0 archivos solo-copia).

### 14.3 Operaciones Git sensibles

No ejecutar ninguna de estas operaciones sin **autorización expresa** en la misma sesión:
`git add`, `commit`, `push`, `pull`, `fetch`, `reset`, `clean`, `checkout`, `switch`, `stash`,
`merge`, `rebase`, `tag`, `gc`, `remote add`, `remote set-url`, y cualquier comando destructivo.
La [sección 9](#9-solicitar-aprobación-humana-para-operaciones-sensibles) sigue siendo la tabla
de referencia; esta lista la amplía. Las operaciones de **solo lectura** no requieren aprobación.

## 15. Entorno local de desarrollo (datos, no reglas del repositorio)

> ⚠️ Esta sección describe un **entorno concreto**, no una regla. Si cambia la máquina, el usuario
> o el sistema operativo, se actualiza **solo** este bloque; las secciones 13 y 14 **no cambian**.
>
> **Este repositorio es público:** aquí **no** se anotan rutas absolutas, nombres de usuario,
> carpetas personales, URLs de remoto con identificadores ni credenciales. Esa información se
> mantiene fuera del control de versiones.

| Dato | Valor |
| --- | --- |
| Identidad del repositorio | `opencode-professional-guide` (verificada con `git rev-parse --show-toplevel`) |
| Sistema operativo del desarrollador | Windows 11 · PowerShell 5.1 · `git version 2.52.0.windows.1` |
| Dónde obtener la ruta canónica | Se deriva en cada sesión con el comando de abajo; nunca se guarda en el repositorio |

Comprobación de pre vuelo (no contiene rutas personales):

```powershell
$raiz = git rev-parse --show-toplevel
if ((Get-Item $raiz).Name -ieq 'opencode-professional-guide') { 'REPOSITORIO OK' }
else { 'REPOSITORIO INCORRECTO: detenerse y avisar' }
```

Notas propias de este entorno:

- Leer `$LASTEXITCODE` justo después de cada comando nativo (ver
  [`docs/01-environment-setup/windows-11-setup.md`](docs/01-environment-setup/windows-11-setup.md)).
- PowerShell 5.1 muestra caracteres corruptos en la consola con archivos UTF-8 sin BOM: es un problema
  de **visualización**, no del archivo; verificar el contenido con `-Encoding UTF8` o un editor.
- La existencia de una copia de respaldo en el sistema **no** autoriza a trabajar en ella:
  se compara con SHA-256 y se deja intacta (ver [sección 14.2](#142-prohibido-crear-proyectos-duplicados)).
