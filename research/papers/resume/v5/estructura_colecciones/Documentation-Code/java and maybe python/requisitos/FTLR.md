# Improving Traceability Link Recovery Using Fine-grained Requirements-to-Code Relations

## Identidad
- **paper_id:** `FTLR`.
- **Autores:** Tobias Hey, Fei Chen, Sebastian Weigelt y Walter F. Tichy.
- **Año/venue:** ICSME 2021. DOI `10.1109/ICSME52107.2021.00008`; 11 páginas en la copia local.
- **Fuente:** [PDF local](../../../../../../pdf/Documentation-Code/java%20and%20maybe%20python/requisitos/FTLR.pdf); [texto extraído](../../../../../../text/v5/estructura_colecciones/Documentation-Code/java%20and%20maybe%20python/requisitos/FTLR.md).
- **Cobertura:** lectura selectiva de la extracción PyMuPDF de método, datasets y resultados; texto y figuras no cotejados visualmente.

## Pregunta y contribución
FTLR (*Fine-grained Traceability Link Recovery*) recupera enlaces requisito→clase mediante relaciones más finas entre oraciones de requisitos y métodos.

## Método
- Usa embeddings fastText y Word Mover's Distance para comparar segmentos de requisito con métodos.
- Agrega similitudes según estructura de casos de uso y código; incorpora opcionalmente comentarios de método y dependencias de llamadas, y combina candidatos mediante votación por umbrales.
- Requiere análisis estático del código para obtener relaciones de llamada.

## Evaluación
- Usa eTour, iTrust, SMOS y eAnci para análisis de variantes. La comparación con otros métodos se informa para eTour, iTrust y SMOS.
- La evaluación limita los artefactos objetivo de iTrust a Java (excluye JSP); los proyectos evaluados son de código Java. Los textos/identificadores de algunos datasets fueron traducidos para mantener consistencia lingüística, por lo que esto no demuestra soporte multilingüe listo para usar.
- La configuración con información de plantilla de caso de uso, comentarios y dependencias obtiene los mejores resultados promedio de las variantes; el aporte de cada fuente cambia por proyecto. En comparación con métodos no supervisados, FTLR logra mayor F1 en dos de los tres proyectos comparados.

## Relación con nuestra tesis
Es un baseline/método clásico de TLR requisito→código, no un asociador de documentación con APIs. Sus resultados y requisitos (plantillas, comentarios y análisis de llamadas) no se trasladan automáticamente a enlaces documento→API.

## Evidencia
| Afirmación | Fuente/archivo | Sección/página PDF física | Tipo |
|---|---|---|---|
| Objetivo, fastText y similitud fina | PDF/texto local | Abstract y §§III–IV, pp. 1–5 | Método informado |
| Datasets y restricciones lingüísticas | PDF/texto local | §V-A, pp. 6–7 | Configuración informada |
| Comparación de variantes | PDF/texto local | §VI-A, pp. 7–8 | Resultados informados |
| Comparación con trabajos previos | PDF/texto local | §VI-C, pp. 9–10 | Resultados informados |

## Pendientes
Cotejar visualmente tablas y cifras exactas antes de citarlas; validar el contenido y la disponibilidad actuales del paquete de artefactos anunciado por los autores.
