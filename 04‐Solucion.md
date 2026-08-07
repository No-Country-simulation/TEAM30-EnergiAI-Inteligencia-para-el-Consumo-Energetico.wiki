# 04 – Solución

## 1. Descripción de la solución

Como respuesta a la problemática identificada, **EnergiAI** implementa una solución integral basada en Ciencia de Datos, Machine Learning e Inteligencia Artificial para analizar información energética de viviendas y pequeños establecimientos.

La solución combina técnicas de análisis y transformación de datos, Ingeniería de Características (Feature Engineering), construcción de un Índice de Eficiencia Energética (IEE) y modelos de Machine Learning para transformar los datos de entrada en información útil para el usuario.

El proceso comienza con la preparación de los datos a nivel de hogar y continúa con la construcción del IEE y la generación de las categorías de eficiencia utilizadas durante el entrenamiento del modelo predictivo.

---

## 2. Índice de Eficiencia Energética

El componente central de la metodología de clasificación es el **Índice de Eficiencia Energética (IEE)**.

El IEE permite representar el nivel de eficiencia energética mediante un valor comprendido entre **0 y 100**.

A partir del valor obtenido se establecen tres categorías:

| Rango | Clasificación |
|-------|---------------|
| 80 – 100 | Eficiente |
| 50 – 79 | Moderado |
| 0 – 49 | Ineficiente |

Estas categorías constituyen la referencia utilizada durante el proceso de clasificación desarrollado en la etapa de Machine Learning.

La metodología completa utilizada para construir el IEE, las variables involucradas, los procesos de normalización y los criterios de clasificación se encuentran documentados en **07 – IEE**.

---

## 3. Modelo de Machine Learning

A partir de los datos preparados y de las categorías generadas mediante el IEE, se entrenaron y evaluaron diferentes algoritmos de Machine Learning con el objetivo de seleccionar el modelo más adecuado para la clasificación energética.

El modelo seleccionado fue serializado y posteriormente integrado en el microservicio de Ciencia de Datos mediante el archivo:

```text
modelo.pkl
```
Durante la inferencia, el modelo recibe las variables definidas en el contrato de la API y devuelve información relacionada con la clasificación energética.

### Ejemplo:

```json
{
  "categoria": "Moderado",
  "probabilidad": 0.86
}
```

El proceso de entrenamiento, evaluación, selección e interpretación del modelo se encuentra documentado en **09 – Modelos**.

---

## 4. Microservicio de Inteligencia Artificial

El modelo de Machine Learning se encuentra integrado en un microservicio desarrollado con **FastAPI**.

Este microservicio expone las capacidades de análisis energético mediante una API REST y permite mantener separada la lógica de Ciencia de Datos respecto del Backend principal.

El servicio realiza las siguientes funciones:

- Validación de los datos recibidos
- Preparación de los datos para la inferencia
- Ejecución del modelo de Machine Learning
- Obtención de la clasificación energética
- Aplicación de las reglas de negocio
- Cálculo de los resultados económicos
- Generación de recomendaciones
- Construcción de la respuesta JSON

La implementación y el contrato de la API se documentan en la sección correspondiente a la integración del microservicio.

---

## 5. Reglas de negocio

Después de obtener la predicción del modelo, el microservicio aplica las reglas de negocio definidas para EnergiAI.

Estas reglas permiten complementar el resultado predictivo con información orientada a la toma de decisiones.

Entre los resultados calculados se encuentran:

- Costo estimado mensual
- Ahorro potencial mensual
- Ahorro potencial anual
- Recomendaciones de optimización
- Explicación del resultado

De esta manera, se mantiene una separación clara entre las responsabilidades del modelo predictivo y la lógica de negocio:

| Componente | Responsabilidad |
|------------|-----------------|
| Modelo de Machine Learning | Clasificar el nivel de eficiencia energética |
| Reglas de negocio | Calcular indicadores económicos y generar recomendaciones |
| FastAPI | Exponer el procesamiento mediante una API REST |

