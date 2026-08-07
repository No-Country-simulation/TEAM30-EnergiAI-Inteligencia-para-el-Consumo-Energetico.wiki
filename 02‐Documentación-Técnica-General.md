# ⚡ EnergiAI – Documentación Técnica General

**Hackathon ONE G9 – Alura + Oracle + No Country**

---

## 1. Introducción

El crecimiento del consumo energético representa uno de los principales desafíos para los hogares y pequeños establecimientos, tanto por su impacto económico como por la necesidad de promover un uso más eficiente y sostenible de los recursos.

Aunque los usuarios conocen el valor reflejado en su factura eléctrica, generalmente desconocen cuáles son los hábitos, características y condiciones que pueden estar relacionados con su nivel de consumo energético.

En respuesta a esta problemática, **EnergiAI** es una solución basada en **Ciencia de Datos, Machine Learning e Inteligencia Artificial** que permite analizar información energética de un hogar, calcular un **Índice de Eficiencia Energética (IEE)**, clasificar su nivel de eficiencia y generar información orientada a la optimización del consumo.

La solución fue desarrollada mediante un flujo que integra diferentes etapas de Ciencia de Datos y desarrollo de software. El proceso comienza con la preparación y transformación de los datos, continúa con la construcción del IEE y el entrenamiento del modelo predictivo, y finaliza con un microservicio REST encargado de ejecutar el modelo y aplicar las reglas de negocio.

El microservicio de Ciencia de Datos fue desarrollado utilizando **FastAPI** y actualmente cuenta con el modelo de Machine Learning integrado y funcionando. El servicio recibe los datos de entrada, realiza la inferencia correspondiente y devuelve el resultado de clasificación junto con los cálculos y recomendaciones definidos para la solución.

El Backend, desarrollado con **Spring Boot**, será el encargado de integrarse con este microservicio para incorporar las capacidades de análisis energético dentro de la aplicación principal.

---

## 2. Objetivo General

Desarrollar una solución integral basada en Ciencia de Datos e Inteligencia Artificial que permita analizar el comportamiento energético de viviendas y pequeños establecimientos, calcular un **Índice de Eficiencia Energética (IEE)**, clasificar el nivel de eficiencia del consumo y generar información orientada a optimizar el uso de la energía, reducir el costo económico asociado y promover hábitos de consumo sostenibles.

La solución integra un modelo de Machine Learning dentro de un microservicio REST desarrollado con FastAPI, permitiendo separar la lógica de inferencia y análisis energético del Backend principal.

Esta arquitectura facilita la integración entre los componentes de Ciencia de Datos y Backend, manteniendo responsabilidades independientes y permitiendo la evolución futura del modelo sin necesidad de modificar la lógica principal de la aplicación.

---

## 3. Arquitectura General de la Solución

EnergiAI está organizado en diferentes componentes que participan en el procesamiento de una solicitud de análisis energético.

```text
                    USUARIO
                       │
                       ▼
              ┌─────────────────┐
              │  Backend         │
              │  Spring Boot     │
              └────────┬────────┘
                       │
                       │ HTTP / REST
                       ▼
              ┌─────────────────┐
              │ Microservicio   │
              │ FastAPI         │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │ Validación y    │
              │ preparación     │
              │ de datos        │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │ Modelo ML       │
              │ modelo.pkl      │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │ Predicción      │
              │ Categoría       │
              │ Probabilidad    │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │ Reglas de       │
              │ negocio         │
              └────────┬────────┘
                       │
             ┌─────────┼─────────┐
             ▼         ▼         ▼
           Costo     Ahorro   Recomendaciones
                       │
                       ▼
              ┌─────────────────┐
              │ Respuesta REST  │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │ Backend         │
              │ Spring Boot     │
              └─────────────────┘
```
## 4. Flujo de procesamiento

El flujo general de EnergiAI se encuentra dividido en las siguientes etapas:

### 4.1. Preparación de los datos

Los datasets utilizados durante el desarrollo fueron analizados y preparados para obtener una estructura adecuada para el modelado energético.

El proceso incluyó:

- Análisis exploratorio
- Limpieza y validación
- Transformación de los datos
- Construcción de variables
- Agrupación de la información a nivel de hogar
- Separación de los conjuntos de entrenamiento y prueba

La preparación de los datos se encuentra documentada en la sección correspondiente a Ciencia de Datos.

---

### 4.2. Construcción del Índice de Eficiencia Energética

A partir de las variables preparadas se construyó el **Índice de Eficiencia Energética (IEE)**.

El IEE permite representar el nivel de eficiencia energética mediante un valor comprendido entre 0 y 100.

Este índice posteriormente permite establecer las categorías utilizadas por el modelo:

- **Eficiente**
- **Moderado**
- **Ineficiente**

La metodología completa utilizada para construir y normalizar el IEE se encuentra documentada en la sección 07 – IEE.

---

### 4.3. Entrenamiento del modelo

El IEE se utiliza como referencia para generar las categorías que permiten entrenar el modelo de clasificación.

Durante esta etapa se evaluaron diferentes algoritmos de Machine Learning y se seleccionó el modelo con mejor comportamiento según las métricas definidas durante el proceso de evaluación.

El modelo seleccionado fue posteriormente serializado y entregado como:

```text
modelo.pkl
```
### 4.4. Inferencia mediante FastAPI

El microservicio desarrollado con FastAPI recibe los datos correspondientes al análisis energético.

El flujo de inferencia es:

```text
Solicitud HTTP
      │
      ▼
Validación de entrada
      │
      ▼
Preparación de datos
      │
      ▼
Carga del modelo
      │
      ▼
Predicción
      │
      ▼
Categoría + Probabilidad
      │
      ▼
Reglas de negocio
      │
      ▼
Respuesta final
```
### 4.5. Aplicación de reglas de negocio

