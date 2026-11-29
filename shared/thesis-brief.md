# Alcance de la disertación

## Pregunta central de trabajo
¿Enriquecer el contexto de generación con documentación vinculada explícitamente a APIs recuperadas y seleccionada según el requisito mejora corrección funcional y alineación de reutilización de APIs?

## Núcleo previo
RepoScope es el baseline principal previamente decidido. El usuario informa que reprodujo resultados; falta enlazar evidencia local, commit y comandos.
CodeWizard es el nombre de trabajo del sistema principal; RepoScope permanece como baseline.
Comparación central: RepoScope original frente al sistema con módulo documental, manteniendo tareas, modelo, parámetros y APIs recuperadas.
RQ1: generación funcional de una función individual por tarea, medida con Pass@1; la generación repository-level de varios archivos queda fuera de la tarea central. RQ2: reutilización/alineación de APIs; A3-RepoEval P/R/F1, DevEval Recall@k y RepoExec DIR son las métricas/benchmarks propuestos, sin equivalencia asumida. Definiciones operativas incompletas.

## Alcance aprobado para preparar el pipeline
Clasificar proyectos por documentación inexistente, parcial/incompleta o completa: generar documentación para el primer grupo, completar solo tipos faltantes en el segundo y reutilizar la existente en el tercero. Mantener documentación y asociaciones organizadas por proyecto y tipo.
Si la documentación se genera con IA, el mismo sistema debe generar también la asociación explícita con el código; no se combinará un generador con otra herramienta/IA de asociación. RepoDocsAgent es el ejemplo aprobado de este patrón. Para documentación preexistente/humana, se pueden evaluar herramientas de asociación independientes.
Los candidatos se organizan por tipo de artefacto y lenguaje/ingestión reportados en `component-matrix.md`; esto no aprueba integrar todos los componentes ni confirma sus capacidades publicadas.
Filtrado por requisito, documentos compartidos por varias APIs y trazabilidad temporal son opciones/problemas pendientes, no pasos obligatorios. Consulta `pipeline.md` y `component-matrix.md`.

## Aporte a delimitar
Enlace explícito y selección de documentos por requisito sobre APIs recuperadas. Usar un generador de otro trabajo no convierte esa generación en contribución original.
Para documentación generada, estudiar reorganización/selección de conocimiento del código; para humana, información documental disponible. No mezclar ambas conclusiones.

## Antecedentes y cautelas
RepoMind: RepoDocsAgent genera API-Doc, File-Doc y Module-Doc. Código publicado según comprobación previa del usuario; escenario exacto por validar.
CodeAgent puede llevar documentación al generador: no justificar novedad afirmando lo contrario.
La lista previa de 39 proyectos de RQ1 de RepoScope no está validada contra protocolo publicado.
ACK es nombre informal sin definición aprobada; no atribuir estándar ni expansión.

## Pendiente
Subconjuntos y lenguajes finales, requisitos disponibles por benchmark, identidad de APIs, documentos permitidos, criterio de escasez, selección de documentos, uso real de historia, presupuesto y definiciones operativas de RQs/métricas. Aclarar calendario y nombre final de CodeWizard. Idioma final de tesis por confirmar.
