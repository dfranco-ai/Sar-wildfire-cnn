# Detección de áreas quemadas con SAR y CNN

Proyecto de análisis de imágenes Sentinel-1 para detectar cambios
asociados a incendios mediante k-map y una red neuronal convolucional.
Los resultados se comparan con dNBR de Sentinel-2.

## Notebooks

1. **01_Etiquetas_kmap_y_stacks.ipynb**
   Generación de etiquetas SAR y exportación de stacks desde Earth Engine.

2. **02_Stacks_y_generacion_de_parches.ipynb**
   Preparación de parches para entrenamiento, validación y evaluación.

3. **03_Analisis_de_parches.ipynb**
   Inspección visual y análisis estadístico de los parches.

4. **04_Entrenamiento_CNN_y_falsos_positivos.ipynb**
   Entrenamiento de la CNN, generación de mapas y análisis de falsas alarmas.

## Entorno

Los notebooks están preparados para Google Colab y utilizan
Google Drive para almacenar datos y resultados.
La descarga y exportación de imágenes requiere acceso a Earth Engine.

## Datos

Los archivos satelitales, datasets y modelos entrenados no están
incluidos en este repositorio. Las rutas deben ajustarse antes de ejecutar.

## Estado

Proyecto en desarrollo. Incluye análisis exploratorios y requiere
ejecutar los bloques según sus dependencias.