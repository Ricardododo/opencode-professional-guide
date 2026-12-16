# Windows 11 — registro real de configuración del entorno

| | |
| --- | --- |
| **Fase** | Foundation v0.1.0 |
| **Fecha de verificación** | 2026-12-16 |
| **Sistema** | Windows 11 |
| **Shell** | Windows PowerShell 5.1.26100.10248 |
| **Alcance** | Solo procedimientos ejecutados o confirmados; el resto aparece como *No probado* |
| **Estado general** | ✅ Verificado con salida capturada (parcial) · ⬜ procedimientos no probados marcados |

---

## 0. Cómo leer este documento

| Estado | Significado |
| --- | --- |
| ✅ **Verificado con salida capturada** | Se ejecutó en la sesión del 2026-12-16 y su salida real está archivada aquí. |
| ✅ **Verificado por el desarrollador** | Confirmado en sesiones previas; la salida exacta **no** está archivada en este documento. |
| ⬜ **No probado** | Procedimiento documentado como referencia, **sin comprobación real**. |
| ⚠️ **Limitación conocida** | Falta información; se documenta la falta en lugar de inventar datos. |

> **Regla de este documento:** nada se declara «probado» sin una comprobación real detrás.

> **Marcadores genéricos:** para no publicar datos del equipo, las rutas y cuentas personales se
> sustituyen por marcadores. Sustitúyelos por los valores reales de tu equipo:
>
> | Marcador | Significado |
> | --- | --- |
> | `<RUTA_PERFIL>` | Carpeta de perfil del usuario en Windows (`C:\Users\<USUARIO>`) |
> | `<RUTA_DEL_PROYECTO>` | Ruta absoluta de la carpeta de la sesión / del proyecto |
> | `<NOMBRE_DEL_PROYECTO>` | Nombre de la carpeta que contiene el proyecto |
> | `<USUARIO>` | Nombre de usuario o cuenta de GitHub |

---

## 1. Resumen del entorno verificado

| Componente | Valor observado | Estado |
| --- | --- | --- |
| Sistema operativo | Windows 11 (build 26100, deducido de la versión de PowerShell `5.1.26100.10248`) | ✅ Verificado con salida capturada |
| Shell | Windows PowerShell `5.1.26100.10248` | ✅ Verificado con salida capturada |
| OpenCode Desktop | Entradas de registro: **OpenCode 2.3.2** y **OpenCode 1.2.27** | ✅ Verificado con salida capturada (⚠️ versión exacta en uso: pendiente de confirmar) |
| OpenCode CLI (`opencode`) | No se encuentra en `PATH` | ✅ Verificado con salida capturada |
| Git | `git version 2.52.0.windows.1` | ✅ Verificado con salida capturada |
| GitHub CLI | `gh version 2.89.0 (2026-03-26)` | ✅ Verificado con salida capturada |
| Autenticación GitHub | Cuenta `<USUARIO>` (keyring), protocolo HTTPS, permisos `gist`, `read:org`, `repo` | ✅ Verificado con salida capturada (token oculto) |
| Lenguaje / framework objetivo | Java y Spring Boot | Contexto del desarrollador |
| Modelos gratuitos disponibles | `opencode/mimo-v2.6-flash-free`, `opencode/deepseek-v4.1-flash-free`, `opencode/deepseek-v4.1-flash-fast`, `opencode/deepseek-v4-pro`, `opencode/nemotron-3.5-super-vl-free`, `opencode/nemotron-3.5-lightning-free` | ✅ Verificado con salida capturada |
| Directorio de trabajo de la sesión | `<RUTA_DEL_PROYECTO>` | ✅ Verificado con salida capturada |

### 1.1 Salidas capturadas

```powershell
PS> $PSVersionTable.PSVersion.ToString()
5.1.26100.10248
```

```powershell
PS> git --version
git version 2.52.0.windows.1
```

