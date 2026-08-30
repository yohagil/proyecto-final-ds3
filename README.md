# proyecto-final-ds3

# Clasificación de Géneros Cinematográficos con NLP y Deep Learning 🎬🤖

Este proyecto final de la diplomatura de Data Science III integra técnicas de Procesamiento de Lenguaje Natural (NLP) y Deep Learning para resolver un problema de clasificación de textos multicategoría. Utilizando un conjunto de datos con fragmentos de guiones y tramas de películas, el modelo es capaz de predecir a qué género cinematográfico pertenecen.

## Motivación y Audiencia
La motivación principal es automatizar la categorización de contenido narrativo. Este modelo está dirigido a plataformas de streaming, productoras de cine y bases de datos cinematográficas (como IMDb) que necesitan etiquetar grandes volúmenes de texto de manera eficiente, reduciendo el trabajo manual.

## Contexto Comercial
En la industria del entretenimiento, la correcta catalogación del contenido es vital para el éxito de los motores de recomendación. Clasificar erróneamente una película puede resultar en una mala experiencia de usuario y pérdida de retención. Automatizar este proceso con Deep Learning reduce costos operativos y mejora la precisión y escalabilidad de los catálogos.

## Contexto Analítico
Se partió de un dataset en formato CSV con 22.579 registros. El reto analítico consistió en extraer características numéricas de textos no estructurados (guiones/tramas) mediante técnicas de NLP (TF-IDF) y construir una Red Neuronal profunda capaz de aprender los patrones semánticos que diferencian a un género de otro, lidiando con un marcado desbalance de clases.

## Preguntas e Hipótesis a Resolver
* **Hipótesis:** Existen patrones de vocabulario lo suficientemente distintivos en los guiones para separar géneros complejos (como *thriller* y *drama*) utilizando modelos computacionales.
* **Pregunta:** ¿Puede una red neuronal profunda superar el rendimiento de una clasificación aleatoria en un problema multiclase desbalanceado?

## Objetivos del Proyecto
1. Realizar un **Análisis Exploratorio de Datos (EDA)** para comprender la distribución de las clases y características de los textos.
2. Aplicar técnicas de **Preprocesamiento de NLP** (limpieza de ruido, eliminación de stopwords y vectorización TF-IDF).
3. Construir, entrenar y optimizar una **Red Neuronal** en Keras/TensorFlow para la clasificación multiclase.

---

## Metodología y Fases de Desarrollo

### 1. Lectura de Datos y Análisis Exploratorio (EDA)
* **Importación:** Carga del dataset de forma remota vía GitHub.
* **Distribución de clases:** Se identificó un fuerte desbalance, siendo el *Drama* y *Thriller* las clases mayoritarias.
* **Longitud:** La longitud de los textos es uniforme (aprox. 1000 caracteres por registro).
* **Nubes de palabras:** Se detectó vocabulario específico y formatos de guion (*INT*, *EXT*) que aportan al contexto predictivo.

### 2. Preprocesamiento de Datos (NLP)
* **Limpieza de textos:** Se utilizaron expresiones regulares (`re`) para pasar a minúsculas y eliminar caracteres especiales.
* **Stopwords:** Se filtraron palabras vacías utilizando la librería `nltk`.
* **Codificación y División:** Transformación de la variable objetivo con `LabelEncoder` y split del dataset (80% Train / 20% Test).
* **Vectorización:** Aplicación de `TfidfVectorizer` limitando a las 5,000 características más importantes.

### 3. Construcción y Entrenamiento de la Red Neuronal (Modelo Base)
Se diseñó un modelo base secuencial con capas densas y activación ReLU. Durante el entrenamiento inicial, se diagnosticó un claro fenómeno de **sobreajuste (overfitting)** a partir de la época 4, donde la red memorizaba los datos de entrenamiento pero perdía capacidad de generalización frente a los datos de validación.

### 4. Mejora de la Red Neuronal y Evaluación Final
Para corregir el sobreajuste y optimizar el rendimiento, se implementaron las siguientes mejoras:
* Adición de una capa oculta extra para mayor profundidad.
* Incremento de la regularización mediante capas **Dropout** más agresivas (0.6 y 0.4).
* Implementación de **Early Stopping** para detener el entrenamiento en el punto de pérdida mínima y restaurar los mejores pesos.

---

## Conclusiones Finales
* **Éxito en la Clasificación:** El modelo final demostró ser altamente robusto para las clases principales, logrando un *f1-score* de ~0.90 para géneros como *drama*, *thriller* y *action*. Esto valida positivamente la hipótesis principal del proyecto.
* **Control de Sobreajuste:** Las técnicas de regularización y *Early Stopping* funcionaron a la perfección, deteniendo el aprendizaje en la época óptima y evitando la memorización.
* **Oportunidades de Mejora:** El modelo tuvo dificultades prediciendo clases minoritarias (ej. *romance*), lo cual es una consecuencia directa del desbalance extremo de los datos (apenas 13 muestras de prueba). Como trabajo futuro, se recomienda aplicar técnicas de balanceo como *SMOTE* o recolección de nuevas muestras para robustecer las predicciones en la "cola larga" de los géneros.

---
**Tecnologías utilizadas:** Python, Pandas, Matplotlib, Seaborn, NLTK, Scikit-Learn, TensorFlow, Keras.
