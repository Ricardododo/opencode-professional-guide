# architecture/ — documentación de arquitectura

| | |
| --- | --- |
| **Fase** | Foundation v0.1.0 |
| **Estado** | ✅ Estructura creada · ⬜ ADR pendientes |

## Propósito

Este directorio reúne las decisiones de diseño del proyecto y sus justificaciones, para que cualquier
persona (o agente) que llegue entienda **por qué** el sistema es así y no de otra manera.

```text
architecture/
├── README.md              # este archivo
└── decisions/
    └── README.md          # qué son los ADR y cómo se registran
```

## Qué encontrará aquí

| Documento | Contenido |
| --- | --- |
| [`decisions/README.md`](decisions/README.md) | Explicación de los ADR, formato, convención de numeración e índice de decisiones |
| `decisions/ADR-NNNN-*.md` | (futuro) Un archivo por decisión relevante |

## Cuándo crear una decisión de arquitectura

Crear un ADR cuando la decisión sea:

- **Difícil de revertir** (estructura del repositorio, tecnología, formato de datos).
- **Consecuencias para todo el proyecto** (cómo se documenta, cómo se versiona, cómo se verifica).
- **Debatible** (había alternativas razonables y hay que justificar la elegida).

No hace falta un ADR para decisiones triviales o reversibles al instante.

## Reglas

1. Los ADR se escriben en **español**, con nombre de archivo en **inglés**.
2. Cada ADR registra: contexto, decisión, alternativas, consecuencias y estado.
3. Una decisión aceptada **no se borra**: se marca como *superseded* (sustituida) si cambia.
4. En Foundation v0.1.0 todavía no hay ADR: la primera decisión documentada será la de la propia
   estructura del repositorio, en la fase que corresponda.

> La convención completa está en [`decisions/README.md`](decisions/README.md).
