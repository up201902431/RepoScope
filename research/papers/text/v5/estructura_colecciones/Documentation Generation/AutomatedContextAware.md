# Automated and Context-Aware Code Documentation — nota de lectura

- **Título:** *Automated and Context-Aware Code Documentation Leveraging Advanced LLMs*.
- **Autores:** Swapnil Sharma Sarker y Tanzina Taher Ifty.
- **Año/venue/identificador:** no verificados en las páginas revisadas del PDF.
- **Fuente:** edición local de 13 páginas físicas; el PDF, la extracción completa y las páginas PNG no se incluyen en este commit.
- **Cobertura:** portada/abstract, secciones y tablas seleccionadas sobre dataset, modelos, resultados y limitaciones (pp. físicas 1, 3–5, 8–9 y 13); lectura parcial.

> Nota analítica propia; no es transcripción del artículo.

## Problema y contribución

El trabajo estudia generación automática de Javadoc contextual, diferenciándola del resumen de código genérico. Presenta un dataset con información estructural y semántica del código Java y evalúa modelos abiertos en configuraciones zero-shot, few-shot y fine-tuned. (PDF local, abstract, p. física 1).

## Método

El dataset se construyó desde diez repositorios Java públicos. El proceso identifica archivos con comentarios Javadoc existentes y extrae pares código-documentación junto con contexto, como clase y paquete; el artículo informa aproximadamente 5.128 entradas iniciales. Se entrenan/evalúan cinco modelos abiertos: LLaMA 3.1, Gemma 2, Phi 3, Mistral y Qwen 2.5. (PDF local, Tabla 1 y descripción del dataset, p. física 4; modelos, p. 5).

## Evaluación reportada y cautelas

La Tabla 4 presenta BLEU y variantes ROUGE para las configuraciones evaluadas. Para LLaMA-3.1-8B fine-tuned muestra BLEU 0,6606, ROUGE-1 0,9301, ROUGE-2 0,7213, ROUGE-L 0,8125 y ROUGE-Lsum 0,8279. El abstract caracteriza a LLaMA 3.1 como un candidato consistente; estas cifras son resultados del paper, no una reproducción. (PDF local, abstract, p. 1; Tabla 4, p. 8).

Como el dataset se deriva de documentación ya presente en los repositorios, la lectura aquí no verifica particiones ni descarta fuga entre ejemplos. El paper señala la revisión humana como necesaria y reconoce el riesgo de sesgos heredados de los datos de entrenamiento. (PDF local, pp. físicas 4, 9).

## Relación acotada con la disertación

Es antecedente de documentación API generada desde código Java con contexto local. No estudia recuperar documentación existente ni seleccionar documentos de APIs según un requisito de generación.

## Evidencia y pendientes

| Afirmación | Localizador |
|---|---|
| Objetivo Javadoc y modelos | Abstract, p. física 1 |
| Repositorios Java y construcción del dataset | Tabla 1 y texto asociado, p. física 4 |
| Modelos fine-tuned | §3.2, p. física 5 |
| Métricas y valores de LLaMA-3.1-8B | Tabla 4, p. física 8 |
| Revisión humana y sesgo | p. física 9 |

**Pendiente:** verificar identificador bibliográfico, código/dataset anunciados en el artículo, particiones de evaluación y detalles de reproducibilidad.
