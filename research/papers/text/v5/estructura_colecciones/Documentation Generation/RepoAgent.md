# RepoAgent — nota de lectura

- **Título:** *RepoAgent: An LLM-Powered Open-Source Framework for Repository-level Code Documentation Generation*.
- **Autores:** Qinyu Luo, Yining Ye, Shihao Liang, Zhong Zhang, Yujia Qin, Yaxi Lu, Yesai Wu, Xin Cong, Yankai Lin, Yingli Zhang, Xiaoyin Che, Zhiyuan Liu y Maosong Sun.
- **Publicación:** EMNLP 2024, System Demonstrations, pp. impresas 436–464.
- **Fuente:** edición local de 29 páginas físicas; el PDF, la extracción completa y las páginas PNG no se incluyen en este commit.
- **Cobertura:** abstract, estructura, método, evaluación y limitaciones seleccionadas (PDF pp. físicas 1–7, 11 y 25; pp. impresas 436–442, 446 y 460); lectura parcial.

> Nota analítica propia; no es transcripción del artículo.

## Problema y contribución

RepoAgent es un framework para generar, mantener y actualizar documentación a nivel de repositorio. El paper organiza su flujo en análisis de estructura global, generación documental y actualización de documentación; los módulos pueden ejecutarse por separado o integrarse como hooks. (PDF local, abstract, p. física 1 / impresa 436; Fig. 2, p. 2 / impresa 437).

## Método

El análisis AST extrae clases y funciones como unidades documentables, crea un árbol de proyecto con directorios y archivos, y lo enriquece con relaciones de referencia entre componentes. La documentación se genera con contexto global y puede actualizarse cuando cambia el código. El paper indica una limitación de alcance: la implementación basada en Jedi se restringe a proyectos Python. (PDF local, método, p. física 3 / impresa 438; limitaciones, p. 7 / impresa 442).

## Evaluación reportada

El estudio examina documentación en nueve repositorios y varios LLM; evalúa formato y capacidad de identificar parámetros. La Tabla 2 muestra variación por repositorio/modelo y reporta que GPT-4-0125 obtiene los mejores resultados de identificación de parámetros en los casos presentados. El artículo también discute longitud de prompts y costes de tokens; las cifras no se reprodujeron aquí. (PDF local, evaluación, p. física 6 / impresa 441; detalles, p. 11 / impresa 446).

## Relación acotada con la disertación

Los documentos se generan y vinculan a componentes del repositorio mediante metadatos y rutas; la implementación reportada se centra en Python. Esto es relevante como generación documental asociada al código, pero no evalúa selección de documentación según requisitos ni su efecto en Pass@1/API F1.

## Evidencia y pendientes

| Afirmación | Localizador |
|---|---|
| Objetivo, framework y código anunciado | Abstract, p. física 1 / impresa 436 |
| Análisis global, generación y actualización | Fig. 2, p. física 2 / impresa 437 |
| AST, árbol y relaciones de referencia | Método, p. física 3 / impresa 438 |
| Evaluación de parámetros | Tabla 2 y texto asociado, p. física 6 / impresa 441 |
| Restricción a Python y revisión humana | Limitaciones, p. física 7 / impresa 442 |
| Chat with Repo y recuperación de documentación | Apéndice, p. física 25 / impresa 460 |

**Pendiente:** verificar el repositorio y la licencia directamente; no asumir que el artefacto actual reproduce exactamente la versión del paper.
