# DocAgent — nota de lectura

- **Título:** *DocAgent: A Multi-Agent System for Automated Code Documentation Generation*.
- **Autores:** Dayu Yang, Antoine Simoulin, Xin Qian, Xiaoyi Liu, Yuwei Cao, Zhaopu Teng y Grey Yang.
- **Publicación:** ACL 2025, System Demonstrations, pp. impresas 460–471.
- **Fuente:** edición local de 12 páginas físicas; el PDF, la extracción completa y las páginas PNG no se incluyen en este commit.
- **Cobertura:** abstract, método, tablas de completitud y helpfulness, y material de evaluación (PDF pp. físicas 1–7 y 12; corresponden a pp. impresas 460–466 y 471); lectura parcial.

> Nota analítica propia; no es transcripción del artículo.

## Problema y contribución

DocAgent busca mejorar documentación de código que los LLM pueden producir incompleta, poco útil o inexacta. Combina procesamiento topológico del código con agentes especializados para generar documentación de manera contextual. (PDF local, abstract, p. física 1 / impresa 460).

## Método

El Navigator analiza el AST, construye un grafo de dependencias y recorre componentes en orden topológico. Reader, Searcher, Writer y Verifier intercambian contexto y borradores; un orquestador coordina el flujo. El Writer genera documentación y el Verifier solicita revisión o contexto adicional. (PDF local, Fig. 1 y §2, p. física 2 / impresa 461; método, pp. físicas 3–4 / impresas 462–463).

## Evaluación reportada

El artículo evalúa completitud, helpfulness y truthfulness. Para completitud, informa 0,953 con CodeLlama-34B y 0,934 con GPT-4o mini, frente a 0,724 y 0,815 para sus respectivos baselines de chat. En la ablación de orden, helpfulness es 3,69 frente a 3,44 con GPT-4o mini y 2,39 frente a 2,18 con CodeLlama-34B. Son cifras del estudio, no reproducidas. (PDF local, Tabla 1 y §4.3, p. física 6 / impresa 465; §4.4.1, p. física 7 / impresa 466).

## Relación acotada con la disertación

La documentación se genera para componentes de código y utiliza dependencias para organizar contexto. No es un sistema de selección de documentación existente según un requisito, aunque su secuenciación por dependencias es relevante como antecedente de contexto code-aware.

## Evidencia y pendientes

| Afirmación | Localizador |
|---|---|
| Motivación, agentes y objetivos | Abstract, p. física 1 / impresa 460 |
| AST, grafo y orden topológico | Fig. 1 y §2, p. física 2 / impresa 461 |
| Resultado de completitud | Tabla 1, p. física 6 / impresa 465 |
| Ablación del orden y helpfulness | §4.4.1, p. física 7 / impresa 466 |
| Evaluación LLM-as-judge | Apéndice/material de evaluación, p. física 12 / impresa 471 |

**Pendiente:** verificar artefacto y configuración de evaluación desde la fuente oficial; no se auditó visualmente cada figura o tabla.
