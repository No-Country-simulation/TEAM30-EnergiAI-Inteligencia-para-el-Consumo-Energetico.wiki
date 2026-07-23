# 15. Integración con Backend

Con el propósito de facilitar la integración del modelo de Machine Learning dentro de la solución, el equipo de Ciencia de Datos desarrollará un microservicio de Inteligencia Artificial utilizando FastAPI. Este servicio encapsulará el modelo entrenado y expondrá una API REST para que pueda ser consumida por el backend de la aplicación.

El modelo seleccionado será serializado en formato .pkl y cargado por el microservicio durante su inicialización, permitiendo ejecutar predicciones sin necesidad de repetir el proceso de entrenamiento.

El microservicio será responsable de:

- Recibir las solicitudes enviadas por el backend mediante una API REST.
- Validar y preparar los datos de entrada para el proceso de inferencia.
- Ejecutar el preprocesamiento y las transformaciones necesarias sobre los datos recibidos.
- Cargar y ejecutar el modelo de Machine Learning serializado (.pkl).
- Generar la clasificación del nivel de eficiencia energética.
- Calcular el Índice de Eficiencia Energética (IEE).
- Aplicar el motor de recomendaciones basado en reglas de negocio.
- Calcular los indicadores derivados, como el costo mensual estimado, el ahorro potencial y el EcoScore (si aplica).
- Construir y devolver la respuesta en formato JSON.

Por su parte, el backend desarrollado en Spring Boot consumirá la API expuesta por el microservicio e integrará las predicciones, indicadores y recomendaciones generadas por el modelo con el resto de la aplicación.

La comunicación entre ambos componentes se realizará mediante solicitudes HTTP utilizando mensajes en formato JSON, permitiendo mantener una arquitectura desacoplada que facilite el mantenimiento, la escalabilidad y la actualización independiente de cada componente.

---

## Respuesta esperada del microservicio

El microservicio devolverá una respuesta estructurada en formato JSON con la información necesaria para que el backend construya la respuesta final al usuario. Entre los principales datos se encuentran:

- Categoría de eficiencia energética.
- Índice de Eficiencia Energética (IEE).
- Nivel de confianza de la predicción (cuando el modelo lo permita).
- Costo mensual estimado.
- Ahorro potencial estimado.
- EcoScore (si aplica).
- Recomendaciones personalizadas.

**Nota:** La estructura definitiva de la respuesta será acordada conjuntamente entre los equipos de Ciencia de Datos y Backend durante la etapa de integración, garantizando la compatibilidad entre ambos componentes.