# Análisis de Sentimientos en Twitter con NLP

## 📝 Descripción
Este proyecto aplica técnicas avanzadas de Procesamiento de Lenguaje Natural para clasificar el sentimiento de tweets. El objetivo es comparar diferentes métodos de vectorización de texto y algoritmos de clasificación para determinar cuál identifica con mayor precisión si un comentario es positivo, negativo o neutro.

## 🛠️ Herramientas y Tecnologías
• Lenguaje: Python 3.x. 
• Librerías: Pandas, Scikit-Learn, XGBoost, Gensim (Word2Vec), NLTK. 
• Técnicas de Vectorización: * Bag of Words (BoW). * TF-IDF (Term Frequency - Inverse Document Frequency). * Word2Vec (Embeddings semánticos). 
• Algoritmos: Regresión Logística y XGBoost.

## 📊 Dashboard / Resultados
El proyecto destaca por una comparativa exhaustiva de rendimiento entre modelos lineales y basados en árboles:

1. Desempeño con Regresión Logística (Modelo Lineal)
- TF-IDF: 0.7848 (Mejor resultado para este modelo).
- BoW: 0.7735.
- Word2Vec: 0.7539.
Conclusión: Para modelos lineales, TF-IDF es más efectivo al resaltar palabras clave en relación con el corpus general.

2. Desempeño con XGBoost (Modelo de Árboles)

- Word2Vec: 0.7624 (Mejor resultado para este modelo).
- BoW: 0.5312.
- TF-IDF: 0.5161.
Conclusión: XGBoost se beneficia enormemente de las representaciones densas y semánticas de Word2Vec, mientras que sufre con la dispersión de BoW y TF-IDF.

3. Hallazgos Principales

Se logró capturar relaciones semánticas complejas mediante Word2Vec, lo que permitió que modelos no lineales como XGBoost superaran significativamente su rendimiento base.
El preprocesamiento fue crucial para estabilizar la precisión por encima del 75% en la mayoría de las configuraciones.
