# Prediciendo la diabetes con Boosting Algorithms

## Contexto

Este proyecto forma parte de una serie de modelos para predecir diabetes a partir de variables médicas y demográficas. En proyectos anteriores se entrenaron modelos de **Decision Tree** y **Random Forest**. En este proyecto se trabaja con **boosting**, concretamente con **XGBoost**, para comprobar si mejora los resultados anteriores.

Boosting es una técnica de ensamblado secuencial: cada nuevo árbol intenta corregir parte de los errores cometidos por los árboles anteriores. En teoría puede capturar relaciones más complejas, pero eso no significa automáticamente que vaya a ser mejor que modelos más simples.

El objetivo principal es entrenar y optimizar un modelo de XGBoost, comparar sus métricas con Decision Tree y Random Forest, y decidir qué modelo tendría más sentido según el objetivo del problema.

## Variables del dataset

| Variable                   | Descripción                                                                                | Tipo     |
|----------------------------|--------------------------------------------------------------------------------------------|----------|
| `Pregnancies`              | Número de embarazos                                                                        | Numérico |
| `Glucose`                  | Concentración de glucosa en plasma a 2 horas en una prueba de tolerancia oral a la glucosa | Numérico |
| `BloodPressure`            | Presión arterial diastólica (mm Hg)                                                        | Numérico |
| `SkinThickness`            | Grosor del pliegue cutáneo del tríceps (mm)                                                | Numérico |
| `BMI`                      | Índice de masa corporal                                                                    | Numérico |
| `DiabetesPedigreeFunction` | Función de pedigrí de diabetes                                                             | Numérico |
| `Age`                      | Edad en años                                                                               | Numérico |
| `Outcome`                  | Variable objetivo: 1 = diabetes, 0 = no diabetes                                           | Binario  |

> Nota: en este proyecto se usan los datasets ya procesados y divididos en train/test desde `data/processed/`.

## Cómo usar este proyecto

1. Clonar el repositorio.
2. Instalar las dependencias:

```bash
pip install -r requirements.txt
```

3. Abrir y ejecutar el notebook:

```text
src/explore.ipynb
```

El repositorio incluye los CSV procesados necesarios para ejecutar el notebook:

- `data/processed/X_train.csv`
- `data/processed/X_test.csv`
- `data/processed/y_train.csv`
- `data/processed/y_test.csv`

También incluye los modelos anteriores usados para la comparación:

- `models/decision_tree_diabetes.pkl`
- `models/random_forest_f1_model.pkl`

## Qué incluye el proyecto

- Carga de datos procesados de diabetes.
- Verificación rápida de dimensiones, nulos, tipos de datos y balance del target.
- Entrenamiento de un modelo base de **XGBoost**.
- Optimización de hiperparámetros con `GridSearchCV` usando `f1` como métrica principal.
- Evaluación con `accuracy`, `precision`, `recall`, `f1_score`, `classification_report` y matriz de confusión.
- Comparación entre **Decision Tree**, **Random Forest**, **XGBoost base** y **XGBoost optimizado**.
- Análisis de importancia de variables del modelo XGBoost optimizado.
- Guardado del modelo `XGBoost` optimizado en `models/xgboost_diabetes_optimized.pkl`.

## Resultados principales

Después de optimizar XGBoost con `GridSearchCV`, el modelo mejora frente al XGBoost base:

| Modelo              | Accuracy | Precision | Recall | F1-score |
|---------------------|----------|-----------|--------|----------|
| XGBoost base        | 0.7007   | 0.5854    | 0.4706 | 0.5217   |
| XGBoost optimizado  | 0.7347   | 0.6500    | 0.5098 | 0.5714   |

Sin embargo, al compararlo con los modelos anteriores, XGBoost no gana en todas las métricas:

| Modelo              | Accuracy | Precision | Recall | F1-score |
|---------------------|----------|-----------|--------|----------|
| Decision Tree       | 0.7007   | 0.5593    | 0.6471 | 0.6000   |
| Random Forest       | 0.7415   | 0.6757    | 0.4902 | 0.5682   |
| XGBoost base        | 0.7007   | 0.5854    | 0.4706 | 0.5217   |
| XGBoost optimizado  | 0.7347   | 0.6500    | 0.5098 | 0.5714   |

## Conclusiones

El modelo **XGBoost optimizado** mejora claramente al XGBoost base, especialmente en `precision`, `recall` y `f1_score`. Aun así, no supera a todos los modelos anteriores.

**Random Forest** consigue el mejor `accuracy` (`0.7415`) y la mejor `precision` (`0.6757`). Esto lo convierte en una opción más conservadora: cuando predice diabetes, suele equivocarse menos.

**Decision Tree** consigue el mejor `recall` (`0.6471`) y el mejor `f1_score` (`0.6000`). En un problema de salud, esto es importante porque detectar más casos positivos puede ser más valioso que simplemente tener más `accuracy`.

La conclusión principal es que **XGBoost no gana solo por ser un algoritmo más avanzado**. En este dataset, el modelo elegido depende del objetivo:

- Si se prioriza `accuracy` y `precision`, elegiría **Random Forest**.
- Si se prioriza detectar más posibles casos de diabetes, elegiría **Decision Tree**.
- Si el objetivo es trabajar específicamente con boosting, elegiría **XGBoost optimizado**, porque es el mejor modelo de boosting entrenado en este proyecto.

Por eso, en este repositorio se guarda `models/xgboost_diabetes_optimized.pkl`: no porque sea el mejor modelo global, sino porque es el mejor modelo de boosting construido aquí.

## Importancia de variables

En el modelo XGBoost optimizado, las variables más importantes son `Glucose`, `Age` y `BMI`. Esto tiene sentido con el contexto del problema, pero no debe interpretarse como causalidad médica. La importancia de variables solo indica qué columnas usó más el modelo para separar las clases dentro de este dataset.

## Archivos principales

- `src/explore.ipynb`: notebook principal del proyecto.
- `src/apple.mplstyle`: estilo visual usado en los gráficos.
- `data/processed/`: datasets procesados necesarios para ejecutar el notebook.
- `models/`: modelos anteriores para comparar y modelo XGBoost optimizado guardado.
- `requirements.txt`: dependencias necesarias.

## Créditos

Este proyecto fue realizado como parte del [Bootcamp de Data Science y Machine Learning](https://4geeksacademy.com/us/coding-bootcamps/datascience-machine-learning) de 4Geeks Academy.
