# 05 – Datos

## 1. Fuentes de Datos

Para el desarrollo de EnergiAI se utilizaron dos conjuntos de datos públicos relacionados con el consumo energético residencial:

- **Smart Home Energy Consumption**
- **Household Power Consumption (UCI)**

Ambas fuentes fueron utilizadas con propósitos diferentes dentro del proyecto.

El dataset **Smart Home Energy Consumption** constituye la fuente principal para la construcción del conjunto de datos utilizado durante el modelado de Machine Learning, debido a que contiene información relacionada con el consumo energético de los hogares, sus características y las condiciones asociadas al consumo.

El dataset **Household Power Consumption (UCI)** se utilizó como fuente complementaria para el análisis exploratorio y como referencia para identificar patrones temporales del consumo energético, especialmente aquellos relacionados con el comportamiento durante determinados horarios.

Por lo tanto, los datasets **no se combinaron directamente registro a registro ni se utilizaron conjuntamente como un único dataset de entrenamiento**.

---

## 2. Dataset principal: Smart Home Energy Consumption

El dataset Smart Home Energy Consumption constituye la principal fuente utilizada para la construcción del modelo de Machine Learning.

El dataset original contiene registros de consumo asociados a diferentes hogares y tipos de electrodomésticos.

Entre las variables utilizadas durante el proceso de preparación se encuentran:

- `Home ID`
- `Energy Consumption (kWh)`
- `Household Size`
- `Appliance Type`
- `Outdoor Temperature (°C)`
- Variables relacionadas con el momento del consumo.

### Transformación a nivel de hogar

El dataset original contenía múltiples registros asociados a un mismo hogar.

Para que la unidad de análisis coincidiera con el problema planteado por EnergiAI y con el contrato de la API, CD2 realizó una transformación agrupando los registros mediante `Home ID`.

Como resultado, cada registro del dataset final representa **un único hogar**.

Durante esta transformación se obtuvieron las siguientes variables:

| Variable original | Variable final | Transformación |
|---|---|---|
| `Home ID` | `Home ID` | Identificador del hogar |
| `Energy Consumption (kWh)` | `consumo_kwh` | Suma del consumo del hogar |
| `Household Size` | `cantidad_personas` | Valor correspondiente al hogar |
| `Appliance Type` | `cantidad_equipos` | Conteo de tipos distintos de equipos |
| `Outdoor Temperature (°C)` | `temperatura_exterior` | Promedio de temperatura |
| Registros temporales | `uso_horario_pico` | Indicador derivado |

El resultado de esta transformación permitió obtener un dataset consistente con las variables utilizadas posteriormente por el modelo y por el microservicio.

---

## 3. Dataset final utilizado para el modelado

Después del proceso de transformación realizado por CD2, el dataset entregado a CD3 contiene las siguientes variables:

| Variable | Tipo | Descripción |
|---|---|---|
| `Home ID` | Identificador | Identificador único del hogar |
| `consumo_kwh` | Decimal | Consumo total energético del hogar |
| `cantidad_personas` | Entero | Cantidad de personas que habitan el hogar |
| `cantidad_equipos` | Entero | Cantidad de tipos de equipos considerados |
| `temperatura_exterior` | Decimal | Temperatura exterior promedio |
| `uso_horario_pico` | Booleano | Indicador del uso predominante durante el horario pico |

Este dataset constituye la base utilizada para la construcción del IEE y el entrenamiento del modelo de Machine Learning.

---

## 4. Partición del dataset

El dataset Smart Home preparado por CD2 fue dividido en dos conjuntos:

- `smart_home_train.csv`
- `smart_home_test.csv`

La partición se realizó utilizando una proporción de:

- **80 % para entrenamiento**
- **20 % para prueba**

La división utilizó `random_state=42` para garantizar la reproducibilidad del proceso.

Además, se verificó que un mismo `Home ID` no apareciera simultáneamente en los conjuntos de entrenamiento y prueba.

### Uso de cada archivo

#### `smart_home_train.csv`

Este archivo se utiliza para:

- construir y entrenar el modelo;
- realizar el aprendizaje de los patrones;
- entrenar los algoritmos de clasificación;
- realizar las evaluaciones correspondientes durante el proceso de desarrollo.

#### `smart_home_test.csv`

Este archivo se utiliza para:

- evaluar el modelo sobre datos que no fueron utilizados durante el entrenamiento;
- comprobar su capacidad de generalización;
- detectar posibles problemas de sobreajuste;
- obtener las métricas finales de evaluación.

El conjunto de prueba no debe utilizarse para entrenar el modelo.