```powershell
PS> gh --version
gh version 2.89.0 (2026-03-26)
https://github.com/cli/cli/releases/tag/v2.89.0
```

```powershell
PS> gh auth status
github.com
  ✓ Logged in to github.com account <USUARIO> (keyring)
  - Active account: true
  - Git operations protocol: https
  - Token: gho_************************************
  - Token scopes: 'gist', 'read:org', 'repo'
```

> ⚠️ GitHub CLI muestra el token enmascarado. **Este documento no contiene ningún secreto**;
> no se debe copiar nunca el valor real de un token a la documentación.

---

## 2. Instalación de OpenCode Desktop

**Estado:** ✅ Instalación realizada por el desarrollador · ✅ Evidencia de instalación capturada · ⬜ Pasos del instalador no archivados

### 2.1 Qué se comprobó

```powershell
PS> Get-ItemProperty 'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*',
                     'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*' |
      Where-Object { $_.DisplayName -like '*opencode*' } |
      Select-Object DisplayName, DisplayVersion, InstallLocation | Format-List

DisplayName     : OpenCode 2.3.2
DisplayVersion  : 2.3.2
InstallLocation :

DisplayName     : OpenCode
DisplayVersion  : 1.2.27
InstallLocation : "<RUTA_PERFIL>\AppData\Local\OpenCode"
```

Carpetas detectadas en el sistema:

```text
<RUTA_PERFIL>\AppData\Local\Programs\@opencode-aidesktop
<RUTA_PERFIL>\AppData\Local\Programs\@opencode-aidesktop.update-…
<RUTA_PERFIL>\AppData\Local\@opencode-aidesktop-updater
<RUTA_PERFIL>\AppData\Local\@opencodedesktop-updater
<RUTA_PERFIL>\AppData\Local\ai.opencode.desktop
<RUTA_PERFIL>\AppData\Local\OpenCode
<RUTA_PERFIL>\AppData\Roaming\ai.opencode.desktop
<RUTA_PERFIL>\AppData\Roaming\OpenCode
```

### 2.2 Descarga oficial (verificada en la documentación de OpenCode)

- Página principal: <https://opencode.ai/docs/>
- Instalador de escritorio para Windows x64:
  `https://opencode.ai/update/api/latest/desktop/opencode/opencode-desktop-win-x64.exe`
  (enlace publicado en la documentación oficial de OpenCode).

### 2.3 Pasos del procedimiento (según el desarrollador)

1. Descargar el instalador desde la web oficial. ✅
2. Ejecutar el instalador. ✅
3. Abrir OpenCode Desktop y cargar una carpeta. ✅ (ver sección 3)

> ⚠️ **Limitación:** no se conserva la salida ni el log exacto del instalador, ni la fecha de instalación.
> El registro de desinstalación muestra dos versiones (2.3.2 y 1.2.27); **cuál es la que está en uso ahora mismo no se ha confirmado**.

### 2.4 No probado

- ⬜ Comprobar la versión desde la propia interfaz de OpenCode Desktop.
- ⬜ Actualización automática a una versión nueva.
- ⬜ Instalación del CLI de OpenCode: hoy `opencode` **no está en `PATH`**:

  ```powershell
  PS> opencode --version
  El término 'opencode' no se reconoce como nombre de un cmdlet, función, archivo de script o programa ejecutable.
  ```

---

## 3. Apertura de carpetas

**Estado:** ✅ Verificado con salida capturada

### 3.1 Qué se comprobó

La sesión de trabajo apunta a una carpeta concreta y **todas las herramientas arrancan en ella por defecto**:

```powershell
PS> Get-Location

Path
----
<RUTA_DEL_PROYECTO>
```

Estructura observada (existe un proyecto anidado un nivel más abajo):

```text
<RUTA_DEL_PROYECTO>\                             ← carpeta de la sesión
└── <NOMBRE_DEL_PROYECTO>\                       ← proyecto real (anidado)
    ├── pom.xml
    ├── mvnw / mvnw.cmd
    ├── HELP.md
    └── src\...
```

