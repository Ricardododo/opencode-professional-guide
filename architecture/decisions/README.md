# architecture/decisions/ — Architecture Decision Records (ADR)

| | |
| --- | --- |
| **Fase** | Foundation v0.1.0 |
| **Estado** | ✅ Convención documentada · ⬜ Ningún ADR creado todavía |

---

## 1. ¿Qué es un ADR?

Un **ADR** (*Architecture Decision Record*, «registro de decisiones de arquitectura») es un documento
**corto y permanente** que captura una decisión técnica importante:

- **qué** se decidió,
- **por qué** se decidió así,
- **qué alternativas** había,
- **qué consecuencias** trae.

La idea procede de Michael Nygard (*Documenting Architecture Decisions*, 2011) y se popularizó como
práctica independiente del patrón (*Architecture Decision Records*). Referencias:

- <https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions.html>
- <https://adr.github.io/>

### Para qué sirve en este proyecto

1. **Evitar reabrir debates eternos**: si alguien pregunta «¿por qué esta estructura de carpetas?»,
   la respuesta ya está escrita.
2. **Dar contexto a los agentes de IA**: un agente que lee los ADR entiende las restricciones del proyecto
   antes de proponer cambios (así lo exige [`../../AGENTS.md`](../../AGENTS.md), punto 5).
3. **Trazabilidad**: se puede reconstruir la historia técnica del repositorio.
4. **Onboarding**: quien llega nuevo comprende el «por qué» en minutos.

### Qué NO es un ADR

- No es un manual de usuario ni documentación de uso.
- No es un plan de trabajo (eso vive en [`ROADMAP.md`](../../ROADMAP.md)).
- No es un changelog (eso vive en [`CHANGELOG.md`](../../CHANGELOG.md)).

---

## 2. Cuándo crear uno

Crear un ADR cuando la decisión cumpla **alguna** de estas condiciones:

| Criterio | Ejemplo |
| --- | --- |
| Difícil de revertir | Estructura de carpetas del repositorio, licencia, formato de versionado |
| Afecta a todo el proyecto | Regla de «nada probado sin comprobación real» |
| Tiene alternativas razonables | Documentar en español vs inglés; numerar carpetas vs no numerarlas |
| Condiciona fases futuras | Preparar `.opencode/` sin crear todavía agentes ni skills |

No se crean ADRs para decisiones triviales, reversibles al instante o puramente cosméticas.

---

## 3. Convención de este repositorio

| Aspecto | Regla |
| --- | --- |
| Nombre de archivo | `ADR-NNNN-<titulo-en-ingles-kebab-case>.md` |
| Numeración | Correlativa de 4 dígitos: `ADR-0001`, `ADR-0002`… sin huecos |
| Idioma | Contenido en español |
| Ubicación | Siempre en `architecture/decisions/` |
| Estado inicial | `Propuesta` → `Aceptada` → (opcional) `Sustituida` / `Obsoleta` |
| Inmutabilidad | Una ADR aceptada **no se reescribe en su fondo**; los cambios son una nueva ADR que la sustituye |

---

## 4. Plantilla

Crear cada ADR copiando esta plantilla:

````markdown
# ADR-NNNN: <Título de la decisión>

| | |
| --- | --- |
| **Fecha** | AAAA-MM-DD |
| **Estado** | Propuesta \| Aceptada \| Sustituida por ADR-XXXX \| Obsoleta |
| **Fase** | v0.x.0 |

## Contexto

<Qué situación obliga a decidir. Hechos, restricciones y objetivos.>

## Decisión

<Qué se decide, en una frase clara y afirmativa.>

## Alternativas consideradas

| Alternativa | Ventajas | Inconvenientes | Por qué no se eligió |
| --- | --- | --- | --- |
| A | … | … | … |
| B | … | … | … |

## Consecuencias

- **Positivas:** …
- **Negativas / riesgos:** …
- **Seguimiento:** <qué habrá que revisar y cuándo>

## Referencias

- Enlaces internos y documentación oficial relacionada.
````

---

## 5. Índice de decisiones

| ADR | Título | Estado | Fecha |
| --- | --- | --- | --- |
| — | *Ninguno todavía* | — | — |

> En Foundation v0.1.0 **no se ha creado ningún ADR**: solo la convención. Las primeras decisiones
> candidatas (estructura del repositorio, uso de la leyenda de estados, convención de fases)
> se registrarán en la fase que les corresponda, siguiendo [`../../ROADMAP.md`](../../ROADMAP.md).

---

## 6. Cómo se relaciona con los agentes

1. Antes de una tarea relevante, el agente debe leer este índice y los ADR afectados.
2. Si la tarea obliga a cambiar una decisión ya aceptada, se propone una **nueva ADR** (no se edita la vieja).
3. Toda ADR nueva se registra en [`../../CHANGELOG.md`](../../CHANGELOG.md) al aceptarse.

## Referencias oficiales

- Michael Nygard — *Documenting Architecture Decisions* (2011): <https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions.html>
- Sitio de ADR: <https://adr.github.io/>
- Keep a Changelog (para decisiones sobre el historial): <https://keepachangelog.com/en/1.1.0/>
