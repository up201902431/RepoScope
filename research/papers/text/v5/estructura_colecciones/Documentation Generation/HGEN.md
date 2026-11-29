# HGEN — nota de lectura

- **Título:** *Supporting Software Maintenance with Dynamically Generated Document Hierarchies*.
- **Autores:** Katherine R. Dearstyne, Alberto D. Rodriguez y Jane Cleland-Huang.
- **Año/venue/identificador:** no confirmados en las páginas revisadas del PDF.
- **Fuente:** edición local de 12 páginas físicas; el PDF, la extracción completa y las páginas PNG no se incluyen en este commit.
- **Cobertura:** lectura focalizada de abstract, flujo, generación jerárquica, evaluación y conclusiones (pp. físicas 1–11); no se revisaron todas las referencias ni se cotejaron visualmente todas las páginas.

> Nota analítica propia; no es transcripción del artículo.

## Problema y contribución

HGEN propone una pipeline automatizada de seis etapas para transformar código en una jerarquía de documentos con distintos niveles de abstracción. El trabajo relaciona artefactos y conceptos para apoyar mantenimiento y comprensión; describe generación de user stories a partir de clusters y enlaces hacia elementos de código. (PDF local, abstract, p. física 1; Fig. 1, p. 2; ejemplos de agrupación y enlaces, pp. 5–6).

## Método

La pipeline produce resúmenes de código y construye capas sucesivas de artefactos documentales. Para formar clusters usa cinco técnicas y combina cohesión, votación y tamaño. Después genera artefactos textuales de nivel superior y asocia elementos de código con user stories mediante similitud. El ejemplo del paper presenta clases Java, pero los pilotos industriales incluyen varios lenguajes. (PDF local, Fig. 1, p. 2; explicación del clustering, p. 4; ejemplos, pp. 5–6; Tabla VI, p. 10).

## Evaluación reportada

Se comparó documentación generada para tres proyectos con documentación manual de sus expertos y un baseline LLM; además se realizaron pilotos en nueve proyectos industriales de dominios y lenguajes distintos. El abstract informa jerarquías de calidad similar a las manuales y mayor cobertura de conceptos centrales que el baseline. Los expertos prefirieron HGEN al baseline, aunque identificaron enlaces omitidos y diferencias respecto a su organización conceptual. (PDF local, abstract, p. 1; protocolo, p. 7; resultados, pp. 8–11).

## Relación acotada con la disertación

Es antecedente de generación jerárquica de artefactos y vínculos entre artefactos textuales derivados y código. No demuestra que documentación humana o generada, seleccionada por requisito, mejore la generación funcional de código. Los user stories generados no deben tratarse automáticamente como una especificación validada por stakeholders.

## Evidencia y pendientes

| Afirmación | Localizador |
|---|---|
| Pipeline de seis etapas y resultados resumidos | Abstract, p. física 1 |
| Jerarquía de generación | Fig. 1, p. física 2 |
| Clustering y factores de puntuación | Método, p. física 4 |
| User stories y asociaciones con código | Ejemplos, pp. físicas 5–6 |
| Diseño y comparación de calidad | Tabla II y protocolo, p. física 7; resultados, pp. 8–9 |
| Pilotos industriales y lenguajes | Tabla VI, p. física 10 |
| Conclusiones | p. física 11 |

**Pendiente:** confirmar metadatos de publicación y artefactos; verificar en la fuente original qué partes de la pipeline son reutilizables y cómo se calcularon los enlaces.