### 3.2 Consecuencias prácticas

1. Un comando ejecutado «a pelo» actúa sobre `<RUTA_DEL_PROYECTO>`, **no** sobre el proyecto anidado.
2. Para operar sobre el proyecto hay que usar `workdir` o `git -C` (sección 10).
3. Si la carpeta de la sesión no contiene `.git`, cualquier comando Git fallará (sección 12).

### 3.3 No probado

- ⬜ Cambiar de carpeta desde dentro de la interfaz de OpenCode Desktop.
- ⬜ Abrir una segunda carpeta en otra ventana/sesión.

---

## 4. Git instalado

**Estado:** ✅ Verificado con salida capturada

```powershell
PS> git --version
git version 2.52.0.windows.1
```

| Dato | Valor |
| --- | --- |
| Versión | 2.52.0 |
| Plataforma | Windows (`windows.1`) |
| Documentación oficial | <https://git-scm.com/doc> |

### No probado

- ⬜ `git config --global --list` (no se ha tocado la configuración global de Git en esta fase).

---

## 5. GitHub CLI instalado

**Estado:** ✅ Verificado con salida capturada

```powershell
PS> gh --version
gh version 2.89.0 (2026-03-26)
https://github.com/cli/cli/releases/tag/v2.89.0
```

| Dato | Valor |
| --- | --- |
| Versión | 2.89.0 (2026-03-26) |
| Manual oficial | <https://cli.github.com/manual/> |

---

## 6. Autenticación de GitHub

**Estado:** ✅ Verificado con salida capturada

```powershell
PS> gh auth status
github.com
  ✓ Logged in to github.com account <USUARIO> (keyring)
  - Active account: true
  - Git operations protocol: https
  - Token: gho_************************************
  - Token scopes: 'gist', 'read:org', 'repo'
```

Lectura del resultado:

| Elemento | Significado |
| --- | --- |
| `✓ Logged in` | Hay una sesión válida con `github.com`. |
| `keyring` | El token está guardado en el almacén de credenciales del sistema (no en texto plano). |
| `Git operations protocol: https` | Git hablará con GitHub por HTTPS. |
| `Token scopes` | Permisos concedidos: `gist`, `read:org`, `repo`. |
| Token enmascarado | GitHub CLI nunca muestra el token completo. |

### No probado en esta sesión

- ⬜ `gh auth login` (no hizo falta: ya había sesión activa).
- ⬜ `gh auth refresh` o renovación del token.
- ⬜ Autenticación por SSH.

> 🔐 **Seguridad:** nunca copiar tokens a este repositorio. Si aparece un token real en un log, rotarlo inmediatamente.

---

## 7. Creación del repositorio

**Estado:** ✅ Verificado por el desarrollador (sesión previa) · ⬜ Salida no archivada en este documento

### 7.1 Procedimiento documentado

```powershell
# Opción A: con GitHub CLI (estándar)
gh repo create <nombre> --public --source=. --remote=origin

# Opción B: desde la web de GitHub y luego vincular
git init
git remote add origin https://github.com/<usuario>/<nombre>.git
```

### 7.2 Limitación conocida

> ⚠️ El repositorio creado en la sesión previa **no está presente en el directorio de trabajo actual**
> (`Test-Path .git` → `False` y no existe ningún repositorio Git en los tres niveles superiores de
> la carpeta de descargas del sistema). Por eso aquí **no se archiva la salida de `gh repo create` ni de `git remote -v`**:
> no se ha vuelto a ejecutar la operación, y volver a crearla no estaría dentro del alcance de Foundation v0.1.0.

### 7.3 No probado

- ⬜ Repetir la creación de un repositorio en esta fase.
- ⬜ `gh repo create` con visibilidad privada.
- ⬜ Vincular un repositorio ya existente (`git remote add`).

---

## 8. Configuración de `origin`

