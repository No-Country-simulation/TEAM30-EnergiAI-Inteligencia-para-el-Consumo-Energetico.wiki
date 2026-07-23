# 10. Pipeline de Ciencia de Datos

El desarrollo de EnergiAI seguirá un pipeline de Ciencia de Datos que permitirá transformar los datos originales en un modelo de Machine Learning listo para ser integrado dentro de la solución. Cada etapa tiene un propósito específico y contribuye a garantizar la calidad de los datos, la confiabilidad del modelo y su correcta integración con la arquitectura del proyecto.

El pipeline propuesto comprende las siguientes fases:

---

**1. Recolección de datos**

Obtención de los datasets públicos seleccionados para el proyecto y verificación de su estructura, calidad y cobertura.

---

**2. Preparación y limpieza de datos**

Tratamiento de valores nulos, registros duplicados, datos inconsistentes y valores atípicos, asegurando la calidad del conjunto de datos utilizado durante el entrenamiento.

---

**3. Análisis Exploratorio de Datos (EDA)**

Análisis estadístico y visual del comportamiento de las variables con el objetivo de identificar patrones, correlaciones y posibles relaciones entre los diferentes factores que influyen en el consumo energético.

---

**4. Transformación de datos**

Adecuación de las variables mediante procesos como normalización, escalado, codificación de variables categóricas y otras transformaciones necesarias para el entrenamiento de los modelos.

---

**5. Ingeniería de Características (Feature Engineering)**

Construcción de nuevas variables derivadas que permitan representar de forma más precisa el comportamiento energético y mejorar la capacidad predictiva del modelo.

---

**6. Construcción del Índice de Eficiencia Energética (IEE)**

Definición y cálculo del Índice de Eficiencia Energética como variable derivada que servirá como base para la clasificación y generación de recomendaciones.

---

**7. Entrenamiento del modelo**

Entrenamiento y comparación de diferentes algoritmos supervisados con el objetivo de seleccionar el modelo con mejor desempeño para el problema planteado.

---

**8. Evaluación y validación**

Evaluación del rendimiento mediante métricas de clasificación, validación cruzada y análisis de la capacidad de generalización del modelo.

---

**9. Optimización del modelo**

Ajuste de hiperparámetros y selección de la configuración que ofrezca el mejor equilibrio entre precisión, robustez e interpretabilidad.

---

**10. Serialización del modelo**

Exportación del modelo entrenado en formato .pkl, permitiendo su reutilización sin necesidad de repetir el proceso de entrenamiento.

---

**11. Despliegue del microservicio de IA**

Implementación del modelo serializado dentro de un microservicio desarrollado con FastAPI, encargado de ejecutar la inferencia y devolver las predicciones mediante una API REST.

---

**12. Integración con el backend**

Consumo del microservicio por parte del backend desarrollado en Spring Boot, permitiendo que la aplicación procese las solicitudes de los usuarios y presente los resultados finales.

---

## Diagrama del pipeline
```text
Datasets
│
▼
Preparación de Datos
│
▼
EDA
│
▼
Feature Engineering
│
▼
Construcción del IEE
│
▼
Entrenamiento
│
▼
Evaluación
│
▼
Optimización
│
▼
Modelo (.pkl)
│
▼
Microservicio FastAPI
│
▼
Backend Spring Boot
│
▼
Frontend
```