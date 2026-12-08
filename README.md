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
