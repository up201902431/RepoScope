# SARV: Structure-Aware Retrieval and Multi-Agent Verification for Software Traceability

## Identidad
- **paper_id:** provisional alias `SARV`; not yet registered in the shared catalog.
- **Título:** *SARV: Structure-Aware Retrieval and Multi-Agent Verification for Software Traceability*.
- **Autores:** Tongjia Ma, Yuan Huang, Ziwei Lei, Chen Ling, Yanfei Lv y Huihong He.
- **Año/venue:** 2026 International Joint Conference on Neural Networks (IJCNN 2026), as printed in the paper. DOI `10.1109/IJCNN69854.2026.11728593` appears in the repository PDF metadata; publication metadata was not independently checked.
- **Fuente/procedencia:** repository PDF `research/papers/pdf/Documentation-Code/both/requisitos/SARV.pdf` is eight pages but its prior inspection reported blank rendering and a zlib decompression error. The user-provided `SARV.docx` was rendered locally with LibreOffice to an eight-page PDF; page images are in `research/papers/images/v5/estructura_colecciones/Documentation-Code/both/requisitos/SARV/`, and OCR text is in `research/papers/text/v5/estructura_colecciones/Documentation-Code/both/requisitos/SARV.md`.
- **Cobertura:** all eight rendered pages were OCRed and visually checked. Page references below are physical pages in the locally rendered PDF; no printed page numbers were visible.
- **Grupo/etiquetas:** current folder `Documentation-Code/both/requisitos`; classification was not reassessed in this task.

## Pregunta y contribución
The paper proposes SARV for requirement-to-code traceability link recovery (TLR). It separates candidate generation from link verification: a structure-aware hybrid retrieval stage proposes links, then two collaborating agents review candidate decisions using code-structure context.

## Método
- **Preprocessing and representation:** an LLM maps requirements and code snippets into four semantic dimensions: core functionality, key entities, operational process, and business context. It also assigns adaptive dimension weights.
- **Candidate retrieval:** weighted embedding similarity is combined with normalized BM25. A threshold produces initial candidates, which are expanded through propagation over a code dependency graph.
- **Verification context:** lightweight static analysis supplies callers and callees/method dependencies as auxiliary natural-language evidence.
- **Agent A** proposes an initial link decision with reasoning, supporting evidence, and uncertainty. **Agent B** reviews that reasoning for functional alignment, unsupported inferences, and consistency with the code's structural role, then confirms or corrects the decision.
- **Reported configuration:** `text-embedding-3-large`; DeepSeek-V3.2 Chat for semantic parsing and Agent B; Doubao-Seed-1-6-Lite for Agent A; temperature 1.0; retrieval fusion coefficient 0.7; threshold parameter 1.2, increased to 2.5 for Dronology DD; graph top-k 3 and propagation coefficient 0.3. These settings are reported by the paper, not reproduced here.

## Documentos y arquitectura
The task is requirement-to-code TLR. Requirements and code are transformed into internal natural-language semantic representations, and code dependencies/call relationships inform retrieval and verification. The method does **not** generate human documentation, API documentation, architecture models, or diagrams; code dependency context should not be equated with an architectural model.

## Evaluación
- **Datasets reported:** SMOS (67 requirements, 100 code artifacts, 1,044 links); eTour (58, 116, 308); iTrust (131, 226, 286); Dronology RE→Code (99, 423, 602); Dronology DD→Code (211, 423, 740). SMOS uses Italian requirements; the others use English. Dronology code is Java/Python; the other listed code is Java.
- **Metrics:** Precision, Recall, F1, and F2; F1 is described as primary for fully automated TLR and F2 as additionally reported where recall coverage is emphasized.
- **Baselines:** internal R1 (unstructured retrieval), R2 (structure-aware retrieval), Agent A, and full SARV/Agent B; external VSM, LSI, COMET, FTLR, RARTG, and LiSSA.
- **Results reported by the paper:** weighted-average F1 rises from 0.199 for R1 to 0.233 for R2 and 0.394 for full SARV. R2 is reported to reduce the candidate search space by 59.6%–94.7%. Agent B correctly filters 9,891 of 10,440 rejected candidates (94.74% accuracy). The authors report a Wilcoxon signed-rank test with `p < 0.05`.
- Some external baseline results are taken from earlier papers or replication packages rather than rerun uniformly; COMET is not reported for Dronology. Comparisons therefore have a cross-study comparability caveat.

## Artefactos
The article describes multiple public datasets, but no official code or replication package was checked in this task. No code, benchmark, or result was executed or independently reproduced.

## Relación con nuestra tesis
SARV is relevant as an adjacent requirements-to-code traceability approach. Its structure-aware candidate generation and second-agent review may inform candidate retrieval and verification design. It does not address the thesis's specific document-to-API linkage or requirement-guided selection of human/generated API documentation, and it does not generate documentation; those differences limit direct transfer.

## Riesgos
- The reported task and datasets concern requirement-to-code links; results do not establish effectiveness for documentation-to-API links or document selection.
- Candidate recall constrains downstream verification; the reported threshold is manually adjusted for Dronology DD.
- The paper reports inference across multiple LLMs but no execution was verified here. Cost, latency, model/API availability, and artifact reproducibility remain unchecked.
- Cross-study external baseline results may not share identical implementations or evaluation conditions.

## Evidencia
| Afirmación | Fuente/archivo | Sección/página física del PDF renderizado | Tipo |
|---|---|---|---|
| Problem, separation of retrieval and verification, and claimed contribution | User-provided `SARV.docx`; OCR at `research/papers/text/v5/estructura_colecciones/Documentation-Code/both/requisitos/SARV.md` | Abstract, p. 1 | Claim by authors |
| Semantic dimensions, hybrid retrieval, and dependency propagation | Same source | §III-A, pp. 2–4 | Method reported by authors |
| Auxiliary information and dual-agent review | Same source | §III-B, pp. 4–5 | Method reported by authors |
| Datasets, metrics, and model configuration | Same source | §§IV-A–IV-C, pp. 5–6 | Setup reported by authors |
| Weighted F1, candidate-space reduction, correction accuracy, and significance | Same source | §IV-E and Tables II/IV, pp. 6–7 | Results reported by authors |
| Scope of future work | Same source | §V, p. 7 | Authors' stated future work |

## Pendientes
- Replace or repair the repository PDF with a valid source copy before treating it as the canonical readable source.
- Verify publication metadata and official code/data/replication links against the original publisher or author repository.
- Verify any exact quotation or OCR-sensitive table value against the page images before citation.
