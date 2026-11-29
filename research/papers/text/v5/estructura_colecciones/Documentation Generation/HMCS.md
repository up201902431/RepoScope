# HMCS — nota de lectura

- **Título:** *Commenting Higher-level Code Unit: Full Code, Reduced Code, or Hierarchical Code Summarization*.
- **Autores:** Weisong Sun, Yiran Zhang, Jie Zhu, Zhihui Wang, Chunrong Fang, Yonglong Zhang, Yebo Feng, Jiangping Huang, Xingya Wang, Zhi Jin y Yang Liu.
- **Versión/venue:** pendientes de cotejo con metadatos formales; el PDF local contiene 23 páginas físicas.
- **Fuente:** edición local de 23 páginas físicas; el PDF, la extracción completa y las páginas PNG no se incluyen en este commit.
- **Cobertura:** abstract, estrategias, dataset, tablas de resultados y limitaciones seleccionadas (pp. físicas 1, 5, 7, 11, 13, 17 y 20–21); lectura parcial.

> Nota analítica propia; no es transcripción del artículo.

## Problema y contribución

HMCS estudia resúmenes/comentarios de unidades mayores que métodos individuales: archivos y módulos. Compara estrategias de código completo, código reducido y resumen jerárquico para enfrentar límites de contexto y coste. (PDF local, abstract, p. física 1; esquemas, pp. 5–6).

## Método

La evaluación utiliza diez proyectos Java y tres modelos (GPT-4, CodeLlama y CodeGemma). Para archivo compara full-code (FFCS), reduced-code (RFCS) y variantes jerárquicas; para módulo compara full-module (FMCS), reduced-module (RMCS) y HMCS. El código reducido elimina cuerpos de métodos y mantiene firmas, declaraciones e imports. (PDF local, Tabla 1, p. 7; estrategia reducida, p. 20).

## Evaluación reportada

En la evaluación de calidad de archivos, la media de FFCS es 4,464 frente a 3,399 para RFCS y 3,330 para una variante jerárquica. Para módulos, la media de HMCS es 3,514, por encima de FMCS (2,757) y RMCS (3,204). El estudio también compara juicios GPT-4 y humanos; informa correlaciones distintas según estrategia y nivel. (PDF local, Tablas 2–3, pp. físicas 11 y 13; Tabla 5, p. 17).

## Límites y relación con la disertación

Los autores indican que “información clave” en código reducido no está definida de manera única; en el experimento se eliminan cuerpos de métodos. La evidencia es de resumen de Java a nivel archivo/módulo, no de selección de documentos por requisito ni de generación de funciones. (PDF local, p. 20).

## Evidencia y pendientes

| Afirmación | Localizador |
|---|---|
| Problema y estrategias comparadas | Abstract, p. física 1 |
| Dataset de diez proyectos | Tabla 1, p. física 7 |
| Comparación en archivo | Tabla 2, p. física 11 |
| Comparación en módulo | Tablas 3–4, p. física 13 |
| Juicio humano/LLM | Tabla 5, p. física 17 |
| Definición operacional y limitación de reducción | Discusión, p. física 20 |

**Pendiente:** confirmar versión/venue del PDF y detalles de muestreo y evaluación antes de transcribir cifras a un análisis comparativo.