**Estado:** ✅ Verificado por el desarrollador (sesión previa) · ⬜ Salida no archivada en este documento

### 8.1 Procedimiento documentado

```powershell
git remote add origin https://github.com/<usuario>/<nombre>.git   # añadir
git remote -v                                                     # comprobar
git branch -M main                                                # renombrar rama por defecto
```

Salida esperada de `git remote -v` (cuando el repositorio existe):

```text
origin  https://github.com/<usuario>/<nombre>.git (fetch)
origin  https://github.com/<usuario>/<nombre>.git (push)
```

### 8.2 Limitación conocida

> ⚠️ Mismo caso que la sección 7: sin un repositorio Git en el directorio actual no es posible
> capturar `git remote -v` real. La salida anterior es la **forma esperada**, no una salida capturada.

### 8.3 No probado

- ⬜ Verificación de `origin` con `git remote -v` en esta fase.
- ⬜ Cambio de URL de `origin`.
- ⬜ Autenticación de Git sobre HTTPS con GitHub CLI como auxiliar.

---

## 9. Directorio de trabajo de OpenCode vs directorio de las herramientas

**Estado:** ✅ Verificado con salida capturada

### 9.1 Conceptos

| Concepto | Qué es | Dónde se ve |
| --- | --- | --- |
| **Directorio de trabajo de la sesión** | Carpeta que cargó OpenCode y sobre la que gira la conversación | Interfaz de OpenCode Desktop |
| **Directorio de trabajo de una herramienta** | Carpeta desde la que arranca **cada comando** que ejecuta una herramienta (shell, etc.) | Se comprueba con `Get-Location` dentro del comando |
| **Directorio del proyecto real** | Carpeta que contiene el código y el `.git` | `git rev-parse --show-toplevel` |

### 9.2 Lo observado en esta sesión

1. Las herramientas arrancan en el directorio de la sesión:

   ```powershell
   PS> Get-Location

   Path
   ----
   <RUTA_DEL_PROYECTO>
   ```

2. El proyecto real está **un nivel más abajo** (`<RUTA_DEL_PROYECTO>\<NOMBRE_DEL_PROYECTO>`).
3. Por tanto, el directorio de la sesión y el del proyecto **no coinciden**:

   ```powershell
   PS> Test-Path .git
   False
   ```

4. Un comando Git ejecutado sin indicar ruta falla porque busca el `.git` hacia arriba desde el directorio
   de la herramienta y no lo encuentra (salida completa en la sección 11).

### 9.3 Diferencia práctica

| Situación | Directorio de la herramienta | Resultado |
| --- | --- | --- |
| Ejecutar un comando tal cual | `<RUTA_DEL_PROYECTO>` (sesión) | ❌ No hay `.git` → Git falla |
| Ejecutar con `workdir` apuntando al proyecto | `<RUTA_DEL_PROYECTO>\<NOMBRE_DEL_PROYECTO>` | ✅ Se actúa sobre el proyecto |
| Ejecutar con `git -C <ruta>` | El de la sesión (no cambia) | ✅ Git actúa sobre la ruta indicada |

**Conclusión:** el directorio de trabajo de OpenCode (sesión) y el directorio desde el que actúa cada herramienta
son cosas **independientes**: por defecto coinciden, pero se pueden separar (con `workdir`) o compensar (con `git -C`).

### 9.4 Cómo comprobarlo en cualquier momento

```powershell
Get-Location                 # dónde estoy ahora
$PWD.Path                    # idem, vía variable
git rev-parse --show-toplevel 2>$null   # raíz del repo desde aquí (si lo hay)
Write-Output "exit=$LASTEXITCODE"
```

---

## 10. Uso de `workdir` y `git -C`

**Estado:** ✅ Verificado con salida capturada

### 10.1 `git -C <ruta>` — indicar la ruta al propio Git

`git -C <ruta>` hace que Git **cambie a esa ruta antes de ejecutar el subcomando**, sin mover el directorio
de trabajo de la shell.

