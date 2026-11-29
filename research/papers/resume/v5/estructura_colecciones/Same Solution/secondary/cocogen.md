# Ficha canónica de paper

## Identidad
- **paper_id:** cocogen-acl-findings-2024
- **Título:** *Iterative Refinement of Project-Level Code Context for Precise Code Generation with Compiler Feedback*
- **Autores:** Zhangqian Bi, Yao Wan, Zheng Wang, Hongyu Zhang, Batu Guan, Fangxin Lu, Zili Zhang, Yulei Sui, Hai Jin y Xuanhua Shi.
- **Año/venue:** Findings of the Association for Computational Linguistics: ACL 2024, pp. 2336–2353.
- **Fecha pública inicial:** pendiente de verificar; la portada indica ACL 2024 y fechas de conferencia 11–16 de agosto de 2024, no primera publicación pública.
- **DOI/arXiv:** no visible en el PDF local; pendiente de verificar.
- **Fuente original:** [PDF local](../../../../../pdf/Same Solution/secondary/cocogen.pdf).
- **Texto extraído:** [Markdown local](../../../../../text/v5/estructura_colecciones/Same Solution/secondary/cocogen.md), extracción automática PyMuPDF del 2026-11-28.
- **Imágenes:** [páginas PNG](../../../../../images/v5/estructura_colecciones/Same Solution/secondary/cocogen/).
- **Paginación:** 18 páginas físicas; paginación de proceedings 2336–2353.
- **Grupo/etiquetas:** Related / fourth / generación a nivel de repositorio / recuperación contextual / feedback del compilador.
- **Cobertura:** se leyó el texto extraído de las secciones principales, páginas físicas 1–9. Se cotejaron visualmente las páginas 1, 3–7, 9 y 13, incluidas las Tablas 2–3. Las páginas 10–18 (referencias y apéndices) se extrajeron y rasterizaron, pero no se leyeron íntegramente ni se auditaron visualmente una por una.

## Pregunta y contribución
El paper aborda errores de LLMs al generar funciones que dependen de clases, APIs, módulos y estructuras de datos propios de un repositorio. Propone COCOGEN, que detecta discrepancias mediante análisis estático y feedback del compilador, recupera contexto del repositorio e itera la generación para corregirlas.

## Método
- **Entrada/salida:** requisito en lenguaje natural y contexto de código incompleto → implementación de función adaptada al proyecto.
- **Preparación del repositorio:** analiza archivos con AST; extrae clases, funciones y variables; representa contención jerárquica en una base consultable.
- **Señales semánticas:** conserva nombres, código y docstrings de entidades como elementos de contexto. El paper no genera documentación ni mantiene enlaces documentales explícitos.
- **Recuperación inicial:** consulta semántica basada en la tarea y fragmentos similares.
- **Refinamiento:** analiza errores del compilador; convierte feedback en consultas estructurales SQL mediante ChatGPT; combina esos resultados con búsqueda semántica y vuelve a generar con el requisito, solución previa, error y contexto recuperado.
- **Terminación:** itera hasta que no se reporte error de compilación o se alcance el límite de iteraciones.
- **Errores cubiertos:** símbolos indefinidos, errores de API, errores de objetos y otros errores de compilación. No aborda errores funcionales/runtime que compilan correctamente.
- **Modelos:** GPT-3.5-Turbo y Code Llama 13B.

## Documentos y arquitectura
- No genera documentación de APIs, archivos, módulos ni arquitectura.
- Puede utilizar docstrings preexistentes como parte de la representación semántica del código; no los vincula como artefactos documentales independientes a una API.
- Recupera principalmente código, símbolos y contexto estructural del repositorio.
- No propone diagramas ni recuperación de arquitectura.

