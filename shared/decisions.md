# Decisiones y propuestas

## D-001 — Baseline
Estado: decisión previa del usuario.
RepoScope principal; usuario informa reproducción. Pendiente evidencia local.

## D-002 — Comparación central
Estado: diseño central previo.
Mantener tareas, modelo, parámetros y APIs recuperadas. Comparar baseline y + módulo.

## D-003 — Métricas
Estado: previstas, incompletas.
Pass@1 y API Precision/Recall/F1. ACK sigue sin nombre expandido ni definición aprobada.

## D-004 — Entorno
Estado: solicitado por usuario.
Copilot Student, research/system/shared, orquestador y siete especialistas.

## P-005 — Ampliación documental
Estado: intención actual en exploración.
Documentación humana cuando exista; generación documental donde sea escasa. Definir criterio, generador y condiciones antes de ejecutar.

## P-006 — Arquitectura y evolución
Estado: candidatos, no integraciones aprobadas.
RepoDocsAgent, CodeWiki, SemArc, ChangeWiki y métodos de enlace de component-matrix.md.
Selección final, compatibilidad y alcance temporal pendientes.

## P-007 — Benchmarks y segundo baseline
Estado: plan candidato del usuario.
CoderEval/DevEval/RepoExec y posibilidad de RepoMind. No sustituye D-001 ni aprueba todos los subconjuntos.

## D-008 — Opción de documentación por API (2026-11-25)
Estado: decisión explícita del usuario, vigente por ahora.
Decisión: mantener RepoDocsAgent como opción de documentación por API. CodeDoc queda como alternativa para evaluar durante la etapa de implementación.
Alcance: no implica que CodeDoc haya sido evaluado, que RepoDocsAgent esté implementado o integrado, ni aprueba cambios metodológicos o experimentos.

## D-009 — Sistema principal y baseline (2026-11-29)
Estado: decisión explícita del usuario, vigente.
CodeWizard es el nombre de trabajo del sistema principal de la tesis; RepoScope se mantiene como baseline. El mapa mental también escribe `CodeWizzard`; usar `CodeWizard` provisionalmente, sin asumir que el nombre final está cerrado.
La comparación central de D-002 sigue manteniendo tareas, modelo, parámetros y APIs recuperadas. Esta decisión no afirma que CodeWizard esté implementado ni autoriza ejecutar experimentos.

## D-010 — Estratos por disponibilidad documental (2026-11-29)
Estado: decisión explícita del usuario, vigente.
Organizar el corpus en proyectos sin documentación, con documentación parcial/incompleta y con documentación existente completa. Generar para el primer grupo; para el segundo, crear solo los tipos faltantes; para el tercero, reutilizar la documentación existente. Mantener por proyecto y tipo la documentación y sus asociaciones con código/API.
La política para documentos que cubren varias APIs, el filtro según requisito y cualquier trazabilidad temporal siguen pendientes; la matriz los marca como problemas u opciones, no como pasos obligatorios.

## D-011 — Dirección de evaluación por RQ (2026-11-29)
Estado: dirección aprobada; selección y definiciones operativas pendientes.
RQ1 evalúa generación funcional con Pass@1. CoderEval es el primer piloto indicado en el Gantt; DevEval y los ámbitos de repositorios públicos/privados aparecen en el mapa de evaluación.
RQ2 evalúa reutilización/alineación de APIs. El material propone A3-RepoEval con precision/recall/F1, DevEval con Recall@k y RepoExec con DIR. No son métricas intercambiables: RepoExec DIR no se renombra ACK ni se equipara a API F1 sin verificar las definiciones.
El protocolo sigue bloqueando evaluación final hasta cerrar benchmarks, tareas, unidades, vacíos, agregación y estimadores.

## D-012 — Inventario de generación documental (2026-11-29)
Estado: taxonomía de planificación aprobada; candidatos, no integraciones.
Organizar candidatos por artefacto (técnico/API-File-Module, funcional/features, jerárquico, holístico/arquitectónico, onboarding/README, seguridad y evolución) y por ingestión/lenguaje reportado en la matriz del usuario. Mantener RepoDocsAgent como opción por API y CodeDoc como alternativa conforme a D-008.
Los lenguajes, repositorios, artefactos y capacidades atribuidos a cada paper requieren cotejo con las fuentes; la matriz de planificación no sustituye evidencia bibliográfica.

## D-013 — Asociación de documentación generada por IA (2026-11-29)
Estado: decisión explícita del usuario, vigente.
Si se genera documentación mediante IA, se usará únicamente un sistema que también produzca la asociación explícita entre esa documentación y el código, como RepoDocsAgent. No se encadenará un generador con otra herramienta/IA separada para recuperar los enlaces.
Esta restricción aplica a la rama de documentación generada. Para documentación preexistente/humana se pueden estudiar herramientas de asociación independientes. Verificar en las fuentes que cada generador candidato realmente emite los enlaces requeridos; procedencia por construcción solo cuenta si permite identificar el vínculo documental-código necesario.

## D-014 — Unidad de generación (2026-11-29)
Estado: alcance confirmado explícitamente por el usuario.
La unidad objetivo de generación de código es una función individual, no una implementación repository-level de varios archivos. Por diferencia de granularidad, TraceDev no es un candidato directo para la tarea central; su grafo de trazabilidad podría seguir siendo antecedente relacionado. La selección de benchmark/tareas, el contexto de APIs y el harness siguen pendientes.

## Plantilla
ID, fecha real, estado, pregunta, alternativas, evidencia, decisión/propuesta, aprobación, consecuencias, sustituye a.
Conservar historial; nunca presentar recomendación del asistente como aprobación del usuario.
