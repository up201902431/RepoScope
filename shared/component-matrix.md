# Matriz de componentes candidatos

Estado: taxonomía y candidatos para planificación aprobados por el usuario; no verificación de ejecución ni selección de integraciones. Los lenguajes y capacidades reportados en la matriz aportada deben cotejarse en las fuentes originales.

| Componente | Papel | No confundir con | Fuente para verificar |
|---|---|---|---|
| RepoDocsAgent (RepoMind) | API-Doc, File-Doc y Module-Doc desde código y contexto | Solo documentación de firmas | RepoMind, sección 3.2 |
| CodeWiki (FSoft-AI4Code) | Documentación global y diagramas de repositorio | Todos los productos llamados CodeWiki; modelo automáticamente compatible con TransArC | Repositorio oficial y paper CodeWiki |
| SemArc | Recuperación de estructura arquitectónica apoyada en dependencias y semántica | Generador idéntico a CodeWiki | ChangeWiki 3.3.1 y artículo SemArc |
| ChangeWiki | Resúmenes jerárquicos de cambios entre dos versiones e historia | Documentación exhaustiva de una sola versión o seguimiento automático de cambios en documentos humanos | ChangeWiki 3.1–3.4 y 6.3 |
| KDM | Metamodelo/representación de conocimiento del software | IA que redacta arquitectura | TransArC 4.1.1 y especificación KDM |
| ArDoCo | Texto arquitectónico ↔ modelo arquitectónico existente | Generación texto→imagen | Paper TransArC 3 y 4.2 |
| ArCoTL | Modelo arquitectónico estructurado ↔ código | Análisis directo de PNG/JPG | Paper TransArC 4.1 |
| TransArC | Composición texto↔modelo↔código | Herramienta llamada TLR | Paper TransArC 4.2 |
| TAROT / FTLR | Recuperación requisitos↔código | Método ya validado requisito↔documento arbitrario | Papers originales; TransArC 2 y 5.3 |
| IRBM | Enfoque híbrido requisitos↔código a estudiar | Filtro documental directamente equivalente | A Hybrid Approach Combining IR and LLMs for TLR |
| ArtifactSync | Impacto de cambios y mantenimiento de consistencia entre artefactos | Generador inicial equivalente a RepoDocsAgent | ArtifactSync 2 y 6 |
| RepoAgent / DeepWiki-Open | Alternativas documentales opcionales | Dependencias seleccionadas | Fuentes originales por revisar |
| ARTEMIS | Papel exacto pendiente de lectura del material | Clasificación automática por nombre | Paper original disponible |

## Inventario documental del plan aportado

La clasificación siguiente refleja las alternativas organizadas por el usuario. No convierte cada herramienta en requisito ni valida por sí sola el lenguaje, repositorio o artefacto indicado.

| Tipo de salida | Candidatos indicados | Estado/uso en la tesis |
|---|---|---|
| Técnica: API-Doc, File-Doc y Module-Doc | RepoDocsAgent (RepoMind); RepoAgent, CodeDocAgent, HMCS, Agent4cs, CodeWiki | RepoDocsAgent sigue como opción por API; CodeDoc es alternativa a evaluar. Cobertura por herramienta/tipo y lenguajes por verificar |
| Docstrings / Javadoc / documentación de función, método o clase | DocAgent; CodeDoc; Automated and Context-Aware Code Documentation | Comparadores por granularidad; no equivalen a documentación documental/requisito independiente |
| Funcional: features, épicas, user stories y enlaces a código | RepoSummary, FeatX, HGEN | Candidatos funcionales; validar si la salida sirve al objetivo de generación y su procedencia |
| Resúmenes jerárquicos | Agent4cs; HMCS; Hierarchical Repository-Level Code Summarization | Alternativas de agregación por niveles, no un único componente equivalente |
| Holística / arquitectura | CodeWiki; RepoXray; LEDGE | Distinguir documentación, modelo/estructura y análisis; comprobar formatos e ingestión |
| README / onboarding | RMGenie | Candidato distinto de documentación técnica por API |
| Seguridad | RepoXray | Línea de salida específica, no sustituye el generador funcional |
| Cambios entre versiones | ChangeWiki; ArtifactSync | Opción temporal separada del flujo mínimo; generación de resúmenes y mantenimiento de consistencia son tareas distintas |

La tabla de planificación agrupa varias herramientas por Python, Java, ambos o lenguaje no declarado. Mantener esas etiquetas como reportadas por el usuario hasta verificarlas en fichas/papers; la disponibilidad de código tampoco prueba que se haya ejecutado.

## Regla de selección para documentación generada por IA

Para documentos generados por IA, el sistema elegido debe producir también el vínculo explícito con la entidad de código. No se combinará un generador documental con una herramienta/IA separada para recuperar asociaciones de su salida. RepoDocsAgent es el ejemplo de referencia, no prueba automática de que cualquier otra salida cumpla el criterio.

Esta regla no excluye asociadores independientes para documentación preexistente o humana. En la matriz, distinguir para cada candidato:
- genera documentación;
- emite enlaces/procedencia documento-código dentro del mismo sistema;
- unidad enlazada (API, archivo, módulo, feature u otra);
- asociación directa, transitiva o solo procedencia estructural;
- cobertura y lenguaje efectivamente demostrados.

## Hechos relevantes y límites de la evidencia
TransArC: representación de componentes, interfaces y firmas; implementación descrita para UML/PCM y Java/Bash. No asumir que un Mermaid generado sirve como entrada.
ChangeWiki: evaluación en C/C++; extensión a otros lenguajes pendiente según paper. Comprobar adaptadores antes de usar con Python.
SemArc: aquí se conoce por su uso en ChangeWiki; falta revisar directamente su paper/implementación.
No se eligió generador texto→modelo/diagrama compatible. Una visualización no es requisito automático para enriquecer prompts con texto.

## Fuentes locales sugeridas
RepoMind.pdf; TLR_Recovering-Trace-Links-Between-Software-Documentation-And-Code.pdf; ChangeWiki.pdf; ArtifactSync.pdf; IRBM_A-Hybrid-Approach-Combining-Information-Retrieval-and-Large-Language-Models-for-Traceability-Link-Recovery.pdf.
Las rutas exactas se completan tras inventario. No usar IDs internos de otra plataforma como referencias bibliográficas.
