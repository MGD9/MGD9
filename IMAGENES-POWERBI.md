# Preparar imágenes para Power BI: original y revisión

La utilidad inicial se conserva en [CargaImagenesPBI.ipynb](CargaImagenesPBI.ipynb), recuperada exactamente desde su commit original de 2024. Incluye sus rutas y salidas históricas; no es la versión indicada para ejecutar hoy sin adaptación.

La revisión posterior está en [ANEXO_IMAGENES_2026.ipynb](ANEXO_IMAGENES_2026.ipynb). Retoma la misma tarea: redimensionar a 300 × 300 y guardar copias en redimensionadas/. Se sustituyó la ruta de trabajo por un ejemplo genérico, se retiraron las salidas anteriores y se actualizó el filtro de Pillow a Image.Resampling.LANCZOS.

## Uso de la versión revisada

1. Instala Python 3, Jupyter y Pillow.
2. Abre ANEXO_IMAGENES_2026.ipynb y configura la carpeta.
3. Ejecuta las celdas en orden y revisa las copias.

El tamaño cuadrado puede deformar la proporción original; no se ha cambiado esa decisión del ejercicio. No conecta ni publica en Power BI.

Prueba local superada con Pillow 13.0.0 y una imagen sintética: salida 300 × 300 y hash del original conservado. No se ha procesado una carpeta real del usuario. El código original se conserva para mostrar el punto de partida; la revisión es actual, no una ejecución histórica acreditada.
