# Decisiones del pipeline documental

Fecha de registro: 2026-11-29
Estado: decisiones del usuario transcritas desde sus artefactos de planificación; no son evidencia primaria sobre los papers.

## Fuentes de planificación aportadas
- `Documentation_Generation_Pipeline.xlsx`
- `00_pipeline draft doc non exist total.xlsx`
- `01_pipeline draft doc non parially exist.xlsx`
- `02_pipeline draft doc exist complete.xlsx`
- `pipeline draft doc combined.xlsx`
- `Gant.docx`
- Mapa mental adjunto con el nodo central `CodeWizzard primary`

Los libros contienen duplicados con los mismos nombres en carpetas “completar documentación” y “no completar documentación”. Se preserva esa distinción como parte del origen; este registro no interpreta diferencias que no estén en el contenido de las hojas.

## Decisiones vigentes
1. **Sistema y baseline:** CodeWizard (grafía de trabajo tomada del Gantt) es el sistema principal de la tesis; RepoScope sigue como baseline. La comparación mantiene constantes tareas, modelo, parámetros y APIs recuperadas.
2. **Tres condiciones de disponibilidad documental:**
   - Sin documentación: generar el tipo seleccionado para cada proyecto.
   - Parcial/incompleta: conservar lo existente y generar solo los tipos faltantes.
   - Completa: recuperar y usar la documentación existente.
3. **Organización de datos:** preparar carpetas por proyecto y tipo de documentación, así como asociaciones documentación-código/API. Debe preservarse la procedencia.
4. **Dirección de evaluación:** RQ1 se centra en generación funcional y Pass@1. RQ2 se centra en reutilización/alineación de APIs.
5. **Taxonomía:** mantener candidatos separados por salida técnica/API-File-Module, funcional/features, jerárquica, holística/arquitectónica, onboarding/README, seguridad y evolución. RepoDocsAgent permanece como opción por API; CodeDoc como alternativa.
6. **Generación y asociación:** si la documentación se genera con IA, solo se usará un sistema que también produzca la asociación explícita con el código (RepoDocsAgent es el ejemplo). No se encadenará un generador con una herramienta/IA separada para asociar la salida. Esta regla no aplica a documentación preexistente/humana, que sí puede enlazarse con herramientas independientes.

## Pasos opcionales o aún no resueltos
- Filtrar documentación según el requisito: aparece como pregunta/opción, no como algoritmo o umbral cerrado.
- Documentos enlazados a varias APIs: política pendiente.
- Trazabilidad temporal mediante ChangeWiki/ArtifactSync: marcada como opcional.
- Métricas candidatas para RQ2: A3-RepoEval P/R/F1, DevEval Recall@k y RepoExec DIR. No son intercambiables y sus definiciones deben cotejarse.
- La tabla aporta agrupaciones por tipo y lenguaje (Python, Java, ambos o no declarado). Son etiquetas de planificación hasta su verificación en los papers y artefactos oficiales.

## Secuencia de trabajo registrada en Gant.docx
Investigar documentación existente; evaluar creación de al menos un tipo documental y una asociación documentación-código; ejecutar un piloto RepoScope para RQ1/RQ2; realizar un POC de CodeWizard; estudiar RepoMind. El documento asigna a 2027 combinar enfoques, preparar el dataset completo, ejecutar variantes y analizar resultados. Las notas “RepoMind to work?”, “Precision if not done”, “Case Study pseudo” y otros signos de interrogación son tentativas, no tareas confirmadas.

Las fechas aparecen como 29/11, 06/11, 13/11, 20/11 y 27/11 sin año y en orden no cronológico respecto de la recepción (2026-11-29). No se normalizan ni se afirman como calendario vigente hasta aclaración.

## Límites
Este registro no declara herramientas implementadas, experimentos ejecutados, métricas reproducidas, lenguajes compatibles ni evidencia de que los artefactos propuestos sean compatibles entre sí. Para estado vigente, ver `shared/decisions.md`, `shared/pipeline.md`, `shared/evaluation-protocol.md` y `shared/component-matrix.md`.
