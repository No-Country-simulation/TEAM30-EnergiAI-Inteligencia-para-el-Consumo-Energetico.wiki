# 07 – Variables del Modelo

El modelo de Machine Learning utiliza las variables obtenidas a partir de la transformación del dataset **Smart Home** a nivel de hogar.

La unidad de análisis es el **hogar**, identificado mediante `Home ID`.

## Variables utilizadas

| Variable | Tipo | Descripción |
|---|---|---|
| `consumo_kwh` | Numérica | Consumo total de energía del hogar |
| `cantidad_personas` | Numérica | Cantidad de personas del hogar |
| `cantidad_equipos` | Numérica | Cantidad de tipos de equipos eléctricos |
| `temperatura_exterior` | Numérica | Temperatura exterior promedio |
| `uso_horario_pico` | Booleana | Indicador de uso predominante durante horario pico |

Estas variables mantienen correspondencia con los datos que recibe el microservicio FastAPI.

## Correspondencia con los datos originales

| Variable final | Origen / transformación |
|---|---|
| `consumo_kwh` | Suma de `Energy Consumption (kWh)` por hogar |
| `cantidad_personas` | `Household Size` |
| `cantidad_equipos` | Conteo de tipos distintos de `Appliance Type` |
| `temperatura_exterior` | Promedio de `Outdoor Temperature (°C)` |
| `uso_horario_pico` | Variable derivada a partir del comportamiento temporal |

## Variables no utilizadas por el modelo actual

El dataset original contiene otras variables que no forman parte del modelo final, como información temporal detallada, estación del año o características adicionales de los equipos.

Estas variables podrán evaluarse en futuras versiones si se dispone de nuevos datos que permitan mejorar la capacidad predictiva del modelo.

---

# 08 – Ingeniería de Características

La Ingeniería de Características permitió transformar el dataset original de Smart Home para obtener información representativa de cada hogar y compatible con el modelo de Machine Learning.

## Transformaciones principales

El proceso realizado por CD2 incluyó:

1. Agrupación de los registros mediante `Home ID`.
2. Obtención del consumo total del hogar.
3. Conservación de la cantidad de personas.
4. Conteo de los tipos de equipos eléctricos.
5. Cálculo de la temperatura exterior promedio.
6. Construcción del indicador de uso durante horario pico.
7. Generación de los conjuntos de entrenamiento y prueba.

## Variables resultantes

El proceso generó el conjunto de variables utilizado posteriormente por CD3:

| Variable | Transformación |
|---|---|
| `consumo_kwh` | Suma del consumo |
| `cantidad_personas` | Valor de `Household Size` |
| `cantidad_equipos` | Conteo de tipos de equipos |
| `temperatura_exterior` | Promedio de temperatura |
| `uso_horario_pico` | Indicador derivado |

## Relación con el IEE

Estas variables constituyen la información utilizada para construir el **Índice de Eficiencia Energética (IEE)**.

La metodología de normalización, ponderación y clasificación del IEE se encuentra documentada en:

**07 – IEE**

El resultado del Feature Engineering permite mantener una correspondencia entre los datos utilizados durante el entrenamiento y los datos recibidos posteriormente por la API.