```powershell
PS> git -C .\<NOMBRE_DEL_PROYECTO> status
git : fatal: not a git repository (or any of the parent directories): .git
En línea: 1 Carácter: 59
+ ... ng(); Write-Output "---"; git -C .\<NOMBRE_DEL_PROYECTO> status 2>&1 | Out-Str ...
+                                           ~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : NotSpecified: (git : fatal: not a git repository (o ...), NativeCommandError
    + FullyQualifiedErrorId : NativeCommandError

LASTEXITCODE=128
```

Interpretación: `git -C` **sí** llegó al directorio indicado (no falló por la ruta), y ahí tampoco hay
repositorio → Git devuelve **128**.

### 10.2 `workdir` — indicar el directorio de la herramienta

La herramienta de shell disponible en esta sesión acepta un parámetro `workdir` que fija el directorio
de trabajo **de esa ejecución**. Comprobación real:

```powershell
# Ejecutado con workdir = <RUTA_DEL_PROYECTO>\<NOMBRE_DEL_PROYECTO>
PS> Get-Location; git rev-parse --show-toplevel 2>$null; Write-Output "LASTEXITCODE=$LASTEXITCODE"

Path
----
<RUTA_DEL_PROYECTO>\<NOMBRE_DEL_PROYECTO>
LASTEXITCODE=128
```

Resultado: el comando **arrancó** en el proyecto anidado (`Get-Location` lo confirma). `git rev-parse`
devolvió 128 porque ese proyecto **tampoco** está inicializado como repositorio Git.

> ⚠️ Este parámetro se ha observado en el esquema de la herramienta de la sesión actual.
> Su comportamiento oficial documentado se comprobará en la fase de *Tools y permisos*
> ([`docs/07-tools-and-permissions/`](../07-tools-and-permissions/README.md)).

### 10.3 Comparación

| Mecanismo | Cambia el directorio de la shell | Alcance | Uso típico |
| --- | --- | --- | --- |
| `cd <ruta>` | ✅ Sí | Siguientes comandos de esa sesión | Navegación manual |
| `git -C <ruta> …` | ❌ No | Solo ese comando Git | Operar con Git sobre otro directorio |
| `workdir` (herramienta) | ❌ No | Solo esa ejecución | Ejecutar un comando en otro directorio |

### 10.4 No probado

- ⬜ `git -C` sobre un repositorio **existente** (en esta fase no hay ninguno accesible).
- ⬜ Combinar `workdir` con `git -C` en el mismo comando.

---

## 11. Diagnóstico del código de salida 1

**Estado:** ✅ Verificado con salida capturada (experimentos reproducibles)

### 11.1 El síntoma

Algunas ejecuciones terminan con un mensaje de error del entorno:

```text
Exit code: 1
```

…mientras que el comando que se quería ejecutar (por ejemplo `git status`) devuelve **otro** código.

### 11.2 Experimentos realizados (reproducibles)

Se usó Windows PowerShell 5.1.26100.10248 en `<RUTA_DEL_PROYECTO>`
(directorio **sin** repositorio Git).

| # | Comando ejecutado | Código observado | Detalle |
| --- | --- | --- | --- |
| 1 | `git status 2>$null \| Out-Null; Write-Output "exit=$LASTEXITCODE"` | `exit=128` | Git devuelve **128** («not a git repository») |
| 2 | `cmd /c "exit 1"; Write-Output "…$LASTEXITCODE"` | `1` | Un programa que sale con 1 se refleja tal cual |
| 3 | `cmd /c "exit 0"; Write-Output "…$LASTEXITCODE"` | `0` | Caso de éxito |
| 4 | `git status 2>&1 \| Select-Object -First 5` (última sentencia) | **`Exit code: 1`** | ❗ Se reproduce el síntoma |
| 5 | `git status 2>&1 \| Out-String` (última sentencia) | **`Exit code: 1`** | ❗ Se reproduce el síntoma |
| 6 | `git status 2>&1 \| Select-Object -First 5; Write-Output "DONE"` | `0` | Añadir una sentencia final exitosa lo evita |
| 7 | `git status 2>&1 \| Select-Object -First 5 \| Out-Null; Write-Output "suprimido"` | `0` | Ídem |
| 8 | `cmd /c "echo aviso 1>&2"` (sin redirección de PowerShell) | `0` | stderr directo, sin envoltorio de PowerShell |

