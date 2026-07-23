# 4. Propuesta de Solución

Como respuesta a la problemática identificada, se propone el desarrollo de EnergiAI, una solución integral basada en Ciencia de Datos e Inteligencia Artificial para analizar el consumo energético de viviendas y pequeños establecimientos.

La propuesta combina técnicas de análisis de datos, ingeniería de características y modelos de Machine Learning para transformar información de consumo en indicadores útiles que faciliten la toma de decisiones por parte del usuario.

El componente central de la solución será la construcción de un Índice de Eficiencia Energética (IEE), diseñado para representar el comportamiento energético de cada vivienda mediante un puntaje cuantitativo obtenido a partir de múltiples variables relevantes del consumo.

Con base en este índice, cada registro será clasificado en una de las siguientes categorías:

| Rango | Clasificación |
|-------|---------------|
| 80 – 100 | Eficiente |
| 50 – 79 | Moderado |
| 0 – 49 | Ineficiente |

A diferencia de una clasificación basada únicamente en reglas fijas o etiquetas arbitrarias, el IEE proporcionará un criterio cuantitativo que permitirá evaluar de forma objetiva el nivel de eficiencia energética de cada caso.

El modelo entrenado será desplegado en un microservicio desarrollado con FastAPI, responsable de ejecutar las predicciones y generar recomendaciones inteligentes. Dicho microservicio será consumido por el backend mediante una API REST, permitiendo integrar las capacidades de Inteligencia Artificial dentro de la aplicación de manera desacoplada y escalable.

Como resultado, el usuario recibirá un análisis completo que incluirá:

- Índice de Eficiencia Energética (IEE)
- Clasificación del nivel de eficiencia
- Nivel de confianza de la predicción
- Estimación del costo energético mensual
- Proyección del ahorro potencial
- Recomendaciones personalizadas para optimizar el consumo

La solución está diseñada para facilitar su despliegue sobre Oracle Cloud Infrastructure (OCI), permitiendo una arquitectura modular, escalable y preparada para futuras ampliaciones.