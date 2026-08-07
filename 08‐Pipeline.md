# 08 – Pipeline de Ciencia de Datos

El pipeline de EnergiAI representa el flujo completo desde los datos originales hasta la integración del modelo de Machine Learning con el microservicio de Inteligencia Artificial.

El proceso se divide en etapas de análisis, preparación, modelado e integración.

---

## 1. Recolección de datos

Obtención de los datasets públicos utilizados como fuente para el desarrollo del proyecto.

Entre ellos se encuentran:

- Smart Home Energy Consumption
- Household Power Consumption (UCI)

Cada dataset fue analizado para determinar qué información podía aportar al proyecto.

---

## 2. Análisis Exploratorio de Datos (EDA)

Se realizó el análisis exploratorio de los datasets para identificar:

- características de los datos;
- distribución de las variables;
- valores nulos y registros inconsistentes;
- patrones de consumo;
- relaciones entre variables;
- características relevantes para el problema energético.

---

## 3. Preparación de los datos

A partir del dataset Smart Home se realizó la transformación de los registros originales a una unidad de análisis a nivel de hogar.

El proceso incluyó la agrupación mediante `Home ID` y la construcción de las variables utilizadas posteriormente por el modelo.

El resultado fue un dataset preparado para CD3 y compatible con las variables de entrada de la API.

---

## 4. Feature Engineering

Se construyeron las variables finales utilizadas por el modelo:

- `consumo_kwh`
- `cantidad_personas`
- `cantidad_equipos`
- `temperatura_exterior`
- `uso_horario_pico`

También se generó la variable derivada `consumo_persona`, utilizada durante la construcción del IEE.

---

## 5. Construcción del IEE

CD3 construyó el Índice de Eficiencia Energética utilizando:

- eficiencia asociada al consumo absoluto;
- eficiencia asociada al consumo por persona.

Ambos indicadores fueron normalizados mediante Min-Max y combinados mediante un promedio simple.

El resultado es un índice entre 0 y 100 que posteriormente permite generar las categorías:

- Eficiente
- Moderado
- Ineficiente

Las demás variables se conservaron como entradas del modelo y de la API, aunque no tuvieron una participación significativa en la construcción actual del IEE.

---

## 6. Entrenamiento y evaluación

CD3 utilizó el conjunto de entrenamiento para desarrollar y comparar diferentes algoritmos de Machine Learning.

Los modelos fueron evaluados mediante métricas de clasificación con el objetivo de seleccionar el modelo más adecuado para el problema.

Posteriormente, el modelo seleccionado fue serializado para su utilización durante la inferencia.

---

## 7. Modelo entrenado

El modelo seleccionado fue almacenado en formato:

`modelo.pkl`

Este archivo permite utilizar el modelo entrenado sin repetir el proceso de entrenamiento.

---

## 8. Microservicio de Inteligencia Artificial

El modelo fue integrado en un microservicio desarrollado con **FastAPI**.

El microservicio recibe las variables definidas en el contrato de la API, ejecuta la inferencia y devuelve los resultados del análisis energético.

Entre los resultados se encuentran:

- categoría energética;
- IEE;
- probabilidad de la predicción;
- costo estimado;
- ahorro potencial;
- recomendaciones.

---

## 9. Reglas de negocio

Después de obtener la predicción del modelo, el microservicio aplica las reglas de negocio definidas para EnergiAI.

Estas reglas permiten complementar la predicción con información orientada al usuario, como:

- estimación del costo energético;
- ahorro potencial mensual;
- ahorro potencial anual;
- recomendaciones de eficiencia energética.

---

## 10. Integración con Backend

El microservicio FastAPI queda preparado para ser consumido por el backend desarrollado en **Spring Boot**.

El flujo general es:

```text
Datos del usuario
        │
        ▼
Backend Spring Boot
        │
        ▼
Microservicio FastAPI
        │
        ▼
Validación de datos
        │
        ▼
Modelo Machine Learning
        │
        ▼
    Predicción
        │
        ▼
Reglas de negocio
        │
        ▼
Costo + Ahorro + Recomendaciones
        │
        ▼
Respuesta al Backend
```

El flujo completo del proyecto:

```text
Datasets públicos
        │
        ▼
EDA
        │
        ▼
Preparación de datos
        │
        ▼
Dataset a nivel de hogar
        │
        ▼
Feature Engineering
        │
        ▼
Construcción del IEE
        │
        ▼
Entrenamiento y evaluación
        │
        ▼
Modelo seleccionado (.pkl)
        │
        ▼
Microservicio FastAPI
        │
        ▼
Reglas de negocio
        │
        ▼
Backend Spring Boot
        │
        ▼
Aplicación / Frontend
```

