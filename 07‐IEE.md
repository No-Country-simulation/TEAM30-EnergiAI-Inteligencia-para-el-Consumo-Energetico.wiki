# 9. Índice de Eficiencia Energética (IEE)

Como elemento central de la solución, se propone la construcción de un Índice de Eficiencia Energética (IEE), diseñado para representar mediante un único valor el nivel de eficiencia del consumo energético de una vivienda o pequeño establecimiento.

El IEE será una variable derivada obtenida a partir del análisis conjunto de múltiples indicadores relacionados con el consumo energético. Su objetivo será transformar diferentes características del consumo en un puntaje único, facilitando tanto la clasificación del usuario como la generación de recomendaciones personalizadas.

Inicialmente, el índice considerará variables como:

- Consumo energético total
- Consumo durante horarios de mayor demanda
- Consumo por persona
- Consumo por equipo eléctrico
- Características de la vivienda
- Condiciones ambientales
- Variables derivadas obtenidas mediante Ingeniería de Características (Feature Engineering)

La metodología exacta para el cálculo del IEE será definida durante la etapa de modelado, utilizando los resultados del Análisis Exploratorio de Datos (EDA), la importancia de las variables y las pruebas realizadas con los modelos de Machine Learning.

El índice será normalizado en una escala de 0 a 100, donde valores más altos representarán un mayor nivel de eficiencia energética.

---

## Clasificación propuesta

| Rango del IEE | Nivel de eficiencia |
|---------------|---------------------|
| 80 – 100 | Eficiente |
| 50 – 79 | Moderado |
| 0 – 49 | Ineficiente |

Estos rangos representan una propuesta inicial y podrán ajustarse durante el desarrollo del proyecto en función de los resultados obtenidos en las etapas de experimentación y validación del modelo.

Una vez calculado el IEE, este será utilizado por el modelo de Machine Learning para generar la clasificación correspondiente y alimentar el motor de recomendaciones inteligentes que consumirá el backend a través del microservicio de Inteligencia Artificial.