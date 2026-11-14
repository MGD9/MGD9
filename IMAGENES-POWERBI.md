# Preparar imágenes para Power BI

Una utilidad que hice para dejar las imágenes de una carpeta con el mismo tamaño: 300 × 300 píxeles. Guarda las copias en `redimensionadas/` y conserva los originales.

## Cómo usarla

1. Instala Python 3, Jupyter y Pillow: `python -m pip install jupyter pillow`.
2. Abre [CargaImagenesPBI.ipynb](CargaImagenesPBI.ipynb) con Jupyter.
3. Cambia `carpeta` por una ruta de tu ordenador. El ejemplo es una ruta genérica; no lleva datos ni carpetas de trabajo personales.
4. Ejecuta las celdas en orden y revisa las imágenes de salida.

La redimensión fuerza un cuadrado; puede deformar imágenes que tengan otra proporción. No conecta con Power BI ni publica informes. Evita imágenes con el mismo nombre salvo la extensión si vas a convertir formatos por tu cuenta.

El cuaderno se ha limpiado de salidas antiguas y rutas personales. El uso de Pillow se comprueba con imágenes de prueba locales; eso no equivale a probar una carpeta real del usuario. La revisión exacta figura en el catálogo del perfil.
