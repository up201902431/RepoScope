# LLM-Based Code Documentation — nota de lectura

- **Título:** *LLM-Based Code Documentation Generation and Multi-Judge Evaluation*.
- **Autores:** Ikbel Ghrab, Mohamed Dhieb, Ismail Khenissi e Ines Abdeljaoued-Tej.
- **Año/venue/identificador:** no confirmados en la portada revisada.
- **Fuente:** edición local de 7 páginas físicas; el PDF, la extracción completa y las páginas PNG no se incluyen en este commit.
- **Cobertura:** abstract, pipeline, esquema de evaluación, resultados y limitaciones (pp. físicas 1–6); lectura focalizada.

> Nota analítica propia; no es transcripción del artículo.

## Problema y contribución

El paper presenta generación de documentación/tutoriales de repositorios con un pipeline modular basado en PocketFlow y prompts especializados. Propone además un marco Multi-LLM-as-Judges: cuatro modelos evalúan nueve criterios, incluidos completitud, claridad y faithfulness. (PDF local, abstract, p. física 1; pipeline, pp. 2–3).

## Método y evaluación reportada

Se prueba en una biblioteca abierta de física médica con ocho modelos generadores. La Tabla I informa puntuación final ponderada de 4,68 para Gemini 2.5 Pro y 4,65 para Gemini 2.5 Flash; Llama 4 Scout obtiene 2,70. El abstract describe una brecha del 42% entre modelos extremos. Son resultados de evaluación automática reportados por el artículo, no una evaluación humana independiente. (PDF local, abstract, p. 1; Tabla I, p. 5).

## Límites y relación acotada

Los autores indican que el marco depende exclusivamente de evaluación automatizada por LLM y carece de revisión de expertos de dominio. También señalan que los modelos evaluados son generales, sin fine-tuning específico del dominio. No demuestra enlaces explícitos entre cada afirmación documental y líneas/APIs concretas ni evalúa generación de funciones. (PDF local, p. 6).

## Evidencia y pendientes

| Afirmación | Localizador |
|---|---|
| Dominio, ocho modelos y Multi-LLM-as-Judges | Abstract, p. física 1 |
| Prompting modular y ensamblaje de capítulos | Método, pp. físicas 2–3 |
| Puntuaciones ponderadas | Tabla I, p. física 5 |
| Falta de evaluación humana y fine-tuning de dominio | Limitaciones, p. física 6 |

**Pendiente:** verificar venue, artefactos, rúbricas, pesos de las métricas y detalles del conjunto usado antes de comparar sus puntuaciones con otros trabajos.
