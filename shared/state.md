# Estado

Actualizado el 2026-11-29. Este resumen consolida hechos revisados y decisiones explícitamente aprobadas por el usuario; no autoriza ejecutar experimentos ni afirma resultados no verificados.

## Contexto y decisiones vigentes
- RepoScope sigue siendo el baseline principal previamente decidido. La reproducción fue informada por el usuario, pero aún falta enlazar evidencia local, commit y comandos.
- La comparación central mantiene fijas tarea, modelo, parámetros y APIs recuperadas: baseline frente a baseline + módulo documental.
- El usuario confirmó que la unidad objetivo de generación es una función individual, no una implementación repository-level de varios archivos. Por esa diferencia de granularidad, TraceDev no es un candidato directo para la tarea central; los benchmarks, tareas concretas, contexto de APIs y harness siguen pendientes.
- El foco aprobado es documentación explícitamente vinculada a APIs recuperadas y seleccionada según el requisito para enriquecer generación. La generación, enlaces de arquitectura/evolución, benchmarks adicionales y demás componentes del pipeline siguen siendo alcance candidato, no integraciones obligatorias.
- El usuario confirmó como válidas sus decisiones recogidas en los workbooks, el Gantt y el mapa mental adjuntos. D-009–D-012 registran CodeWizard como sistema de trabajo, RepoScope como baseline, tres estratos de disponibilidad documental y la dirección de evaluación. `research/reports/documentation-pipeline-decisions.md` conserva la transcripción y límites.
- D-013 añade una restricción vigente: para documentación generada por IA, elegir solo un sistema que genere también el vínculo explícito con el código; no encadenar generador y asociador separado. Los asociadores independientes siguen siendo candidatos para documentación preexistente/humana.
- El pipeline distingue proyectos sin documentación, parcialmente documentados y con documentación completa: generar, completar solo tipos faltantes o reutilizar, respectivamente. Filtros por requisito, política multi-API y trazabilidad temporal permanecen como opciones/cuestionamientos.
- RQ1 se orienta a Pass@1; RQ2 a reutilización de APIs, con A3-RepoEval P/R/F1, DevEval Recall@k y RepoExec DIR como medidas a cotejar, no equivalentes. El protocolo operativo sigue abierto.
- El Gantt plantea etapas de investigación documental, asociación, piloto RepoScope, POC de CodeWizard y posterior combinación/dataset completo. Sus años/fechas requieren aclaración y ninguna etapa se registra como ejecutada.
- Consultar `thesis-brief.md`, `decisions.md`, `pipeline.md` y `evaluation-protocol.md` para el alcance y las cuestiones metodológicas pendientes.

## Progreso del corpus y de lectura
- En la conversación se completaron fichas para 91 rutas locales Markdown/PDF, correspondientes a 88 obras canónicas y 3 alias. Esto no equivale a importar ni aprobar entradas del catálogo compartido.
- Se detectaron fuentes/documentos y candidatos de distintos grupos; persiste cobertura incompleta de cotejo visual.
- A solicitud del usuario, LiSSA y TRIAD quedan en `Documentation-Code/primary`; sus PDF, texto extraído, imágenes y fichas se alinearon a esa ruta. Esto registra la ubicación/clasificación indicada, no una nueva decisión científica.
- Rutas de fichas de candidatos revisados:
  - `research/papers/resume/v5/estructura_colecciones/Documentation-Code/probably both/fuente and intermedio/TRAID.md`
  - `research/papers/resume/v5/estructura_colecciones/Documentation-Code/probably both/texto documental general/LiSSA.md`
  - `research/papers/resume/v5/estructura_colecciones/Documentation-Code/primary/Preserving Model-to-Code Traceability During LLM-Based Code Generation.md`
  - `research/papers/resume/v5/estructura_colecciones/Same Solution/secondary/cocogen.md`

## Hallazgos de literatura consolidados (no son decisiones de integración)
- TRAID (ficha local `TRAID.md`) infiere trazas source/intermediate/target, incluido requisito→diseño→código; no genera artefactos.
- LiSSA recupera enlaces entre documentación arquitectónica y código, y entre requisitos y código mediante RAG. No genera documentación ni resuelve la cadena API→documento→requisito.
- CoCoGen genera código con contexto estructural y feedback iterativo del compilador. Usa docstrings existentes como atributos semánticos, pero no genera documentación ni evalúa asociación documental.
- *Preserving Model-to-Code Traceability During LLM-Based Code Generation* enlaza modelos XMI de UML con features de Java/Python por atribución durante generación y teacher forcing; no trata enlaces documentación↔API.
- *FeatX: Editing Software by Editing Features for Repository-Level Code Evolution* (paper_id provisional `FeatX`, arXiv:2606.31206) propone artefactos funcionales tipo backlog a partir del código: una jerarquía Epic–Feature inspirada en Agile/Scrum, con user stories y entidades de código de apoyo, basada en clusters de archivos/funciones y descripciones generadas por LLM (fuente `research/papers/text/v5/estructura_colecciones/Documentation-Code/fourth/FeatX.md`, §§2.1.1–2.1.2, PDF física p. 2); es evidencia de requisitos-like derivados del código, no de un SRS completo validado con stakeholders y criterios de aceptación.
- *RepoSummary: Feature-Oriented Summarization and Documentation Generation for Code Repositories* (arXiv:2510.11039v1) también convierte clusters de métodos en features funcionales y epics enlazados a métodos/archivos, y solicita descripción, workflow y restricciones no funcionales (fuente `research/papers/text/v5/estructura_colecciones/Documentation-Code/fourth/repoSummary.md`, §§3.1–3.4, PDF pp. 6–9; paginación local no cotejada visualmente); es análogo y code-linked, pero no se declara un documento formal de requisitos.
- No confundirlos con RepoMind, que genera documentación técnica API-Doc/File-Doc/Module-Doc (ficha `research/papers/resume/v5/estructura_colecciones/Same Solution/primary/RepoMind.md`, «Método» y «Documentos y arquitectura»), ni con LiSSA/TRIAD, que recuperan enlaces para artefactos o documentos existentes en vez de generar esos documentos (fichas `research/papers/resume/v5/estructura_colecciones/Documentation-Code/probably both/texto documental general/LiSSA.md` y `research/papers/resume/v5/estructura_colecciones/Documentation-Code/probably both/fuente and intermedio/TRAID.md`).
- Estos hallazgos delimitan comparaciones y no implican integrar herramientas ni modificar la clasificación del corpus.