Después de obtener la predicción del modelo, el microservicio aplica las reglas de negocio definidas para EnergiAI.

Estas reglas permiten complementar el resultado predictivo con información adicional como:

- Costo estimado mensual
- Ahorro potencial mensual
- Ahorro potencial anual
- Recomendaciones de optimización

De esta manera, el modelo de Machine Learning se encarga de la clasificación, mientras que la lógica de negocio transforma dicha predicción en información útil para el usuario.

---
## 5. Datos de entrada del sistema

La interfaz definida para el análisis energético utiliza información relacionada con el consumo y las características del hogar.

La estructura utilizada por el microservicio se documenta en detalle en la sección correspondiente a la API REST.

### Ejemplo:

```json
{
  "consumo_kwh": 420,
  "cantidad_personas": 4,
  "cantidad_equipos": 10,
  "temperatura_exterior": 28,
  "uso_horario_pico": true
}
```
Estas variables representan la información utilizada por el flujo de análisis energético definido para el proyecto.

---

## 6. Resultado del análisis

El microservicio devuelve el resultado de la predicción y los cálculos derivados de las reglas de negocio.

### Resultado del modelo

```json
{
  "categoria": "Moderado",
  "probabilidad": 0.86
}
```
### Resultado final

```json
{
  "categoria": "Moderado",
  "probabilidad": 0.86,
  "costo_estimado_mensual": 315.00,
  "ahorro_potencial_mensual": 31.50,
  "ahorro_potencial_anual": 378.00,
  "recomendaciones": [
    "Reducir el uso de equipos durante los horarios pico.",
    "Revisar los equipos con mayor consumo energético.",
    "Optimizar el uso de electrodomésticos."
  ]
} 
```

El detalle de cada componente de la respuesta se encuentra documentado en las secciones de IEE, Modelos, Recomendaciones, Impacto Económico y API REST.
## 7. Separación de responsabilidades

La arquitectura mantiene una separación entre las responsabilidades de Ciencia de Datos, el microservicio de inferencia y el Backend.

| Componente | Responsabilidad |
|------------|-----------------|
| Ciencia de Datos | Análisis, preparación de datos, IEE y entrenamiento del modelo |
| Modelo ML | Clasificación del nivel de eficiencia |
| FastAPI | Exposición del modelo mediante API REST e inferencia |
| Reglas de negocio | Cálculos económicos y generación de recomendaciones |
| Spring Boot | Gestión de la aplicación principal e integración con el microservicio |
| PostgreSQL | Persistencia de la información de la aplicación |
| Swagger / OpenAPI | Documentación de los endpoints del Backend |

Esta separación permite que cada componente evolucione de manera independiente y facilita el mantenimiento de la solución.

---

## 8. Tecnologías utilizadas

### Ciencia de Datos y Machine Learning
- Python
- Pandas
- NumPy
- scikit-learn
- Jupyter Notebook

### Microservicio de Inteligencia Artificial
- Python
- FastAPI
- Uvicorn
- Pydantic

### Backend
- Java
- Spring Boot
- Maven
- Swagger / OpenAPI

### Base de Datos
- PostgreSQL

### Infraestructura
- Oracle Cloud Infrastructure (OCI)

---

## 9. Estado actual del proyecto

El proyecto cuenta actualmente con las principales etapas de Ciencia de Datos y el microservicio de inferencia implementados y funcionales.

### Etapas completadas

- ✅ Análisis exploratorio de los datasets.
- ✅ Preparación y transformación de los datos.
- ✅ Construcción del dataset a nivel de hogar.
- ✅ Construcción del Índice de Eficiencia Energética (IEE).
- ✅ Generación de las categorías de eficiencia.
- ✅ Entrenamiento y evaluación del modelo.
- ✅ Selección y serialización del modelo.
- ✅ Desarrollo del microservicio REST con FastAPI.
- ✅ Integración del modelo `modelo.pkl`.
- ✅ Implementación de las reglas de negocio.
- ✅ Cálculo del costo estimado y ahorro potencial.
- ✅ Generación de recomendaciones.
- ✅ Validación de la respuesta mediante el endpoint REST.

### Etapas pendientes

La siguiente etapa corresponde a la **integración del microservicio de Ciencia de Datos con el Backend desarrollado en Spring Boot**.

Posteriormente se continuará con:

- integración de los componentes en Oracle Cloud Infrastructure (OCI);
- pruebas de integración entre Backend y microservicio;
- validación del flujo completo de la solución;
- documentación de los resultados finales.

El estado de cada una de estas etapas será actualizado en las secciones correspondientes de esta Wiki.

---

## 10. Documentación complementaria

La documentación técnica del proyecto se encuentra organizada en diferentes secciones. Cada una aborda una etapa o componente específico de EnergiAI:

- **Datos:** fuentes, estructura y preparación de los datasets.
- **Variables:** definición y descripción de las variables utilizadas.
- **IEE:** metodología y construcción del Índice de Eficiencia Energética.
- **Pipeline:** flujo completo del proceso de Ciencia de Datos.
- **Modelos:** algoritmos evaluados, métricas y modelo seleccionado.
- **Recomendaciones:** lógica utilizada para la generación de recomendaciones.
- **Impacto Económico:** metodología para el cálculo de costos y ahorro potencial.
- **API REST:** arquitectura del microservicio, endpoint, datos de entrada, inferencia y respuesta.
- **Integración Backend:** comunicación entre Spring Boot y el microservicio FastAPI.
- **OCI:** arquitectura, configuración y despliegue en Oracle Cloud Infrastructure.
- **Resultados:** pruebas, resultados obtenidos y validación de la solución.
- **Conclusiones:** síntesis del proyecto, resultados y posibles líneas de evolución.