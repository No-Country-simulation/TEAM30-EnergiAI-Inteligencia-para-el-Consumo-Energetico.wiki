# 7. Variables del Modelo

La construcción del modelo de Machine Learning partirá de un conjunto inicial de variables seleccionadas a partir del análisis de los datasets disponibles. Estas variables representan diferentes dimensiones del consumo energético y constituyen la base para el cálculo del Índice de Eficiencia Energética (IEE).

La selección definitiva de las variables predictoras dependerá de los resultados obtenidos durante el Análisis Exploratorio de Datos (EDA), el análisis de correlación y el proceso de Ingeniería de Características.

Las variables iniciales consideradas se agrupan de la siguiente manera:

**Variables de consumo energético**
- Consumo mensual de energía (kWh)
- Horas de mayor consumo (horas pico)
- Consumo por dispositivo eléctrico
- Consumo promedio diario

**Variables de la vivienda**
- Tipo de inmueble
- Cantidad de equipos eléctricos
- Cantidad de habitantes

**Variables ambientales**
- Temperatura exterior promedio
- Estación del año

**Variables temporales**
- Día de la semana
- Mes del año
- Franja horaria de consumo (cuando esté disponible)

Estas variables servirán como punto de partida para el proceso de modelado y posteriormente podrán complementarse mediante nuevas variables derivadas obtenidas durante la etapa de Feature Engineering.

---

## Tabla de Variables Iniciales

| Categoría | Variable | Tipo |
|-----------|----------|------|
| Consumo | Consumo mensual (kWh) | Numérica |
| Consumo | Horas pico | Numérica |
| Consumo | Consumo por dispositivo | Numérica |
| Vivienda | Tipo de inmueble | Categórica |
| Vivienda | Cantidad de habitantes | Numérica |
| Vivienda | Cantidad de equipos | Numérica |
| Ambiente | Temperatura exterior | Numérica |
| Ambiente | Estación del año | Categórica |
| Tiempo | Día de la semana | Categórica |
| Tiempo | Mes | Categórica |

---

# 8. Ingeniería de Características (Feature Engineering)

La Ingeniería de Características (Feature Engineering) constituye una de las etapas más importantes del proyecto, ya que permite transformar los datos originales en variables con mayor capacidad predictiva para los modelos de Machine Learning.

A partir de las variables disponibles en los datasets, se diseñarán nuevos atributos que representen de manera más precisa los hábitos de consumo energético y faciliten el cálculo del Índice de Eficiencia Energética (IEE).

Las nuevas variables serán construidas considerando criterios estadísticos, conocimiento del dominio y los resultados obtenidos durante el Análisis Exploratorio de Datos (EDA).

---

## Variables originales

Corresponden a las variables obtenidas directamente de los datasets, sin modificaciones.

Ejemplos:
- Consumo energético
- Cantidad de habitantes
- Cantidad de equipos eléctricos
- Temperatura exterior
- Estación del año
- Tipo de inmueble

---

## Variables transformadas

Se obtendrán mediante procesos de limpieza, normalización o transformación de las variables originales.

Ejemplos:
- Consumo energético normalizado
- Variables categóricas codificadas (Encoding)
- Variables escaladas para el entrenamiento del modelo

---

## Variables creadas

Se generarán nuevas variables derivadas para enriquecer la información disponible.

| Variable | Descripción |
|----------|-------------|
| Consumo por persona | Relación entre el consumo total y la cantidad de habitantes |
| Consumo por equipo | Consumo promedio asociado a cada equipo eléctrico |
| Porcentaje de consumo en horario pico | Proporción del consumo realizada durante las horas de mayor demanda |
| Índice de intensidad energética | Consumo normalizado considerando las características de la vivienda |
| Consumo esperado | Estimación del consumo teórico según el perfil del hogar |
| Diferencia entre consumo esperado y real | Indicador del nivel de eficiencia o desperdicio energético |

Estas variables derivadas serán evaluadas mediante técnicas de selección de características para determinar su aporte al rendimiento del modelo predictivo.