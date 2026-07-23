# 11. Modelos de Machine Learning

Con el objetivo de identificar el algoritmo más adecuado para el problema de clasificación del nivel de eficiencia energética, se evaluarán distintos modelos supervisados de Machine Learning.

La estrategia consiste en comenzar con modelos base de fácil interpretación y posteriormente comparar su desempeño con modelos de ensamble más robustos.

---

## Modelos base

Los modelos iniciales permitirán establecer una línea base de comparación y comprender el comportamiento general de los datos.

| Modelo | Justificación |
|--------|---------------|
| Regresión Logística | Modelo base para problemas de clasificación. Ofrece alta interpretabilidad y permite establecer una referencia inicial. |
| Árbol de Decisión | Facilita la interpretación de las reglas de clasificación y permite identificar las variables más relevantes. |
| Random Forest | Reduce el sobreajuste de los árboles individuales y suele ofrecer un excelente equilibrio entre precisión e interpretabilidad. |

---

## Criterios de selección

La elección del modelo definitivo no dependerá únicamente de la exactitud obtenida, sino del equilibrio entre diferentes criterios de evaluación.

Se considerarán aspectos como:

- Desempeño predictivo
- Capacidad de generalización
- Robustez frente al sobreajuste
- Interpretabilidad del modelo
- Tiempo de entrenamiento e inferencia
- Facilidad de integración dentro del microservicio de Inteligencia Artificial

El modelo que presente el mejor equilibrio entre estos factores será serializado en formato .pkl e integrado en el microservicio desarrollado con FastAPI para su consumo desde el backend.

---

# 12. Evaluación del Modelo

Una vez entrenados los modelos de Machine Learning, se realizará un proceso de evaluación y comparación con el objetivo de seleccionar la alternativa que ofrezca el mejor equilibrio entre desempeño, capacidad de generalización e interpretabilidad.

La evaluación se llevará a cabo utilizando un conjunto de datos independiente del entrenamiento y, cuando sea apropiado, mediante técnicas de validación cruzada (Cross Validation) para estimar la capacidad del modelo de responder correctamente ante datos no vistos previamente.

Los modelos candidatos serán comparados utilizando las siguientes métricas de clasificación:

| Métrica | Descripción | Objetivo |
|---------|-------------|----------|
| Accuracy | Proporción de predicciones correctas sobre el total de observaciones. | Medir el desempeño general del modelo. |
| Precision | Proporción de predicciones positivas correctas respecto al total de predicciones positivas. | Reducir falsos positivos. |
| Recall | Capacidad del modelo para identificar correctamente los casos positivos. | Reducir falsos negativos. |
| F1-Score | Media armónica entre Precision y Recall. | Evaluar el equilibrio entre ambas métricas. |

---

## Análisis complementario

Además de las métricas anteriores, se emplearán herramientas adicionales para comprender el comportamiento del modelo durante el proceso de validación.

Entre ellas se incluyen:

- Matriz de Confusión, para analizar los aciertos y errores de clasificación por categoría
- Curva ROC y Área Bajo la Curva (AUC), cuando el modelo y la naturaleza del problema lo permitan, con el fin de evaluar su capacidad discriminativa
- Importancia de variables, para identificar cuáles atributos tienen mayor influencia en las predicciones y facilitar la interpretación de los resultados

---

## Criterios para la selección del modelo

La elección del modelo definitivo no dependerá exclusivamente de la métrica de mayor precisión, sino del equilibrio entre los siguientes criterios:

- Desempeño predictivo
- Capacidad de generalización
- Robustez frente al sobreajuste
- Interpretabilidad
- Tiempo de entrenamiento e inferencia
- Facilidad de integración dentro del microservicio desarrollado con FastAPI

El modelo seleccionado será serializado en formato .pkl e incorporado al microservicio de Inteligencia Artificial para su posterior integración con el backend.