## Resumen de conversación externa recibido
- El usuario aportó `resumen_23h.pdf`, resumen de una conversación con otra IA sobre generación documental y trazabilidad. Se conserva como contexto de investigación; no es evidencia primaria y sus afirmaciones no se importan como hechos verificados.
- El documento refuerza una distinción útil: procedencia por construcción de documentación generada (p. ej., RepoMind, CodeDoc, RepoSummary o FeatX) no equivale a recuperar trazas desde documentación preexistente. También identifica como brecha de interés el enlace de fragmentos documentales a APIs recuperadas y seleccionadas según el requisito; gran parte de los trabajos citados evalúa granularidades más gruesas o tareas distintas.
- Propone revisar candidatos y comparadores adicionales (HMCS/HGEN, CodeDocAgent, LEDGE, SARV, entre otros), además de comprobar lenguajes, repositorios y resultados atribuidos a CodeWiki, RepoXray y TransArC. Estos datos quedan pendientes de cotejo con los papers/artefactos originales; véase `open-questions.md`.
- El PDF describe como decisiones de la otra conversación usar TransArC como referencia central de enlaces y no usar TAROT/FTLR como baseline principal doc→código. No se adoptan aquí como decisiones del usuario: siguen vigentes D-001/D-002 y el estado candidato de P-006 en `decisions.md` hasta una aprobación expresa. El nombre TAROT debe desambiguarse por título y tarea, pues puede referirse a trabajos distintos.

## CoCoGen: evidencia local y límites
- PDF local: `research/papers/pdf/Same Solution/secondary/cocogen.pdf`.
- Texto extraído: `research/papers/text/v5/estructura_colecciones/Same Solution/secondary/cocogen.md`; se rasterizaron 18 páginas PNG en `research/papers/images/v5/estructura_colecciones/Same Solution/secondary/cocogen/`.
- Ficha: `research/papers/resume/v5/estructura_colecciones/Same Solution/secondary/cocogen.md`.
- Según la ficha, se leyó el texto principal de páginas físicas 1–9 y se cotejaron visualmente 1, 3–7, 9 y 13. El resto no se auditó visualmente en su totalidad. DOI/primera fecha pública y artefactos oficiales siguen pendientes; no se ejecutó código ni benchmark.

## No afirmar como realizado
- Por solicitud, se creó `shared/documentation-tools-matrix.xlsx` con tres tablas (generación, asociación y flujos). Resume candidatos, evidencia y pendientes; no aprueba selección ni integración.
- El catálogo canónico no se ha importado/actualizado en esta sesión; la clasificación existente no se ha cambiado.
- No se ha seleccionado ni integrado un generador, enlazador o selector; tampoco se ha cerrado protocolo, presupuesto o subconjunto final.
- No se ha iniciado experimento ni se han validado implementaciones. La reproducción de RepoScope continúa sin evidencia local enlazada.

## Próxima acción
Resolver los pendientes de `open-questions.md`, especialmente calendario, selección de métricas y criterio por estrato documental. Cotejar lenguajes/artefactos de candidatos en los papers antes de declararlos compatibles. Para cerrar la lectura de CoCoGen, verificar identificadores y artefactos y ampliar cotejo visual solo si hacen falta afirmaciones de páginas no revisadas. Después, enlazar evidencia de reproducción solo con los datos locales disponibles.

## Cierre de sesiones
Registrar fecha, alcance, evidencia, cambios autorizados, decisiones realmente aprobadas, bloqueos y próxima acción. No duplicar todo el chat ni incluir secretos.

## Mantenimiento de registros compartidos
Actualizar proactivamente `shared/` cuando haya hechos verificados o acuerdos ya aprobados que cambien el estado del proyecto, sin pedir una instrucción separada para cada edición o ruta. Distinguir hechos, interpretaciones, propuestas y pendientes. No tratar ideas exploratorias como aprobación: nuevas decisiones o cambios de alcance, clasificación, protocolo o baseline siguen requiriendo aprobación expresa.
