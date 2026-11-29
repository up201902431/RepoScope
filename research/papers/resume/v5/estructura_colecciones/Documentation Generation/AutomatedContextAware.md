# Automated and Context-Aware Code Documentation — resumen

- **Tarea:** generación de Javadoc contextual para código Java.
- **Aporte:** dataset de pares código-Javadoc con contexto de clase/paquete y comparación de cinco LLM abiertos en zero/few-shot y fine-tuning.
- **Dataset:** diez repositorios públicos; aproximadamente 5.128 entradas iniciales, extraídas de archivos que ya tenían Javadoc.
- **Resultado reportado:** LLaMA-3.1-8B fine-tuned obtiene BLEU 0,6606, ROUGE-1 0,9301, ROUGE-2 0,7213, ROUGE-L 0,8125 y ROUGE-Lsum 0,8279 (Tabla 4).
- **Cautela:** verificar particiones/fuga; la evaluación se apoya en documentación existente y el artículo recomienda revisión humana.
- **Cobertura:** lectura parcial de PDF pp. físicas 1, 3–5, 8–9 y 13.
- **Fuente:** [nota de lectura](../../../../text/v5/estructura_colecciones/Documentation%20Generation/AutomatedContextAware.md). PDF, extracción completa e imágenes de páginas no incluidos en este commit.
