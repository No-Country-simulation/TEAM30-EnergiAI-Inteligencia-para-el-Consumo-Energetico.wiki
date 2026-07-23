# 13. Generación de Recomendaciones Inteligentes

Uno de los principales objetivos de EnergiAI es transformar los resultados obtenidos por el modelo de Machine Learning en recomendaciones claras, personalizadas y accionables que ayuden al usuario a mejorar su eficiencia energética.

Una vez calculado el Índice de Eficiencia Energética (IEE) y determinada la categoría correspondiente, el sistema analizará las variables que más influyeron en la predicción para generar sugerencias adaptadas al perfil energético de cada vivienda o establecimiento.

Las recomendaciones estarán sustentadas en tres fuentes principales:

- Los resultados obtenidos por el modelo de Machine Learning.
- Reglas de negocio definidas por el equipo.
- Buenas prácticas de eficiencia energética.

De esta manera, el sistema podrá ofrecer recomendaciones diferentes para cada usuario según sus hábitos de consumo y las características de su vivienda.

---

## Ejemplos de recomendaciones

| Situación detectada | Recomendación |
|---------------------|---------------|
| Alto consumo durante horas pico | Reprogramar actividades de alto consumo hacia horarios de menor demanda cuando sea posible. |
| Elevado consumo por equipo | Revisar el estado de los equipos con mayor consumo y evaluar su mantenimiento o sustitución. |
| Consumo por persona superior al promedio | Promover hábitos de uso responsable entre los habitantes de la vivienda. |
| Baja eficiencia energética | Implementar medidas de ahorro como iluminación LED, uso eficiente de electrodomésticos y control del consumo en espera (stand-by). |
| Diferencia significativa entre consumo esperado y real | Analizar posibles pérdidas de energía o patrones de consumo ineficientes. |

---

## Motor de recomendaciones

El sistema generará las recomendaciones utilizando un motor de inferencia basado en reglas, que combinará la clasificación obtenida por el modelo con información derivada del análisis de las variables más relevantes.

Este enfoque permitirá ofrecer sugerencias comprensibles, consistentes y orientadas a la toma de decisiones, facilitando que el usuario identifique acciones concretas para optimizar su consumo energético.