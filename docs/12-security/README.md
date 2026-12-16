# 12 — Seguridad

| | |
| --- | --- |
| **Tema** | Seguridad |
| **Estado** | ⬜ Pendiente |
| **Fase prevista** | v0.13.0 (ver [`ROADMAP.md`](../../ROADMAP.md)) |

## Propósito

Recoger las prácticas de seguridad al trabajar con agentes de IA: secretos, permisos, alcance de los
comandos y revisión de código generado.

## Contenido previsto

- [ ] **Nunca** incluir credenciales, tokens ni secretos en la documentación o en el código.
- [ ] Uso de variables de entorno y archivos `.env` (ignorados por Git).
- [ ] Permisos de OpenCode: mínimo privilegio (`allow`/`ask`/`deny`).
- [ ] Riesgos de los bloques de shell en comandos personalizados.
- [ ] Comandos sensibles que exigen aprobación humana (lista en [`AGENTS.md`](../../AGENTS.md)).
- [ ] Revisión del código generado antes de llevarlo a producción.
- [ ] Dependencias: cómo auditarlas en un proyecto Java/Spring Boot.

## Comprobación permanente

Este repositorio se somete a un escaneo de secretos en cada verificación final:

```powershell
Select-String -Path (Get-ChildItem -Recurse -Filter *.md).FullName `
  -Pattern 'gho_[A-Za-z0-9]+|ghp_[A-Za-z0-9]+|sk-[A-Za-z0-9]{20,}|AKIA[0-9A-Z]{16}'
```

En Foundation v0.1.0 la salida de `gh auth status` se archivó **con el token oculto** por GitHub CLI.

## Nota de veridad

Esta sección está pendiente; solo la comprobación de secretos anterior se ejecuta ya como rutina.

## Referencias oficiales

- Permisos de OpenCode: <https://opencode.ai/docs/permissions/>
- Políticas: <https://opencode.ai/docs/policies/>
- GitHub sobre credenciales: <https://docs.github.com/en/authentication>