---

## 5. Dataset complementario: Household Power Consumption (UCI)

El dataset Household Power Consumption fue utilizado como fuente complementaria durante la etapa de análisis exploratorio.

Este conjunto contiene mediciones de consumo eléctrico residencial registradas a lo largo del tiempo, permitiendo estudiar el comportamiento energético desde una perspectiva temporal.

Entre los aspectos analizados se encuentran:

- evolución temporal del consumo;
- comportamiento diario;
- variaciones durante diferentes horarios;
- patrones de demanda;
- comportamiento del consumo en determinados períodos.

### Uso dentro del proyecto

Este dataset no fue integrado directamente con Smart Home para generar el dataset final de entrenamiento.

Su principal función dentro del proyecto fue servir como **referencia para el análisis de patrones temporales del consumo energético**.

En particular, el comportamiento observado en el dataset UCI permitió utilizar el concepto de horario pico como referencia metodológica para la variable:

```text
uso_horario_pico
```
Esta referencia permitió incorporar al modelo una variable relacionada con el comportamiento del consumo durante períodos de mayor demanda.

---

## 6. Relación entre las fuentes de datos

Las dos fuentes cumplen funciones diferentes dentro de la solución:

| Fuente | Función dentro del proyecto |
|--------|-----------------------------|
| Smart Home Energy Consumption | Fuente principal para construir el dataset a nivel de hogar y entrenar el modelo |
| Household Power Consumption (UCI) | Fuente complementaria para analizar patrones temporales y utilizar el comportamiento del consumo como referencia |

Por lo tanto, la relación entre ambos datasets es metodológica y complementaria, y no corresponde a una unión directa de registros.

Esta decisión permite mantener la consistencia de la unidad de análisis y evitar combinar datasets con estructuras, unidades de observación y características diferentes de manera artificial.

---

## 7. Correspondencia con la API

Una de las decisiones principales del proyecto fue que las variables utilizadas durante el entrenamiento fueran compatibles con las variables que posteriormente recibiría el microservicio.

La correspondencia definida es:

| API | Dataset Smart Home |
|-----|---------------------|
| `consumo_kwh` | Consumo total del hogar |
| `cantidad_personas` | Household Size |
| `cantidad_equipos` | Cantidad de tipos de Appliance Type |
| `temperatura_exterior` | Outdoor Temperature (°C) |
| `uso_horario_pico` | Indicador derivado del comportamiento temporal |

Esta correspondencia permite mantener coherencia entre el proceso de entrenamiento y la etapa de inferencia.

---

## 8. Dataset Maestro

Durante el proceso de preparación de los datos también se construyó un **Dataset Maestro** con información auxiliar utilizada para auditoría, validación y análisis de calidad.

Este dataset contiene estadísticas y variables adicionales relacionadas con el consumo y las características de los hogares.

Las variables auxiliares del Dataset Maestro no forman parte directamente del conjunto oficial utilizado por CD3 para el entrenamiento del modelo.

Su objetivo es facilitar la trazabilidad y validación del proceso de transformación realizado por CD2.

---

## 9. Consideraciones metodológicas

La utilización diferenciada de las fuentes permite evitar una integración artificial de datasets que fueron construidos originalmente con unidades de análisis y estructuras diferentes.

La estrategia adoptada fue:

- Utilizar Smart Home como fuente principal
- Transformar sus registros originales a nivel de hogar mediante Home ID
- Construir las variables necesarias para el modelo
- Generar los conjuntos train y test
- Utilizar Household Power Consumption (UCI) como referencia para el análisis temporal del consumo
- Mantener un único dataset principal para el entrenamiento del modelo
- Mantener las variables del entrenamiento alineadas con el contrato definido para la API

Esta estrategia permite mantener una trazabilidad clara desde los datos originales hasta la inferencia realizada por el microservicio.

---

## 10. Evolución futura de los datos

La arquitectura de EnergiAI permite incorporar nuevos datasets en futuras versiones.

La incorporación de nuevas fuentes podría permitir incluir variables adicionales relacionadas con:

- Comportamiento temporal detallado
- Estacionalidad
- Condiciones climáticas
- Características de los equipos
- Hábitos de consumo
- Períodos de mayor demanda
- Información histórica del hogar

Con nuevos datos será posible reevaluar la relevancia de las variables utilizadas actualmente y determinar si características que presentan menor influencia en el modelo actual pueden adquirir mayor capacidad predictiva.

De esta manera, el modelo actual constituye una primera versión funcional que puede evolucionar mediante la incorporación de información energética más completa y representativa.