### 11.3 Explicación (verificada con los experimentos anteriores)

1. **Git no devuelve 1 en este caso.** Devuelve **128** (error fatal: no hay repositorio).
2. El `1` procede de **Windows PowerShell 5.1**: cuando PowerShell redirige el `stderr` de un comando
   nativo con `2>&1`, convierte cada línea de error en un objeto `ErrorRecord`
   (`FullyQualifiedErrorId: NativeCommandError`).
3. Si esa redirección ocurre en la **última sentencia** del script, el proceso de PowerShell termina con
   código **1** y el entorno lo muestra como `Exit code: 1` (experimentos 4 y 5).
4. Si el script termina con una sentencia exitosa (por ejemplo `Write-Output`), el código reportado es `0`
   **aunque Git haya fallado con 128** (experimentos 6 y 7).
5. Conclusión: **`Exit code: 1` no es necesariamente el código real del comando**; puede ser un artefacto
   del envoltorio de PowerShell.

### 11.4 Metodología de diagnóstico recomendada

```powershell
# 1) Ejecutar el comando suprimiendo el envoltorio de errores de PowerShell
git status 2>$null

# 2) Leer INMEDIATAMENTE el código real
Write-Output "codigo real = $LASTEXITCODE"

# 3) Alternativa robusta: terminar siempre la sentencia con un cmdlet exitoso
git status 2>&1 | Out-Null; Write-Output "exit=$LASTEXITCODE"
```

Interpretación de los códigos de Git en este entorno:

| Código | Significado |
| --- | --- |
| `0` | Éxito |
| `1` | Fallo genérico del subcomando (también lo reporta el envoltorio de PowerShell, ver arriba) |
| `128` | Error fatal de Git (p. ej. *not a git repository*) |

### 11.5 Otras causas habituales de código 1

