# A GraphRAG-Based Dual-Path Structural Diffusion Retrieval Framework for Requirement-Code Traceability Link Recovery

## Identidad
- **paper_id:** provisional `DSDR`.
- **Autores:** Zhiqi Zhao y Xiaoliang Xu.
- **Año/venue:** *Information* 17(6), artículo 541 (2026). DOI `10.3390/info17060541`; PDF de 28 páginas.
- **Fuente:** [PDF local](../../../../../../pdf/Documentation-Code/both/requisitos/DSDR.pdf); [texto extraído](../../../../../../text/v5/estructura_colecciones/Documentation-Code/both/requisitos/DSDR.md).
- **Cobertura:** lectura selectiva de la extracción automática PyMuPDF, incluyendo método, configuración, resultados, discusión y conclusión; no cotejada visualmente.

## Pregunta y contribución
Propone DSDR para recuperar enlaces requisito→código en un escenario zero-shot, separando recuperación de candidatos y validación posterior por un LLM.

## Método
- Modela requisitos con tres capas (requisito, oración, entidad) y código con tres capas (clase, método, identificador).
- Conecta entidades de requisitos e identificadores mediante una matriz de similitud semántica. El grafo de código incluye contención, llamadas estáticas e herencia/implementación de interfaces.
- Aplica difusión estructural en dos direcciones, con compuerta semántica y propagación PPR, para ordenar clases candidatas; extrae caminos de evidencia y los entrega a un LLM validador.
- La salida evaluada es enlace requisito–clase, aunque el grafo interno incluye métodos e identificadores.

## Evaluación
- Cinco tareas: SMOS, eTour, iTrust, Dronology RE y Dronology DD. El código de SMOS y de eTour/iTrust es Java; ambas tareas Dronology incluyen Java y Python. SMOS contiene requisitos e identificadores en italiano.
- Usa enlaces publicados como gold standard, salida a nivel de clase y Top-20 candidatos. Reporta precisión, recall, F1 y F2 promediados por requisito.
- En la comparación recuperador-only, DSDR informa mayor recall que LiSSA sin LLM en las cinco tareas y el mejor resultado de esa comparación en cuatro. Con GPT-4o informa mayor precisión que LiSSA con GPT-4o, pero el balance precisión–recall varía por proyecto; no implica superioridad uniforme.

## Artefactos y límites
- El artículo indica que el código experimental está disponible bajo solicitud; no se verificó un paquete de replicación ni se ejecutó el método.
- Es evidencia para TLR requisito→código, no para vínculo documento→API ni para generación/selección de documentación.
- Los resultados se basan en benchmarks con granularidad clase; el propio artículo señala el predominio de Java y deja proyectos industriales mayores y granularidad método como trabajo futuro.

## Evidencia
| Afirmación | Fuente/archivo | Sección/página PDF física | Tipo |
|---|---|---|---|
| Objetivo y resumen del método | PDF/texto local | Abstract, p. 1 | Afirmación de los autores |
| Grafos, puente semántico y difusión | PDF/texto local | §3, pp. 4–13 | Método informado |
| Datasets y métricas | PDF/texto local | §§3.4.1–3.4.2, pp. 13–14 | Configuración informada |
| Resultados y ablations | PDF/texto local | §§4.1–4.2, pp. 16–20 | Resultados informados |
| Limitaciones | PDF/texto local | §5.2, pp. 23–24 | Limitaciones informadas |
| Conclusiones | PDF/texto local | §6, p. 24 | Afirmación de los autores |

## Pendientes
Verificar visualmente tablas/figuras si se citan cifras; comprobar acceso al código y condiciones de ejecución antes de afirmar reproducibilidad.
