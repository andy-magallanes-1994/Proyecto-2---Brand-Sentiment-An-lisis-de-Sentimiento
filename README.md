# Proyecto-2---Brand-Sentiment-Análisis-de-Sentimiento

# 📊 Global Brand Sentiment Analysis: Google News NLP Pipeline

![Python](https://img.shields.io/badge/python-3.x-blue.svg) ![NLP](https://img.shields.io/badge/NLP-Sentiment--Analysis-orange.svg) ![Scikit-Learn](https://img.shields.io/badge/ML-Scikit--Learn-green.svg)

# 🎯 El Desafío
En el mundo corporativo, la percepción de marca es un activo crítico. Este proyecto desarrolla un pipeline de **Machine Learning de extremo a extremo** para clasificar el sentimiento de titulares de noticias sobre las 10 empresas tecnológicas más influyentes (Apple, OpenAI, Tesla, etc.), permitiendo una monitorización estratégica de la reputación mediática.

# 🛠️ Stack Tecnológico
*   Lenguaje: Python
*   Bibliotecas Clave: Pandas, Scikit-Learn, NLTK (VADER, WordNet), Seaborn, Matplotlib.
*   Técnicas: TF-IDF, Lematización, Optimización de Hiperparámetros (GridSearchCV), Análisis Léxico.

# 📈 Hitos Técnicos y Resultados
*   Ingeniería de Características: Implementación de un preprocesamiento avanzado mediante **Lematización**, lo que permitió un incremento drástico en la capacidad de generalización del modelo.
*   Rendimiento: El modelo de Regresión Logística optimizado alcanzó un **Accuracy del 96.48%** y un **F1-Macro de 0.96**, demostrando una robustez excepcional incluso en clases minoritarias (noticias negativas).
*   Validación de Robustez: Uso de **Curvas de Aprendizaje** y **Validación Cruzada (5-Folds)** para garantizar la ausencia de overfitting y la estabilidad del modelo (CV < 2%).

### 📂 Estructura del Proyecto
1.  **EDA:** Análisis de sesgos de marca y distribución bimodal de sentimientos.
2.  **Preprocessing:** Tokenización, eliminación de stopwords y lematización semántica.
3.  **Modeling:** Baseline vs. Modelo Optimizado con balanceo de clases.
4.  **Evaluation:** Reporte detallado de métricas y auditoría de estabilidad.

### 👤 Perfil Profesional
Este proyecto demuestra competencias en:
*   Diseño de soluciones de ML con impacto en negocio.
*   Capacidad analítica para la interpretación de métricas complejas.
*   Documentación técnica de alta calidad para equipos multidisciplinares.

---
