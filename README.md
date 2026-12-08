# NexusPlay | Predicción de Churn y Segmentación de Suscriptores

Proyecto de Machine Learning orientado a predecir la cancelación de suscripciones (*churn*) y segmentar perfiles de usuarios en la plataforma de videojuegos **NexusPlay**, aplicando un flujo completo de ciencia de datos, validación cruzada y aprendizaje supervisado y no supervisado.

## Estructura del repositorio

```text
nexusplay-churn-ml/
├── data/
│   ├── nexusplay_suscriptores.csv   # Dataset sintético principal (1,500 registros, 11 variables)
│   └── mall_customers.csv           # Dataset real complementario para práctica K-Means (200 registros)
├── notebooks/
│   └── NEXUS_PLAY_ML_MEJORADO.ipynb # Notebook principal con EDA, pipelines, modelos y evaluación
├── docs/
│   ├── Informe_NexusPlay_Machine_Learning.docx
│   └── Presentacion_NexusPlay_ML.pptx
├── requirements.txt                 # Dependencias de Python para reproducibilidad
└── README.md
```

## Metodología y modelos implementados

1. **Comprensión y preparación de datos:** Generación controlada de telemetría con valores faltantes, partición estratificada (`train`/`test`) y preprocesamiento sin fuga de datos mediante `Pipeline` y `ColumnTransformer` (`SimpleImputer`, `RobustScaler`, `OneHotEncoder`).
2. **Análisis Exploratorio y Aprendizaje No Supervisado:** Estudio de correlaciones, detección de valores atípicos y segmentación de suscriptores mediante **K-Means** evaluado con inercia y coeficiente de silueta.
3. **Modelado Supervisado y Optimización:** Comparación mediante validación cruzada estratificada (`5-fold`) entre **Regresión Logística**, **Árbol de Decisión** y **Random Forest**, con ajuste de hiperparámetros (`GridSearchCV`), optimización de umbral de decisión y curvas ROC y de aprendizaje.

## Ejecución rápida

1. Clonar el repositorio e instalar dependencias:
   ```bash
   pip install -r requirements.txt
   ```
2. Abrir `notebooks/NEXUS_PLAY_ML_MEJORADO.ipynb` en Jupyter o Google Colab y ejecutar todas las celdas en orden.

## Equipo y flujo colaborativo

| Integrante | Rama de trabajo | Entregables principales |
| :--- | :--- | :--- |
| **Oscar Lizarme** | `feature/notebook-ml-oscar` | Notebook ejecutado con pipelines, modelos y gráficas |
| **Kevin Román** | `feature/datos-eda-kevin` | Datasets `nexusplay_suscriptores.csv` y `mall_customers.csv` |
| **Adonis Soria** | `feature/entorno-adonis` | Archivo `requirements.txt` y configuración de entorno |
| **Jorge Ahuati** | `feature/documentacion-jorge` | Informe técnico en Word y presentación ejecutiva |
