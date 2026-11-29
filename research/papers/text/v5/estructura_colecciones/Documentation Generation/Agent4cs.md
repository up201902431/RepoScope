# Agent4cs — nota de lectura

- **Título:** *Agent4cs: A Multi-agent System for Code Summarization in Large Hierarchical Codebases*.
- **Autores:** Yongjian Tang, Ezgi Sarikayak, Doruk Tuncel, Jie M. Zhang y Thomas Runkler.
- **Año/venue:** no identificados en las páginas revisadas del PDF.
- **Fuente:** edición local de 11 páginas físicas; el PDF, la extracción completa y las páginas PNG no se incluyen en este commit.
- **Cobertura:** lectura focalizada de abstract, método y evaluación (pp. físicas 1–2, 4 y 6–9); no es una revisión completa ni se cotejaron visualmente todas las páginas.

> Nota analítica propia; no es transcripción del artículo.

## Problema y contribución

El trabajo aborda la comprensión y documentación de repositorios grandes y jerárquicos. Propone Agent4cs, un sistema multiagente que genera resúmenes de funciones y carpetas de forma jerárquica; incluye agentes de resumen, extracción de palabras clave y aseguramiento de calidad iterativo. (PDF local, abstract, p. física 1; Fig. 1, p. 2).

## Método

El flujo descrito tiene dos etapas: resumen a nivel de función y síntesis jerárquica de carpetas. El sistema incorpora resúmenes de carpetas subordinadas y palabras clave al contexto para producir los niveles superiores. El texto usa un repositorio Python como ejemplo, pero las páginas revisadas no permiten afirmar que toda la evaluación se limite a Python. (PDF local, Fig. 1 y §2, p. 2; método, p. 4).

## Evaluación reportada

Se compara con HR-CS y CS-BF. Para resúmenes de función emplea métricas textuales/semánticas, evaluación con LLM y evaluación humana; para carpetas define similitud semántica y cobertura de palabras clave porque no encuentra anotaciones de referencia abiertas para ese nivel. El abstract informa resultados agregados sobre siete modelos: mejora media de 8% en consistencia semántica y hasta 38% en cobertura normalizada de palabras clave frente a los baselines. Son resultados declarados por el paper, no reproducidos aquí. (PDF local, pp. físicas 1, 4, 6–8).

## Relación acotada con la disertación

Es un antecedente de resumen jerárquico del código. No demuestra trazabilidad explícita entre documentación existente y APIs recuperadas, ni selección de documentación según un requisito para generar código.

## Evidencia y pendientes

| Afirmación | Localizador |
|---|---|
| Problema, sistema multiagente y resultados agregados | Abstract, p. física 1 |
| Resumen de función y carpetas en dos etapas | Fig. 1 y §2, p. física 2 |
| Baselines y protocolo de evaluación | §4 y evaluación, pp. físicas 4, 6 |
| Resultados por profundidad de carpeta | Tabla 3, p. física 8 |

**Pendiente:** verificar año/venue, artefactos y cobertura completa de la evaluación; revisar visualmente figuras y tablas antes de citar sus detalles.
