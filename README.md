# Clasificador de prendas · Fashion MNIST

Datatón 03 del curso **Applied Machine Learning** (UTEC, 2026). Pipeline completo de Deep Learning: exploración del dataset, entrenamiento y comparación de modelos, y una app interactiva en Streamlit.

## Resultados

Comparamos tres arquitecturas sobre el set de prueba (10,000 imágenes, 10 clases):

| Modelo | Accuracy | F1-Score (macro) |
|---|---|---|
| MLP | 87.9% | 0.880 |
| CNN | 90.7% | 0.907 |
| **CNN + Regularización** | **91.0%** | **0.909** |

La CNN con regularización fue el modelo final (`modelo_final.h5`). Las curvas de entrenamiento y la matriz de confusión están en el repositorio.

## Contenido

| Archivo | Qué es |
|---|---|
| `DATATON3.ipynb` | Notebook con la exploración, el entrenamiento y la evaluación |
| `app.py` | App en Streamlit para probar el clasificador |
| `modelo_final.h5` | Modelo entrenado |
| `metricas_modelos.csv` | Métricas de los tres modelos |
| `curvas_entrenamiento.png`, `matriz_confusion.png` | Gráficos de evaluación |

## Cómo correr la app

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Stack

Python · TensorFlow/Keras · Streamlit · scikit-learn · pandas · matplotlib

## Equipo

Carlos Felix Lhi · Patricia Luyo Barrios · Andersson Chiroque Silva · Marcos Julcarima Solis
