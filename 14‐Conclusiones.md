# 15. Conclusiones

EnergiAI permitió desarrollar una solución basada en Ciencia de Datos e Inteligencia Artificial orientada al análisis del consumo energético de viviendas y pequeños establecimientos.

Durante el desarrollo se completaron las principales etapas del proyecto, desde el análisis y preparación de los datos hasta la construcción del Índice de Eficiencia Energética (IEE), el entrenamiento y evaluación del modelo de Machine Learning y su integración dentro de un microservicio desarrollado con FastAPI.

El modelo permite obtener una clasificación del nivel de eficiencia energética y, posteriormente, el microservicio aplica reglas de negocio para complementar la predicción con indicadores económicos y recomendaciones orientadas a mejorar el consumo energético.

La separación entre el modelo de Machine Learning, el microservicio de Inteligencia Artificial y el Backend permite mantener una arquitectura modular, facilitando el mantenimiento y la evolución independiente de los diferentes componentes.

Asimismo, se estableció un contrato de comunicación mediante API REST que permite al Backend desarrollado con Spring Boot consumir los resultados generados por el microservicio de Inteligencia Artificial.

La solución queda preparada para continuar con las etapas de integración y despliegue en Oracle Cloud Infrastructure (OCI), así como para futuras mejoras del modelo mediante nuevos datos y variables que permitan ampliar su capacidad de análisis.

En conjunto, EnergiAI demuestra cómo la Ciencia de Datos puede integrarse con una arquitectura de software para transformar datos de consumo energético en información útil, indicadores comprensibles y recomendaciones orientadas a la eficiencia y al ahorro.