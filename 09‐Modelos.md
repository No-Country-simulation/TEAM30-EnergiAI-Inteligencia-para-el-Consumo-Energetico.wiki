# 09 – Modelos de Machine Learning

Una vez construido el **Índice de Eficiencia Energética (IEE)** y definida la variable objetivo, CD3 realizó el entrenamiento y evaluación de diferentes algoritmos de clasificación.

El objetivo fue seleccionar el modelo con mejor desempeño para clasificar los hogares en las categorías **Eficiente, Moderado e Ineficiente**.

## Modelos evaluados

Se entrenaron tres algoritmos de clasificación:

| Modelo | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Decision Tree | 0.96 | 0.96 | 0.96 | 0.96 |
| Random Forest | 0.98 | 0.98 | 0.98 | 0.98 |
| Gradient Boosting | **0.99** | **0.99** | **0.99** | **0.99** |

La evaluación se realizó utilizando el conjunto de prueba entregado por CD2, manteniendo separados los datos utilizados para el entrenamiento y la evaluación.

Las métricas fueron calculadas mediante promedio ponderado (`weighted average`), considerando el ligero desbalance existente entre las categorías. 

## Modelo seleccionado

El modelo seleccionado para EnergiAI fue **Gradient Boosting**, al obtener el mejor desempeño en las métricas evaluadas.

Además de los resultados cuantitativos, se analizaron las matrices de confusión para verificar el comportamiento del modelo frente a las tres categorías de eficiencia.

Gradient Boosting presentó la menor cantidad de errores, clasificando correctamente la totalidad de los hogares Moderados e Ineficientes y registrando únicamente un error dentro de la categoría Eficiente. 

Por estos resultados, fue seleccionado como el modelo definitivo de clasificación de EnergiAI y posteriormente serializado para su integración con el microservicio FastAPI.

## Importancia de las variables

Se realizó un análisis de importancia de variables sobre el modelo Gradient Boosting.

Los resultados mostraron que:

1. `consumo_kwh` presenta la mayor influencia.
2. `cantidad_personas` presenta la segunda mayor influencia.
3. Las demás variables presentan una influencia considerablemente menor en el modelo actual.

Este comportamiento es consistente con la metodología utilizada para construir el IEE, donde el consumo absoluto y el consumo relativo por persona constituyen los principales indicadores de eficiencia. 

La menor importancia actual de algunas variables no implica que deban eliminarse del contrato de la API. Estas se mantienen como parte de la estructura de entrada definida para EnergiAI y podrán adquirir mayor relevancia en futuras versiones si se incorporan nuevos datos con mayor variabilidad y capacidad explicativa.

## Evaluación del modelo

La evaluación consideró:

- **Accuracy:** desempeño general de clasificación.
- **Precision:** proporción de predicciones correctas dentro de cada clase predicha.
- **Recall:** capacidad para identificar correctamente los casos de cada categoría.
- **F1 Score:** equilibrio entre Precision y Recall.
- **Matriz de Confusión:** análisis de aciertos y errores por categoría.

Los resultados obtenidos muestran que los tres modelos lograron un desempeño elevado, siendo **Gradient Boosting** el modelo con mejores resultados globales. :contentReference[oaicite:3]{index=3}

## Integración del modelo

El modelo seleccionado fue serializado en formato `.pkl` para permitir su utilización durante la inferencia sin repetir el proceso de entrenamiento.

Posteriormente fue integrado en el microservicio desarrollado con **FastAPI**.

El flujo de inferencia es:

```text
Datos de entrada
       ↓
Microservicio FastAPI
       ↓
Gradient Boosting
       ↓
Predicción
       ↓
Categoría + Probabilidad
       ↓
Reglas de negocio
       ↓
Respuesta final
```
El modelo se encuentra actualmente integrado y funcionando dentro del microservicio de Inteligencia Artificial.

## Evolución futura

El modelo actual constituye la primera versión predictiva de EnergiAI y sus resultados están condicionados por las características y variabilidad de los datos utilizados durante el entrenamiento.

La incorporación de nuevos datasets permitirá reevaluar la importancia de las variables, el desempeño del modelo y la metodología del IEE.

De esta manera, el modelo podrá evolucionar sin necesidad de modificar el contrato establecido para la API.


