# TAROT: Targeted Data Selection via Optimal Transport

## Identidad
- **Autores:** Lan Feng, Fan Nie, Yuejiang Liu y Alexandre Alahi.
- **Año/venue:** ICML 2025; arXiv:2412.00420v2.
- **Fuente:** [PDF local](../../../../../../pdf/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT.pdf); [texto extraído](../../../../../../text/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/TAROT.md).
- **Cobertura:** lectura selectiva de la extracción PyMuPDF; sin cotejo visual manual.

## Hallazgo de desambiguación
Este PDF **no es un método de traceability link recovery**. El TAROT de este título es un método de selección de datos de entrenamiento mediante transporte óptimo. No debe confundirse con trabajos de trazabilidad que compartan el acrónimo; no se modifica la clasificación del archivo en esta tarea.

## Pregunta y contribución
Busca seleccionar subconjuntos de datos que se alineen con una distribución objetivo, en vez de seleccionar ejemplos mediante puntuaciones de influencia aditivas.

## Método y evaluación
- Propone Whitened Feature Distance (WFD) para estimar influencia y una selección greedy basada en distancia de transporte óptimo.
- Evalúa segmentación semántica, predicción de movimiento e instruction tuning; usa mIoU, métricas de predicción de movimiento y EM/accuracy según la tarea.
- El artículo informa mejoras frente a baselines de selección en sus tareas; no evalúa enlaces entre requisitos, documentación ni código.

## Relación con nuestra tesis
No es evidencia para requisitos→código, documentación→API ni selección de documentación de repositorio. La coincidencia del acrónimo parece ser la única relación con los métodos TLR considerados.

## Evidencia
| Afirmación | Fuente/archivo | Sección/página PDF física | Tipo |
|---|---|---|---|
| Propósito y alcance | PDF/texto local | Abstract y §1, pp. 1–2 | Afirmación de los autores |
| WFD y selección OT | PDF/texto local | §3, pp. 3–4 | Método informado |
| Tareas evaluadas | PDF/texto local | §4, pp. 4–9 | Configuración informada |
| Límite del alcance respecto a trazabilidad | PDF/texto local | §§1, 3–4 | Interpretación a partir de la tarea definida |

## Pendientes
Confirmar con el usuario si este PDF estaba destinado a esta subcarpeta o si fue incluido por la coincidencia del nombre TAROT; no moverlo ni eliminarlo sin indicación.
