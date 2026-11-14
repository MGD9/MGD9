# Originales y revisiones posteriores

Este índice recoge las revisiones de noviembre de 2026. La entrega de formación y la alternativa posterior permanecen separadas. Los anexos explican qué cambió, por qué y con qué pruebas se comprobó. Se prepararon con apoyo de IA; no se les atribuye un uso histórico o en producción que no se haya verificado.

| Proyecto | Entrega inicial | Revisión posterior |
| --- | --- | --- |
| SQL | Scripts de la raíz del repositorio, sin cambios. | [Esquema y consulta revisados](https://github.com/MGD9/Practica_SQL/blob/main/ANEXO_REVISION_2026.md). |
| Spark / Scala | Practica_final.scala y DBC, sin cambios. | [Funciones para las seis preguntas](https://github.com/MGD9/Practica_DataProcessing/blob/main/ANEXO_REVISION_2026.md). |
| Machine Learning | Notebook v4 y CSV, sin cambios. | [Entrenamiento y validación separados](https://github.com/MGD9/Practica_ML/blob/main/ANEXO_REVISION_2026.md). |
| Estadística | Documento Quarto, sin cambios. | [Script independiente de R](https://github.com/MGD9/Practica_estadistica/blob/main/ANEXO_REVISION_2026.md). |
| Matemáticas | Notebook inicial, sin cambios. | [Operaciones y métodos revisados](https://github.com/MGD9/Practica_AlgebraCalculoGeometria/blob/main/ANEXO_REVISION_2026.md). |
| Imágenes | [Notebook original recuperado](CargaImagenesPBI.ipynb). | [Notebook revisado](ANEXO_IMAGENES_2026.ipynb) y [guía](IMAGENES-POWERBI.md). |

Las pruebas de los anexos usan datos sintéticos. Se han ejecutado Python, Spark/Scala, R mediante WebR y PostgreSQL mediante PGlite. La consulta GoogleSQL se ha analizado y ejecutado tras conversión a DuckDB; sigue pendiente su ejecución nativa en BigQuery y sobre los datos reales de clase.

El diseño de arquitectura y el informe Power BI no reciben código inventado: no hay una implementación original de backend ni medidas DAX inspeccionadas que justifiquen fabricar una versión corregida. Conservan su documentación y sus límites.

[Registro de comprobaciones y huellas de los originales](COMPROBACIONES_ANEXOS_2026.json).
