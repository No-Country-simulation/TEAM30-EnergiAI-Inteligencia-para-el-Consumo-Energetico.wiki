# 5. Fuentes de Datos

Para el desarrollo de EnergiAI se utilizarán dos conjuntos de datos públicos relacionados con el consumo energético residencial. La combinación de ambos permitirá representar tanto el comportamiento temporal del consumo eléctrico como las características propias de la vivienda y sus habitantes.

La selección de estos datasets responde al objetivo de construir un modelo más robusto mediante la integración de información complementaria.

---

## Dataset 1: Household Power Consumption

Este conjunto de datos contiene mediciones reales del consumo eléctrico residencial registradas durante varios años, proporcionando una base sólida para el análisis de patrones de consumo en diferentes escalas temporales.

A partir de este dataset será posible analizar:

- Consumo energético diario, semanal y mensual
- Horarios de mayor demanda (horas pico)
- Patrones de consumo a lo largo del tiempo
- Variaciones estacionales del consumo
- Tendencias históricas del comportamiento energético

Este conjunto constituye la principal fuente de información para comprender la evolución temporal del consumo eléctrico.

---

## Dataset 2: Smart Home Energy Consumption

Este dataset incorpora variables descriptivas relacionadas con las características físicas de la vivienda, los dispositivos eléctricos y el entorno donde ocurre el consumo.

Entre las variables disponibles se encuentran:

- Tipo de inmueble
- Cantidad de habitantes
- Cantidad y eficiencia de los equipos eléctricos
- Temperatura exterior
- Estación del año
- Consumo energético por dispositivo

Esta información permitirá enriquecer el modelo incorporando variables explicativas que no se encuentran presentes en el primer conjunto de datos.

---

## Complementariedad de los datasets

La integración de ambos datasets permitirá combinar dos perspectivas del consumo energético:

| Dataset | Principal aporte |
|---------|------------------|
| Household Power Consumption | Comportamiento temporal del consumo eléctrico |
| Smart Home Energy Consumption | Características de la vivienda, los habitantes y los equipos eléctricos |

La combinación de ambas fuentes permitirá construir un conjunto de datos más representativo para el entrenamiento de los modelos de Machine Learning y el cálculo del Índice de Eficiencia Energética (IEE).

---

# 6. Estrategia de Integración de Datos

Con el propósito de construir un modelo de Machine Learning más representativo, no se utilizará un único conjunto de datos como fuente de entrenamiento. En su lugar, se desarrollará un dataset consolidado que integre la información más relevante proveniente de ambos conjuntos de datos seleccionados.

Dado que los datasets poseen estructuras y variables diferentes, la integración no consistirá en una unión directa de registros, sino en un proceso de preparación y armonización de la información. Para ello, se identificarán las variables comunes y complementarias, se estandarizarán formatos y unidades de medida, y se seleccionarán aquellos atributos que aporten mayor capacidad explicativa al modelo.

El proceso de integración incluirá las siguientes etapas:

1. Análisis de compatibilidad entre las variables disponibles en ambos datasets
2. Limpieza y estandarización de nombres, formatos y tipos de datos
3. Selección de variables relevantes a partir de los resultados del Análisis Exploratorio de Datos (EDA)
4. Creación de nuevas variables mediante técnicas de Ingeniería de Características (Feature Engineering)
5. Construcción del dataset consolidado, listo para el entrenamiento y evaluación de los modelos de Machine Learning

Como resultado de este proceso, se obtendrá un conjunto de datos enriquecido que combinará información relacionada con los patrones temporales de consumo, las características de la vivienda, los hábitos de uso y otros factores relevantes para el cálculo del Índice de Eficiencia Energética (IEE).

```text
Dataset 1
(Household Power Consumption)
│
│
▼
Limpieza y Estandarización
│
│
▼
Selección de Variables Relevantes
│
│
▼
Feature Engineering
│
│
▼
Dataset Consolidado
│
▼
Entrenamiento del Modelo
```