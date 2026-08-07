# 04 – Solución

## 1. Descripción de la solución

Como respuesta a la problemática identificada, **EnergiAI** implementa una solución integral basada en Ciencia de Datos, Machine Learning e Inteligencia Artificial para analizar información energética de viviendas y pequeños establecimientos.

La solución combina técnicas de análisis y transformación de datos, Ingeniería de Características (Feature Engineering), construcción de un Índice de Eficiencia Energética (IEE) y modelos de Machine Learning para transformar los datos de entrada en información útil para el usuario.

El flujo completo permite pasar desde los datos relacionados con el consumo energético hasta una clasificación del nivel de eficiencia y la generación de información complementaria mediante reglas de negocio.

---

## 2. Índice de Eficiencia Energética

El componente central de la metodología de clasificación es el **Índice de Eficiencia Energética (IEE)**.

El IEE permite representar el nivel de eficiencia energética mediante un valor comprendido entre **0 y 100**.

A partir del valor obtenido se establecen tres categorías:

| Rango | Clasificación |
|---|---|
| 80 – 100 | Eficiente |
| 50 – 79 | Moderado |
| 0 – 49 | Ineficiente |

Estas categorías son utilizadas como referencia para el proceso de clasificación desarrollado durante la etapa de Machine Learning.

La metodología utilizada para construir el IEE, las variables involucradas, la normalización y los criterios de clasificación se encuentran documentados en la sección **07 – IEE**.

---

## 3. Modelo de Machine Learning

A partir de los datos preparados y de las categorías generadas mediante el IEE, se entrenaron y evaluaron diferentes algoritmos de Machine Learning con el objetivo de seleccionar el modelo más adecuado para la clasificación energética.

El modelo seleccionado fue serializado y posteriormente integrado en el microservicio de Ciencia de Datos mediante el archivo:

```text
modelo.pkl
```