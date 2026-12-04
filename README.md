# Ejercicios de aula – Programación

Cuadernos de Jupyter realizados en clase por Raúl Antelo Ramírez, ordenados de menos a más complejo.

## Cuadernos

| Nº | Cuaderno | Contenido |
|----|----------|-----------|
| 1 | `1-Programacion-Clase-Tabla.ipynb` | Programación orientada a objetos: clase `Tabla` con un diccionario de columnas numéricas. |
| 2 | `2-Cuaderno-Numpy.ipynb` | Ejercicios de NumPy: creación de matrices, indexado, intercambio de elementos, etc. |
| 3 | `3-Cuaderno-Pandas.ipynb` | Ejercicios de pandas con el dataset de pilotos de F1: carga, selección de columnas y filtrado. |
| 4 | `4-Cuaderno-Imputacion-Nulos.ipynb` | Imputación de nulos con Random Forest frente a la mediana (dataset de viviendas de California). |
| 5 | `5-Ejercico-Estrellas.ipynb` | Codificación de variables categóricas (one-hot, ordinal, binaria) en el dataset de estrellas. |
| 6 | `6-Ejercicio-Estrellas-Embeddings.ipynb` | Red neuronal con capa de *embeddings* para sustituir la columna "Star color". |
| 7 | `7-Rossman-Store-Sales.ipynb` | *Embeddings* aplicados a la columna `Store` de Rossmann Store Sales (target: `Sales`). |
| 8 | `8-Ejercicio-Skills.ipynb` | Agente corrector de exámenes con *skills* (LangGraph + Gemini). |
| 9 | `9-Ejercicio-Metricas-ROC.ipynb` | Curvas ROC y AUC con umbral 0,5 frente al umbral óptimo. |
| 10 | `10-Ejercicio-Metricas-F1.ipynb` | Búsqueda del umbral de decisión que maximiza el F1-Score con `TunedThresholdClassifierCV`. |

## Otras carpetas

- `skills/rubrica-fp/`: skill usada en el ejercicio 8 (`SKILL.md` con las instrucciones y `rubrica.md` con los criterios).
- `examenes/`: examen de ejemplo (`examen_ml.txt`) y su corrección (`CORR_examen_ml.txt`).

## Instalación

Se necesita **Python 3.12** (TensorFlow no está disponible para Python 3.14) y conexión a internet, porque varios cuadernos descargan los datos.

```bash
python3.12 -m venv .venv
source .venv/bin/activate        # En Windows: py -3.12 -m venv .venv  y  .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

## Configuración

El ejercicio 8 necesita una clave de Gemini. Copia `.env.example` a `.env` y rellena los valores (`GOOGLE_API_KEY`, y opcionalmente `GEMINI_BASE_URL`).
