# Detección de áreas quemadas con SAR (Sentinel-1) y una CNN

Código de la tesis de Damián Franco (Instituto Balseiro / INVAP). Esta versión, que incluye las correcciones de revisión y las pruebas sin BatchNorm, corresponde al tag `revision-jurado`.

El modelo es una red convolucional que recibe parches de 55 × 55 píxeles de Sentinel-1 (VV y VH antes y después del incendio, y su variabilidad temporal) y estima si el parche está quemado. Se entrena con incendios de Canadá, California y El Bolsón, y se evalúa en Epuyén, que no participa del entrenamiento.

## Cómo reproducir el resultado

Los notebooks están pensados para Google Colab con GPU (T4) y Google Drive. Se corren en este orden:

| Paso | Notebook | Qué hace |
|---|---|---|
| 1 | `notebooks/01_Etiquetas_kmap_y_stacks.ipynb` | Arma las etiquetas SAR (k-map) y exporta los stacks de Sentinel-1 desde Google Earth Engine |
| 2 | `notebooks/10_descarga_perimetros_oficiales.ipynb` | Descarga los perímetros oficiales de los incendios |
| 3 | `notebooks/09_mascaras_opticas_dNBR.ipynb` | Arma las máscaras ópticas dNBR de Sentinel-2 que se usan para evaluar |
| 4 | `notebooks/04_Modelo_definitivo_con_batchnorm.ipynb` | Genera los parches, entrena el modelo final y genera los mapas |

Los demás notebooks corresponden a análisis complementarios, pruebas con SAOCOM y experimentos de la revisión; no hacen falta para reproducir el modelo final:

| Notebook | Contenido |
|---|---|
| `02_Stacks_y_generacion_de_parches.ipynb` | Revisión de los stacks y parches de una etapa previa |
| `03_Analisis_de_parches.ipynb` | Análisis estadístico de los parches |
| `05_Modelo_sin_batchnorm.ipynb` y `06_Evaluacion_modelo_sin_batchnorm.ipynb` | Prueba exploratoria sin BatchNorm con ajustes de entrenamiento (una semilla, L2 = 1e-4, inicialización He y 40 épocas) y su evaluación |
| `07_SAOCOM_vs_Sentinel1_stack.ipynb` y `08_Entrenamiento_SAOCOM_y_SENTINEL1.ipynb` | Pruebas con imágenes SAOCOM (banda L) y combinación con Sentinel-1 |
| `11_sin_batchnorm_estricto.ipynb` | Comparación estricta sin BatchNorm (mismos parches HDF5, normalización e hiperparámetros que el modelo final, 3 semillas) y verificación del esquema de normalización y armado de batches |
| `12_comparacion_BN_y_matrices.ipynb` | Comparación por parche entre modelos (media y desvío entre semillas), matrices de confusión y `accuracy` |
| `13_comparacion_por_pixel_Epuyen.ipynb` | Comparación por píxel en Epuyén contra dNBR (curvas precisión-recall, áreas y falsas alarmas, y mapas con fondo en escala de grises) |
| `14_pruebas.ipynb` | Pruebas, figuras y análisis complementarios (respuesta espectral NIR/SWIR de Sentinel-2 en Epuyén) |
| `Archive/` | Versiones anteriores |

Cada corrida del `04` guarda sus resultados en una carpeta nueva `CNN_QUEMADOS_RESULTADOS/16_patagonia_en_val/<fecha_hora>` y usa `RUN_FINAL` en todo el notebook. Para re-evaluar la corrida de la tesis sin reentrenar, basta fijar `RUN_ID = '20261105_220345'` en la celda inicial.

## Datos

Los datos no están en el repositorio por su tamaño. Se pueden reconstruir con los notebooks `01`, `10` y `09` (hace falta una cuenta de Google Earth Engine; el ID del proyecto se configura al principio de cada notebook). Los datos procesados y los modelos entrenados se pueden solicitar a damian.franco@ib.edu.ar.

Los notebooks esperan esta estructura en Google Drive (`/content/drive/MyDrive`):

| Carpeta | Contenido | Notebook |
|---|---|---|
| `SAR_STACKS_<INCENDIO>_V2/` (Bolsón y Epuyén: `SAR_STACKS_<INCENDIO>/`) | Un GeoTIFF de 7 bandas por fecha (`stack_<fecha>_<pista>.tif`; los de Bolsón usados en la tesis se llaman `stack_<fecha>.tif`): master VV, master VH, post VV, post VH, σ VV, σ VH y etiqueta k-map | 01 |
| `PERIMETROS_OFICIALES/` | Perímetros de Elephant Hill, Chuckegg y Camp Fire (`.geojson`) | 10 |
| `S2_dNBR_CAMP_FIRE_V8/` y `S2_dNBR_EPUYEN_V6/` | dNBR de Sentinel-2 de Camp Fire y Epuyén | 09 |

