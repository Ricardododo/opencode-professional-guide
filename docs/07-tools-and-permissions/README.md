# 07 — Tools y permisos

| | |
| --- | --- |
| **Tema** | Herramientas (tools) y permisos |
| **Estado** | ⬜ Pendiente |
| **Fase prevista** | v0.8.0 (ver [`ROADMAP.md`](../../ROADMAP.md)) |

## Propósito

Documentar qué herramientas puede usar un agente (lectura, escritura, shell, web…), cómo se controlan
con reglas de permisos y cómo configurarlas con seguridad.

## Contenido previsto

- [ ] Catálogo de herramientas y para qué sirve cada una.
- [ ] Modelo de permisos: reglas `allow`, `ask`, `deny` con `action` y `resource`.
- [ ] Orden de las reglas y cuál gana (la última que coincide).
- [ ] Permisos globales vs permisos por agente.
- [ ] Recursos sensibles: archivos de entorno, comandos destructivos, directorios externos.
- [ ] Diagnóstico de permisos y de errores de ejecución (incluido el código de salida, ver
      [`01-environment-setup/windows-11-setup.md`](../01-environment-setup/windows-11-setup.md)).

## Nota de veridad

Esta sección está pendiente. En Foundation v0.1.0 solo se ha observado el comportamiento de la
herramienta de shell de la sesión (parámetro `workdir`, captura de `$LASTEXITCODE`),
documentado en la sección 01.

## Referencias oficiales

- Herramientas: <https://opencode.ai/docs/tools/>
- Permisos: <https://opencode.ai/docs/permissions/>
- Agentes (incluye permisos por agente): <https://opencode.ai/docs/agents/>