- Un comando que termina bien pero cuyo proceso devolvió 1 (comparadores tipo `findstr`, `cmd /c exit 1`).
- Herramientas que usan `1` para «sin coincidencias» (p. ej. `git diff --exit-code` devuelve 1 cuando hay
  diferencias; consultar <https://git-scm.com/docs/git-diff>).
- Un error previo no capturado en el script que deja `$LASTEXITCODE` obsoleto: **siempre leerlo justo después**
  del comando que interesa.

### 11.6 No probado

- ⬜ Repetir estos experimentos en PowerShell 7 (`pwsh`), si se instala.
- ⬜ Comprobar el comportamiento en un directorio **con** repositorio Git.

---

## 12. Cómo verificar un repositorio Git

**Estado:** ✅ Verificado con salida capturada (caso negativo) · ✅ Procedimiento estándar (caso positivo, no capturado aquí)

### 12.1 Lista de comprobación

| # | Comando | Qué demuestra | Salida esperada si **hay** repositorio |
| --- | --- | --- | --- |
| 1 | `Test-Path .git` | Existe la carpeta `.git` | `True` |
| 2 | `git rev-parse --show-toplevel` | Raíz del repositorio | Ruta absoluta de la raíz |
| 3 | `git status` | Estado real de Git | Lista de cambios o *up to date* |
| 4 | `git remote -v` | Remotos configurados (`origin`) | Líneas `origin … (fetch)` / `(push)` |
| 5 | `Get-Location` | Desde dónde se comprueba | Directorio de trabajo actual |

### 12.2 Caso negativo — salida real capturada (2026-12-16)

```powershell
PS> Test-Path .git
False
```

```powershell
PS> git rev-parse --show-toplevel
git : fatal: not a git repository (or any of the parent directories): .git
LASTEXITCODE=128
```

```powershell
PS> git status
git : fatal: not a git repository (or any of the parent directories): .git
```

Interpretación: no hay `.git` en el directorio actual **ni en ningún directorio superior**;
por eso Git no puede operar. Esto es exactamente lo que ocurre en el directorio de la sesión
(`<RUTA_DEL_PROYECTO>`).

### 12.3 Caso positivo — salida esperada

> ⬜ **No capturado en este documento:** no hay ningún repositorio Git accesible en el entorno actual,
> por lo que la salida real de `git status`, `git rev-parse --show-toplevel` y `git remote -v`
> sobre un repositorio **no se archiva aquí**. La tabla de la sección 12.1 refleja el comportamiento
> estándar de Git (documentación oficial: <https://git-scm.com/docs/git-status>).

### 12.4 Comprobación desde otro directorio sin desplazarte

```powershell
git -C "C:\ruta\del\proyecto" status
Write-Output "exit=$LASTEXITCODE"
```

---

## 13. Procedimientos no probados (pendiente)

| # | Procedimiento | Fase prevista |
| --- | --- | --- |
| 1 | Confirmar la versión exacta de OpenCode Desktop en uso | Entorno / fundamentos |
| 2 | Instalar el CLI de OpenCode en `PATH` | Entorno / fundamentos |
| 3 | `gh auth login` desde cero y renovación de token | Git y GitHub |
| 4 | Creación de repositorio y `git remote -v` con salida archivada | Git y GitHub |
| 5 | Commits, push, ramas y *pull requests* | Git y GitHub |
| 6 | Verificar un repositorio **positivo** con salida archivada | Git y GitHub |
| 7 | Configuración de proveedores y modelos desde la interfaz | Modelos y proveedores |
| 8 | Agentes, skills y comandos personalizados | Fases dedicadas |
| 9 | Servidores MCP | MCP |
| 10 | Repetir el diagnóstico de códigos en PowerShell 7 | Testing y calidad |

---

## 14. Limitaciones conocidas

1. **No hay repositorio Git** en el directorio de trabajo actual; por eso los apartados 7, 8 y 12.3
   no pueden ofrecer salidas reales.
2. La **versión exacta de OpenCode Desktop en uso** no está confirmada: el registro muestra dos entradas
   (2.3.2 y 1.2.27) y no se ha comprobado cuál corresponde a la ventana abierta.
3. El **CLI de OpenCode no está en `PATH`**; no se ha podido ejecutar `opencode --version`.
4. La fecha de instalación de OpenCode Desktop y el log del instalador **no se conservan**.
5. Los experimentos de la sección 11 se han hecho en **Windows PowerShell 5.1**; el comportamiento puede
   diferir en PowerShell 7 (no instalado/comprobado).
6. Este documento **no contiene credenciales**: la salida de `gh auth status` está enmascarada por la propia
   herramienta y así se ha archivado.

---

## 15. Referencias oficiales

| Tema | Enlace |
| --- | --- |
| Documentación de OpenCode | <https://opencode.ai/docs/> |
| Solución de problemas de OpenCode | <https://opencode.ai/docs/troubleshooting/> |
| Configuración | <https://opencode.ai/docs/config/> |
| Herramientas | <https://opencode.ai/docs/tools/> |
| Permisos | <https://opencode.ai/docs/permissions/> |
| Git (documentación) | <https://git-scm.com/doc> |
| `git status` | <https://git-scm.com/docs/git-status> |
| `git rev-parse` | <https://git-scm.com/docs/git-rev-parse> |
| `git remote` | <https://git-scm.com/docs/git-remote> |
| GitHub CLI (manual) | <https://cli.github.com/manual/> |
| GitHub Docs (CLI) | <https://docs.github.com/en/github-cli> |
