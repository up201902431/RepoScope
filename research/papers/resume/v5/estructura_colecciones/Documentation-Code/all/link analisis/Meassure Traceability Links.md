# Towards Leveraging Fine-Grained Dependencies to Check Requirements Traceability Correctness

## Identidad
- **Autores:** Anamaria-Roberta Preda, Christoph Mayr-Dorn, Atif Mashkoor, Wesley K. G. Assunção y Alexander Egyed.
- **Año/venue:** ICSE-Companion 2024, 2 páginas. DOI `10.1145/3639478.3643091`.
- **Fuente:** [PDF local](../../../../../../pdf/Documentation-Code/all/link%20analisis/Meassure%20Traceability%20Links.pdf); [texto extraído](../../../../../../text/v5/estructura_colecciones/Documentation-Code/all/link%20analisis/Meassure%20Traceability%20Links.md).
- **Cobertura:** lectura de las dos páginas extraídas con PyMuPDF; sin cotejo visual manual.

## Pregunta y contribución
Estudia cómo comprobar la corrección de enlaces requisito→método que ya existen. No propone recuperar enlaces desde cero ni generar documentación.

## Método
- Extrae relaciones de llamada entre métodos (caller/callee) y la clase que contiene cada método.
- Usa firmas de métodos, similitud coseno de representaciones BERT o TF-IDF y un clasificador Random Forest para clasificar cada par como enlace verdadero o falso.
- La unidad de evaluación es el par requisito–método; los autores presentan la comprobación como una etapa para detectar trazas incorrectas.

## Evaluación
- Cuatro sistemas: Chess (2.925 pares), Gantt (23.509), iTrust (7.480) y JHotDraw (12.658).
- La Tabla 1 informa para la clase positiva **T** F1 de `0.78` con TF-IDF+RF y `0.69` con BERT+RF; las métricas de las clases T/N aparecen separadas.
- El texto menciona tanto validación cruzada de 10 pliegues como una partición 70/30 de entrenamiento/prueba. Esta descripción requiere cotejo visual/consulta a los autores antes de reproducir el protocolo.

## Relación con nuestra tesis
Es un trabajo adyacente sobre **validación de enlaces requisito–código ya existentes**, con granularidad de método. No asocia documentación con APIs ni selecciona documentación según requisitos.

## Evidencia
| Afirmación | Fuente/archivo | Sección/página PDF física | Tipo |
|---|---|---|---|
| Objetivo y contribución | PDF/texto local | Abstract, p. 1 | Afirmación de los autores |
| Rasgos de llamadas y clasificador | PDF/texto local | §2, pp. 1–2 | Método informado |
| Proyectos y resultados por clase | PDF/texto local | §2 y Tabla 1, p. 2 | Configuración/resultados informados |
| Inconsistencia en el protocolo descrito | PDF/texto local | §2, pp. 1–2 | Pendiente de cotejo |

## Pendientes
Cotejar visualmente la Tabla 1 y aclarar la descripción de partición/validación antes de utilizar métricas o reproducir resultados.
