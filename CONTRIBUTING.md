# CONTRIBUTING.md — Contribución y reglas de calidad

> Guía para mantener este repositorio coherente, verificable y fácil de mantener.
> Todo el que aporte aquí (persona o agente de IA) debe cumplir estas reglas.

Proyecto: `opencode-professional-guide` · Fase actual: **Foundation v0.1.0**

---

## 1. Reglas de idioma y nombres

| Elemento | Regla | Ejemplo |
| --- | --- | --- |
| Contenido de los documentos | **Español** | «Cómo verificar un repositorio Git» |
| Nombres de archivos | **Inglés**, kebab-case | `windows-11-setup.md` |
| Nombres de carpetas | **Inglés**, kebab-case, numeradas cuando aporten orden | `01-environment-setup/` |
| Comandos y rutas | Tal cual se ejecutan (sin traducir) | `git -C <ruta> status` |
| Identificadores técnicos | En su idioma original | `SKILL.md`, `opencode.jsonc` |

## 2. Estructura de Markdown

1. Un solo encabezado H1 por documento (`#`), con el nombre del documento.
2. Metadatos de fase justo después del H1, en tabla o cita:

   ```markdown
   | | |
   | --- | --- |
   | **Fase** | Foundation v0.1.0 |
   | **Fecha** | 2026-12-16 |
   | **Estado** | ✅ Verificado con salida capturada |
   ```

3. Encabezados jerárquicos sin saltar niveles (`##` → `###`).
4. Tablas para comparaciones y listas de estado.
5. Bloques de código **siempre** con lenguaje (`powershell`, `text`, `markdown`, `json`…).
6. Comandos copiables y realistas; indicar el directorio desde el que se ejecutan.
7. Enlaces relativos entre documentos del repositorio y enlaces absolutos a fuentes oficiales.
8. Terminar los documentos con una sección de **Referencias oficiales** y, si aplica, de **Limitaciones**.

## 3. Reglas de veracidad (las más importantes)

1. **No inventar funcionalidades de OpenCode.** Toda afirmación sobre OpenCode debe:
   - enlazar a la documentación oficial (<https://opencode.ai/docs/>), o
   - marcarse como observación propia, o
   - eliminarse.
2. **Diferenciar características nativas de configuraciones personalizadas.**
   - Nativa → documentada oficialmente por OpenCode.
   - Personalizada → algo definido por este proyecto (carpeta `.opencode/`, ajustes propios…).
3. **No afirmar que una funcionalidad ha sido probada si no lo ha sido.** Usar la leyenda de estados:

   | Estado | Uso |
   | --- | --- |
   | ✅ Verificado con salida capturada | Se ejecutó y se archivó la salida real |
   | ✅ Verificado por el desarrollador | Lo confirmó el desarrollador en una sesión previa |
   | ⬜ No probado | Documentado como referencia, sin comprobación |
   | ⚠️ Limitación conocida | Falta información; se documenta en vez de inventarla |

4. **Documentar las limitaciones en lugar de inventar datos.**
5. **Nunca** incluir credenciales, tokens, claves API o contraseñas. Las salidas de comandos como
   `gh auth status` deben mostrarse con los secretos ocultos.

## 4. Enlaces

- Comprobar los enlaces **internos** (que los archivos enlazados existen y las anclas apuntan a encabezados reales).
- Preferir enlaces oficiales y estables:
  - OpenCode: <https://opencode.ai/docs/>
  - Git: <https://git-scm.com/doc>
  - GitHub CLI: <https://cli.github.com/manual/>
  - GitHub Docs (CLI): <https://docs.github.com/en/github-cli>
- Si una página oficial cambia de URL, actualizar el enlace en **todos** los documentos.

## 5. Flujo de trabajo por tarea

1. **Leer** `README.md`, `AGENTS.md`, `ROADMAP.md`, `CHANGELOG.md` y el documento afectado.
2. **Investigar** (documentación oficial + estado real del entorno).
3. **Planificar** si la tarea es compleja (más de tres pasos o varios archivos).
4. **Ejecutar** el cambio, respetando el alcance de la fase.
5. **Verificar** (ver sección 6) y guardar las salidas reales.
6. **Documentar** el cambio en `CHANGELOG.md` y actualizar índices y estados.
7. **Resumir**: archivos creados, propósito, comprobaciones y limitaciones.

## 6. Verificaciones obligatorias

Ejecutar antes de dar una tarea por terminada (en PowerShell 5.1, dentro del repositorio):

```powershell
# 1) Árbol de archivos
Get-ChildItem -Recurse -File | Select-Object -ExpandProperty FullName

# 2) Los enlaces internos del Markdown apuntan a archivos existentes
#    (script de comprobación descrito en docs/README.md)

# 3) No hay secretos ni tokens en los documentos
Select-String -Path (Get-ChildItem -Recurse -Filter *.md).FullName -Pattern 'gho_[A-Za-z0-9]+|ghp_[A-Za-z0-9]+|sk-[A-Za-z0-9]{20,}|AKIA[0-9A-Z]{16}'

# 4) Código de salida real de un comando nativo (no el que devuelve el envoltorio de PowerShell)
git --version; Write-Output "exit=$LASTEXITCODE"
```

Interpretación correcta de códigos de salida en este entorno:
consultar [windows-11-setup.md §11](docs/01-environment-setup/windows-11-setup.md#11-diagnóstico-del-código-de-salida-1).

## 7. Commits y push

- En **Foundation v0.1.0** no se realizan commits ni push (restricción de fase).
- En fases futuras, si se autoriza el versionado:
  - mensajes en inglés o español coherentes con el resto del proyecto,
  - un commit por unidad lógica,
  - actualizar `CHANGELOG.md` en el mismo commit,
  - **nunca** incluir secretos ni archivos de configuración con credenciales.

## 8. Checklist de revisión

- [ ] El documento está en español y su nombre de archivo en inglés.
- [ ] La fase, la fecha y el estado están actualizados.
- [ ] Las afirmaciones sobre OpenCode enlazan a fuentes oficiales.
- [ ] Todo lo «probado» usa la leyenda de estados correctamente.
- [ ] Los enlaces internos funcionan.
- [ ] No hay credenciales, tokens ni secretos.
- [ ] `CHANGELOG.md` refleja el cambio.
- [ ] No se ha tocado nada fuera del alcance de la fase.

## 9. Preguntas y dudas

Si una información no está disponible (versión exacta de una herramienta, salida de un comando no ejecutado,
texto oficial no consultado), **documentar la limitación** en el propio documento, en su sección
«Limitaciones conocidas», en lugar de rellenarla con datos supuestos.