## Evaluación
- **Dataset central:** CoderEval-Python, 230 tareas. Se centra en tareas dependientes de contexto: 55 class-runnable, 68 file-runnable y 23 project-runnable.
- **Modelos y baselines:** GPT-3.5-Turbo y Code Llama 13B; Direct, ReACC y RepoCoder.
- **Métrica:** Pass@1/5/10 con 20 muestras por tarea; éxito si una muestra pasa todos los tests.
- **Resultados reportados:** la Tabla 2 compara los métodos por nivel. Para GPT-3.5-Turbo en project-runnable, COCOGEN reporta Pass@1/5/10 de 21.30/36.73/39.13, frente a RepoCoder 16.96/19.57/21.74. Para Code Llama, COCOGEN reporta 13.04/28.04/34.78, frente a RepoCoder 16.09/21.36/21.74; por tanto, Pass@1 no mejora en esa celda, aunque Pass@5/10 sí.
- **Ablación:** la Tabla 3 muestra contribuciones de feedback de compilador, recuperación SQL y recuperación semántica; quitar todos los componentes salvo recuperación semántica equivale al baseline RepoCoder en esa comparación.
- **Tareas adicionales:** HumanEval, MBPP y CrossCodeEval; métricas de completado incluyen C-EM, C-ES, I-EM e I-F1.
- Las Tablas 2–3 se verificaron visualmente en páginas físicas 6–7; los resultados son los reportados por el paper, no una reproducción independiente.

## Artefactos
- No se identificó un enlace oficial al código en el texto extraído. Disponibilidad, licencia, versión y reproducibilidad quedan pendientes.
- No se ejecutó código ni benchmark.

## Relación con nuestra tesis
Es un antecedente directo de generación de funciones con contexto de repositorio y recuperación iterativa basada en errores de compilación. Puede ayudar a comparar mecanismos de recuperación/refinamiento, pero no evalúa si documentación vinculada explícitamente a APIs recuperadas y seleccionada según el requisito mejora la generación.

La presencia de docstrings como atributos semánticos no equivale a recuperar documentación de API, establecer trazabilidad documento–código ni filtrar documentación para un prompt. Integrarlo en una comparación central también puede cambiar la recuperación de código; habría que separar ese efecto del efecto documental y mantener constantes las APIs si se mide la hipótesis principal.

## Riesgos
- Compilar no garantiza corrección funcional, cumplimiento de requisitos ni seguridad de ejecución.
- Errores de ejecución/funcionales no se reparan mediante su bucle de compilación.
- El paper muestra casos donde el requisito ambiguo y el desconocimiento del formato de una clase producen soluciones funcionalmente incorrectas incluso con contexto disponible.
- La política de exclusión del objetivo, tests y derivados de la solución al indexar el repositorio debe verificarse antes de reutilizar el método.
- No extrapolar sus resultados de Python/CoderEval a otros lenguajes, tareas o al efecto de documentación.

## Evidencia
| Afirmación | Fuente/archivo | Sección/página PDF física (impresa) | Tipo |
|---|---|---:|---|
| Identidad, autores, venue y contribución | PDF/Markdown local | Portada y Abstract, 1 (2336) | Evidencia |
| Error de contexto y distribución de errores | PDF/Markdown local | §2.2, 3 (2338) | Evidencia |
| Extracción AST, docstrings, recuperación estructural/semántica y bucle de feedback | PDF/Markdown local | §§3.1–3.4, 4–5 (2339–2340) | Evidencia |
| Modelos, CoderEval-Python, niveles de dependencia, baselines y Pass@k | PDF/Markdown local; Tabla 2 cotejada visualmente | §4 y Tabla 2, 6 (2341) | Evidencia |
| Resultados por iteración y ablación | PDF/Markdown local; Tabla 3 cotejada visualmente | §§5.1–5.3, 7 (2342) | Evidencia |
| Errores no compilatorios y caso de fallo funcional | PDF/Markdown local | §5.4, 8 (2343) | Evidencia |
| Limitaciones de compilación como señal de corrección | PDF/Markdown local | Limitations, 9 (2344) | Evidencia |
| Utilidad para comparar recuperación de contexto; no prueba de beneficio documental | Interpretación frente al brief de tesis | No aplica | Interpretación |

## Pendientes
- Verificar DOI/identificador bibliográfico y primera fecha pública.
- Verificar existencia, acceso y licencia de artefactos de reproducción.
- Auditar en el paper/protocolo cómo se evita que contexto, índices o feedback contengan la solución objetivo o información futura.
- Revisar visualmente apéndices/tablas adicionales si se requieren cifras fuera de las Tablas 2–3.
