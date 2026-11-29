# LEDGE — nota de lectura

- **Título:** *LEDGE: Leveraging Dependency Graphs for Enhanced Context-Aware Documentation Generation*.
- **Autores:** Mihir Panchal, Arnav Deo, Varad Prabhu, Prinkal Doshi, Chetashri Bhadane y Pranit Bari.
- **Publicación:** *Automated Software Engineering* 33:51 (2026), DOI [10.1007/s10515-026-00596-y](https://doi.org/10.1007/s10515-026-00596-y); publicado en línea el 3 de febrero de 2026 según la primera página.
- **Fuente:** edición local de 35 páginas físicas; el PDF, la extracción completa y las páginas PNG no se incluyen en este commit. [DOI](https://doi.org/10.1007/s10515-026-00596-y).
- **Cobertura:** abstract, problema, arquitectura, evaluación, limitaciones e implementación (pp. físicas 1, 5–16, 18, 22–24 y 27–33); lectura focalizada, no exhaustiva.

> Nota analítica propia; no es transcripción del artículo.

## Problema y contribución

LEDGE integra grafos de dependencias con LLM para producir documentación contextual y responder consultas de ingeniería de software con contexto del repositorio. Describe extracción estructural, almacenamiento de relaciones en Memgraph y recuperación híbrida mediante consultas de grafo y embeddings. (PDF local, abstract, p. física 1; §§3–4, pp. 5–12).

## Método y documentos

El sistema construye relaciones de módulos, funciones y símbolos; usa GraphRAG y recuperación de similitud para aportar contexto a documentación/respuestas. El paper discute repositorios JavaScript y menciona Tree-sitter para extraer relaciones en lenguajes como Rust; también reconoce la necesidad de parsers específicos por lenguaje. La salida combina explicaciones/documentación y respuestas a preguntas, no un modelo arquitectónico validado externamente. (PDF local, §§4.1–4.3, pp. 7–12; limitaciones, p. 27).

## Evaluación reportada

Se estudian Next.js, MobX, Turborepo, Prisma y Gatsby, contrastando documentación/respuestas con materiales existentes. LEDGE informa BERTScore F1 promedio de 0,8479; los modelos base citados obtienen 0,8691 para ChatGPT, 0,8672 para Gemma y 0,8648 para LLaMA. El artículo señala falta de comparación directa con otras herramientas automatizadas; por tanto, el resultado no establece superioridad sobre ellas. (PDF local, §§5.1–5.4, pp. 14–24).

## Límites y relación con la disertación

La extracción depende de parsers por lenguaje y de la calidad del grafo. El método genera o responde usando contexto de código y relaciones; no estudia seleccionar documentación humana o generada según un requisito para APIs recuperadas. El artículo anuncia código y datos, cuya disponibilidad y ejecución no se comprobaron. (PDF local, §6.3, p. 27; declaración de disponibilidad, p. 33).

## Evidencia

| Afirmación | Localizador |
|---|---|
| Contribución, GraphRAG y Memgraph | Abstract, p. física 1 |
| Grafo de dependencias y recuperación híbrida | §§4.1–4.3, pp. físicas 7–12 |
| Repositorios y comparación cualitativa | §5.1, pp. físicas 14–18 |
| BERTScore reportado y análisis | §§5.4.3–5.4.4, pp. físicas 22–24 |
| Dependencia de parsers por lenguaje | §6.3, p. física 27 |
| Código/datos anunciados | Data Availability, p. física 33 |

**Pendiente:** verificar artefactos, licencia y configuración; examinar visualmente tablas y figuras antes de reutilizar valores detallados.