Contiene datos modificados de Copernicus Sentinel (2017–2026), procesados con Google Earth Engine.

## Método en resumen

- **Etiqueta SAR (k-map):** un píxel se marca quemado si supera el umbral empírico k = 2 del operador adoptado de Ban et al. (en VV o VH). Un parche es positivo si más del 35 % de sus píxeles están quemados; donde hay perímetro oficial, solo cuentan los que caen dentro.
- **Particiones espaciales:** cada bloque de terreno se asigna entero a train, validación o test sin dividirse entre conjuntos (aunque bloques de conjuntos diferentes pueden ser adyacentes, ya que no se incluye una franja de guarda). Canadá y California: 60 / 20 / 20 %. El Bolsón: 60 / 40 % (train / validación). Epuyén: 100 % test.
- **Red:** 15 capas convolucionales (Conv → BatchNorm → ReLU) con 32 filtros, dropout 0,5 y salida sigmoide. Adam (lr = 3e-4), L2 = 1e-3, hasta 15 épocas; se guarda la época con mejor PR-AUC de validación. Hiperparámetros elegidos con Optuna.
- **Ensamble:** promedio de 3 semillas (42, 7, 123).
- **Umbrales:** el de máximo F1 en validación. Se calculan dos: **general** (toda la validación) = 0,651 y **Patagonia** (solo El Bolsón) = 0,434.
- **Referencias ópticas:** Epuyén se evalúa contra dNBR ≥ 0,27. En Camp Fire el umbral de dNBR (0,125) se calibró contra el perímetro oficial en las zonas de validación.

## Resultados principales

Por parche, ensamble (modelo final con BatchNorm):

| Conjunto | Umbral | Precisión | Recall | F1 |
|---|---|---:|---:|---:|
| Test Canadá / California | general | 0,916 | 0,895 | 0,905 |
| Epuyén (todas las fechas) | general | 0,842 | 0,727 | 0,780 |
| Epuyén (todas las fechas) | Patagonia | 0,712 | 0,859 | 0,779 |

Por píxel, escena completa de la última fecha:

| Incendio y referencia | Método | Precisión | Recall | F1 |
|---|---|---:|---:|---:|
| Epuyén vs. dNBR ≥ 0,27 | CNN, umbral Patagonia | 0,731 | 0,744 | 0,738 |
| Epuyén vs. dNBR ≥ 0,27 | k-map | 0,293 | 0,417 | 0,344 |
| Camp Fire vs. perímetro oficial | CNN, umbral Patagonia | 0,831 | 0,837 | 0,834 |
| Camp Fire vs. perímetro oficial | k-map | 0,580 | 0,455 | 0,510 |

### Comparación estricta con y sin BatchNorm

Al remover BatchNorm manteniendo exactamente los mismos parches, normalización, hiperparámetros y ensamble de 3 semillas (`11`–`13`, evaluados al umbral Patagonia u = 0,434), no se observan diferencias mayores que la variabilidad entre semillas:

| Modelo (ensamble de 3 semillas) | Test interno PR-AUC (parche) | Epuyén última fecha PR-AUC / F1 (parche) | Epuyén última fecha PR-AUC / F1 (píxel vs. dNBR) | Falsas alarmas Epuyén |
|---|---:|---:|---:|---:|
| Con BatchNorm (`04`) | 0,970 | 0,912 / 0,839 | 0,766 / 0,738 | 2.542 ha |
| Sin BatchNorm estricto (`11`) | 0,968 | 0,924 / 0,866 | 0,770 / 0,750 | 1.830 ha |

Con el mismo umbral, el modelo sin BatchNorm marca menos falsas alarmas en Epuyén (1.830 ha frente a 2.542 ha), pero también detecta menos superficie (recall por píxel 0,718 frente a 0,744), por lo que esa diferencia no permite concluir que sus errores sean mejores.
En contraste, la variante exploratoria `05` (una sola semilla y cambios simultáneos de L2, épocas y normalización) cae a un PR-AUC por píxel de 0,720 en Epuyén, lo que indica que la degradación se debe a esos cambios en conjunto (no se aisló cuál) y no a la eliminación de BatchNorm.

## Dependencias

Probado en Google Colab con Python 3.13. Paquetes principales: `tensorflow` / `keras`, `numpy`, `pandas`, `scipy`, `scikit-learn`, `h5py`, `rasterio`, `geopandas`, `pyogrio`, `matplotlib`, `optuna`, `earthengine-api` y `geemap`. La última celda del notebook `04` imprime las versiones exactas.

Las semillas están fijadas, pero el entrenamiento en GPU no es completamente determinista: al repetirlo pueden aparecer diferencias pequeñas en las métricas.