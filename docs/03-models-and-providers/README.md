# 03 — Modelos y proveedores

| | |
| --- | --- |
| **Tema** | Modelos y proveedores |
| **Estado** | ⬜ Pendiente (solo verificación inicial del entorno) |
| **Fase prevista** | v0.4.0 (ver [`ROADMAP.md`](../../ROADMAP.md)) |

## Propósito

Documentar qué modelos y proveedores están disponibles en el entorno, cómo se eligen y cuándo conviene
usar cada uno, con especial atención a los **proveedores gratuitos**.

## Contenido previsto

- [ ] Qué es un proveedor y qué es un modelo en OpenCode.
- [ ] Proveedores gratuitos disponibles en este entorno y cómo se comprueban.
- [ ] Selección de modelo por sesión y variantes (`provider/model#variante`).
- [ ] Costes, límites y cuándo cambiar de modelo.
- [ ] Modelos recomendados por tipo de tarea (planificación, edición, revisión).

## Estado de las comprobaciones realizadas

| Comprobación | Estado | Resultado |
| --- | --- | --- |
| Listado de modelos gratuitos disponibles mediante la herramienta de modelos de OpenCode | ✅ Verificado con salida capturada | `opencode/mimo-v2.6-flash-free`; `opencode/deepseek-v4.1-flash-free`, `opencode/deepseek-v4.1-flash-fast`, `opencode/deepseek-v4-pro`; `opencode/nemotron-3.5-super-vl-free`, `opencode/nemotron-3.5-lightning-free` |
| Configuración real de proveedores en OpenCode Desktop | ⬜ No probado | Pendiente de fase |
| Cambio de modelo desde la interfaz | ⬜ No probado | Pendiente de fase |

## Referencias oficiales

- Proveedores: <https://opencode.ai/docs/providers/>
- Modelos: <https://opencode.ai/docs/models/>
- Proveedores desde la terminal: <https://opencode.ai/docs/cli/providers/>
