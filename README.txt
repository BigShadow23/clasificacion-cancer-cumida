# Clasificación de subtipos de cáncer de mama con CuMiDa

Este repositorio contiene el desarrollo de la actividad de clasificación de subtipos de cáncer de mama usando el dataset CuMiDa.

El trabajo incluye PCA para reducción de dimensionalidad, visualización de componentes principales, interpretación de loadings, comparación de modelos de clasificación con Grid Search y análisis de métricas por clase.

## Dataset

La base de datos se debe descargar desde Kaggle:

https://www.kaggle.com/datasets/brunogrisci/breast-cancer-gene-expression-cumida

Luego, el archivo `Breast_GSE45827.csv` debe guardarse dentro de la carpeta `data`.

La ruta esperada por el notebook es:

```python
data/Breast_GSE45827.csv