La metodología de generación de recomendaciones y los cálculos económicos se documentan respectivamente en **10 – Recomendaciones** y **11 – Impacto Económico**.

---

## 6. Datos de entrada

El microservicio utiliza el siguiente contrato de entrada:

```json
{
  "consumo_kwh": 420,
  "cantidad_personas": 4,
  "cantidad_equipos": 10,
  "temperatura_exterior": 28,
  "uso_horario_pico": true
}
```
Las variables representan:

| Variable | Descripción |
|----------|-------------|
| `consumo_kwh` | Consumo energético del hogar en kWh |
| `cantidad_personas` | Cantidad de personas que habitan el hogar |
| `cantidad_equipos` | Cantidad de equipos o tipos de electrodomésticos considerados |
| `temperatura_exterior` | Temperatura exterior utilizada para el análisis |
| `uso_horario_pico` | Indicador del uso predominante durante el horario pico |

La definición y procedencia de cada variable se encuentran documentadas en **06 – Variables**.

---

## 7. Resultado del análisis

Una vez ejecutado el modelo y aplicadas las reglas de negocio, el microservicio devuelve una respuesta que integra la predicción y los resultados derivados.

### Ejemplo:

```json
{
  "categoria": "Moderado",
  "iee": 67,
  "probabilidad": 0.86,
  "costo_estimado_mensual": 315.00,
  "ahorro_potencial_mensual": 31.50,
  "ahorro_potencial_anual": 378.00,
  "recomendaciones": [
    "Reducir el uso de equipos durante los horarios pico.",
    "Revisar los equipos con mayor consumo energético.",
    "Optimizar el uso de electrodomésticos."
  ],
} 
```

De esta manera, el sistema no se limita a devolver una categoría, sino que proporciona información complementaria para facilitar la interpretación del resultado y la toma de decisiones.

---

## 8. Integración de componentes

EnergiAI mantiene una separación de responsabilidades entre los diferentes componentes de la solución.

| Componente | Responsabilidad |
|------------|-----------------|
| Ciencia de Datos | Preparación de datos, construcción del IEE y entrenamiento del modelo |
| Modelo de Machine Learning | Clasificación del nivel de eficiencia energética |
| FastAPI | Ejecución de inferencias y exposición del modelo mediante REST |
| Reglas de negocio | Cálculo de costos, ahorro potencial y recomendaciones |
| Spring Boot | Integración del análisis energético dentro de la aplicación Backend |
| PostgreSQL | Persistencia de la información gestionada por el Backend |

Esta arquitectura permite que los componentes puedan evolucionar de manera independiente y facilita el mantenimiento de la solución.

La comunicación entre FastAPI y Spring Boot se documenta en **12 – Integración Backend**.

---

## 9. Evolución de la solución

La arquitectura de EnergiAI permite incorporar mejoras futuras sin modificar necesariamente todos los componentes existentes.

Entre las posibles líneas de evolución se encuentran:

- Incorporación de nuevos datasets
- Incorporación de nuevas variables energéticas
- Mejora de la metodología del IEE
- Reentrenamiento del modelo con nuevos datos
- Evaluación de nuevas técnicas de Machine Learning
- Incorporación de nuevas reglas de negocio
- Ampliación del sistema de recomendaciones
- Incorporación de nuevas métricas energéticas
- Mejora de la capacidad explicativa del modelo

La incorporación de nuevos datasets también permitirá reevaluar la relevancia de las variables utilizadas actualmente y determinar si otras características adquieren mayor capacidad explicativa en futuros modelos.

---

## 10. Despliegue

La solución está preparada para su integración y posterior despliegue en **Oracle Cloud Infrastructure (OCI)**.

El objetivo es mantener los componentes de la solución desacoplados, permitiendo que el Backend y el microservicio de Ciencia de Datos puedan comunicarse mediante HTTP/REST.

La arquitectura y configuración correspondiente al entorno OCI se documentan en:

**13 – Integración OCI**