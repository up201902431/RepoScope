# Pipeline de la tesis — decisiones vigentes y opciones

CodeWizard es el nombre de trabajo del sistema principal; RepoScope es el baseline. La comparación central mantiene fijas tareas, modelo, parámetros y APIs recuperadas. La selección de herramientas y la implementación todavía requieren estudio de viabilidad; este documento no autoriza experimentos.

## 1. Preparación y estratos documentales
Inventariar proyectos/tareas candidatos de CoderEval, DevEval y RepoExec; confirmar requisitos, commits, tests, solapamientos y disponibilidad documental. Separar desarrollo/validación de evaluación final.

Clasificar cada proyecto por disponibilidad documental:
- **Sin documentación:** generar el tipo documental definido para el estudio.
- **Documentación parcial/incompleta:** conservar lo existente y generar solo los tipos faltantes.
- **Documentación existente completa:** reutilizarla; no regenerar por defecto.

Registrar por proyecto y tipo la documentación, procedencia y asociaciones código/API. La política para un documento asociado a varias APIs y el criterio de documentación suficiente siguen pendientes.

## 2. Vista permitida antes de todo preprocesamiento
Preparar una vista por tarea que oculte la solución objetivo antes de crear índices, documentos, grafos, ejemplos o modelos. Controlar clases completas, callers/callees, copias, ejemplos, diffs, historial, caches y acceso remoto.
No asumir que retirar el cuerpo objetivo del prompt final evita fugas durante la preparación.

## 3. Generación documental
Usar la taxonomía de `component-matrix.md`: documentación técnica API/File/Module y docstrings; funcional/features; resúmenes jerárquicos; documentación holística/arquitectónica; README/onboarding; seguridad y evolución. La matriz del usuario organiza candidatos por tipo y lenguaje/ingestión reportados; no prueba su compatibilidad real ni aprueba integrarlos todos.

RepoDocsAgent de RepoMind sigue como opción de documentación por API; CodeDoc es alternativa para evaluar. CodeWiki, SemArc, RepoXray, ChangeWiki y los demás métodos se mantienen como candidatos diferenciados por salida y tarea. No atribuir generación de diagramas a ArDoCo.
Para la rama de documentación generada por IA, seleccionar solo un sistema que genere el documento y su asociación explícita con el código; no ejecutar un generador y luego otra IA/herramienta para asociar ese resultado. RepoDocsAgent es el ejemplo de este patrón. Un candidato solo califica tras verificar que conserva el vínculo requerido para el tipo documental concreto.

## 4. Asociación y contexto
Flujo central: requisito → APIs recuperadas por RepoScope → documentos asociados a esas APIs → contexto documental para generación → salida de código. La selección de documentos según el requisito es parte de la pregunta de investigación; el método de selección y los casos multi-API están pendientes.

Mantener APIs fijas en la comparación central. Si TAROT/FTLR/IRBM cambian el conjunto de APIs, tratarlos como variantes separadas, no como la comparación central.
Preservar procedencia (proyecto, entidad, commit, tipo de documento y generador). Procedencia no demuestra corrección semántica ni cobertura.
La prohibición de encadenar generador y asociador aplica a documentación generada por IA. Para documentos existentes/humanos, la asociación puede ser una etapa independiente (p. ej., candidatos LiSSA o TransArC según el tipo de entrada).

## 5. Opciones separadas
- Filtrar documentos por requisito o umbral: opción a evaluar; regla/umbral no definidos.
- Añadir trazabilidad temporal o documentación de cambios (p. ej., ChangeWiki/ArtifactSync): opcional y no parte del flujo mínimo.
- Texto/modelo/código arquitectónico: ArDoCo enlaza texto-modelo, ArCoTL modelo-código y TransArC compone enlaces; compatibilidad de formatos y lenguajes debe verificarse.
- Diagramas desde texto/modelos: generador compatible no seleccionado.

## 6. Evaluación por pregunta
- **RQ1:** generación funcional de una función individual por tarea; Pass@1. La generación repository-level de varios archivos no es la unidad de la comparación central. El primer piloto anotado es RepoScope en CoderEval. DevEval y sus ámbitos público/privado aparecen en la planificación, con selección exacta pendiente.
- **RQ2:** reutilización/alineación de APIs. A3-RepoEval propone precision/recall/F1; DevEval propone Recall@k; RepoExec usa DIR. Verificar definiciones y mantener las métricas separadas; DIR no se asume equivalente a ACK ni API F1.

La reproducción publicada y una medición común son actividades distintas. No iniciar evaluación final hasta cerrar protocolo, subconjuntos, casos vacíos, extracción de APIs, agregación y estimador Pass@1.

## 7. Orden de trabajo registrado
El Gantt aportado plantea investigar documentación existente, evaluar al menos un tipo documental y una asociación, probar RepoScope en RQ1/RQ2, hacer un POC de CodeWizard, estudiar RepoMind y después combinar, preparar el dataset completo, ejecutar los enfoques y analizar resultados. El orden se conserva como plan; los años/fechas y las tareas con signo de interrogación requieren aclaración. No se afirma que ninguna tarea se haya ejecutado.
