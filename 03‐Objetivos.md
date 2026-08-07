# 03 – Objetivos

## 1. Objetivo General

Desarrollar una solución integral basada en Ciencia de Datos, Machine Learning e Inteligencia Artificial que permita analizar el comportamiento energético de viviendas, calcular un Índice de Eficiencia Energética (IEE), clasificar el nivel de eficiencia y generar información útil para optimizar el consumo energético y estimar su impacto económico.

La solución integra un modelo de Machine Learning dentro de un microservicio REST desarrollado con FastAPI, complementado con reglas de negocio para generar costos estimados, ahorro potencial y recomendaciones de optimización.

---

## 2. Objetivos Específicos

Para alcanzar el objetivo general, EnergiAI contempla los siguientes objetivos específicos:

- **Analizar patrones de consumo energético** a partir de datasets públicos utilizados durante las diferentes etapas del proyecto.

- **Preparar y transformar los datos** mediante procesos de limpieza, validación, agregación e ingeniería de características, obteniendo un conjunto de datos adecuado para el modelado a nivel de hogar.

- **Definir las variables utilizadas por el modelo**, estableciendo su correspondencia con los datos que posteriormente recibe el microservicio de análisis energético.

- **Construir un Índice de Eficiencia Energética (IEE)** que permita representar mediante una escala de 0 a 100 el nivel de eficiencia energética de cada hogar.

- **Generar las categorías de eficiencia energética** a partir del IEE, estableciendo los niveles:
  - Eficiente
  - Moderado
  - Ineficiente

- **Aplicar técnicas de Ingeniería de Características (Feature Engineering)** para transformar y consolidar la información disponible a nivel de hogar.

- **Entrenar y comparar diferentes algoritmos de Machine Learning**, evaluando su comportamiento para seleccionar el modelo más adecuado para la clasificación energética.

- **Evaluar el desempeño del modelo** mediante métricas de clasificación y herramientas de análisis que permitan verificar su comportamiento y estabilidad.

- **Analizar la importancia de las variables utilizadas por el modelo**, con el objetivo de comprender qué características tienen mayor influencia en la clasificación energética obtenida.

- **Integrar el modelo seleccionado en un microservicio desarrollado con FastAPI**, permitiendo ejecutar inferencias mediante una API REST.

- **Implementar reglas de negocio sobre los resultados del modelo**, incorporando cálculos de costo estimado, ahorro potencial y generación de recomendaciones.

- **Proporcionar una respuesta estructurada al Backend**, conteniendo la clasificación energética, IEE, probabilidad de predicción y los resultados derivados de las reglas de negocio.

- **Preparar la solución para su integración con el Backend desarrollado en Spring Boot** y su posterior despliegue en Oracle Cloud Infrastructure (OCI).