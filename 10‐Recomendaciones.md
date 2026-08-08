# 10. Generación de Recomendaciones

EnergiAI incorpora un motor de recomendaciones basado en **reglas de negocio determinísticas**, implementado dentro del microservicio FastAPI.

Las reglas se ejecutan después de obtener la predicción del modelo de Machine Learning y permiten complementar el resultado con recomendaciones, una explicación del resultado e indicadores económicos.

El modelo es responsable de proporcionar la **categoría energética** y la **probabilidad de predicción**. Las recomendaciones y los cálculos económicos son generados posteriormente mediante las reglas de negocio.

---

## Flujo de generación

```text
Datos de entrada
       ↓
Modelo de Machine Learning
       ↓
Categoría + Probabilidad
       ↓
Reglas de negocio
       ├── Costo mensual
       ├── Ahorro mensual
       ├── Ahorro anual
       ├── Recomendaciones
       └── Explicación
       ↓
Respuesta final
```

## Recomendaciones por categoría

Las recomendaciones principales se determinan según la categoría energética obtenida por el modelo.

| Categoría | Recomendaciones |
|-----------|-----------------|
| Eficiente | Mantener los hábitos actuales de consumo, utilizar los equipos de forma eficiente y realizar mantenimiento preventivo. |
| Moderado | Optimizar el uso de los equipos eléctricos, reducir el consumo durante horarios de mayor demanda y revisar periódicamente el consumo energético. |
| Ineficiente | Reducir el consumo energético general, revisar los equipos con mayor consumo y considerar la sustitución de equipos antiguos por alternativas eficientes. |

---

## Reglas adicionales

Además de la categoría energética, el motor incorpora recomendaciones específicas según las condiciones recibidas en la solicitud.

### Uso en horario pico

Cuando `uso_horario_pico = true` se agrega la recomendación:

> Reducir el consumo durante los horarios de mayor demanda energética.

### Temperatura exterior

Cuando `temperatura_exterior > 30 °C` se agrega la recomendación:

> Optimizar el uso de sistemas de climatización para reducir el consumo energético.

Estas reglas permiten complementar las recomendaciones generales con información específica del hogar.

---

## Cálculo del costo energético

El microservicio estima el costo mensual a partir del consumo energético y una tarifa configurable.

**Fórmula**

Costo mensual = consumo (kWh) × tarifa energética

La tarifa utilizada por defecto es **0.75 USD/kWh**. Este valor puede modificarse mediante la configuración del microservicio.

---

## Cálculo del ahorro potencial

El ahorro potencial se determina mediante un porcentaje asociado a la categoría energética.

| Categoría | Ahorro potencial |
|-----------|------------------|
| Eficiente | 5 % |
| Moderado | 10 % |
| Ineficiente | 20 % |

**Fórmula**

Ahorro mensual = costo mensual × porcentaje de ahorro

El ahorro anual se obtiene mediante:

Ahorro anual = ahorro mensual × 12

Los porcentajes utilizados corresponden a reglas de negocio configurables y representan una estimación del potencial de mejora, no una garantía de ahorro.

---

## Explicación del resultado

El microservicio genera una explicación textual basada en la categoría obtenida.

| Categoría | Explicación |
|-----------|-------------|
| Eficiente | El hogar presenta un nivel eficiente de consumo energético. Se recomienda mantener los hábitos actuales y realizar mantenimiento preventivo de los equipos. |
| Moderado | El hogar presenta oportunidades de mejora en el consumo energético. Se recomienda optimizar el uso de los equipos y reducir el consumo durante los horarios de mayor demanda. |
| Ineficiente | El hogar presenta un nivel de consumo energético elevado. Se recomienda implementar medidas de ahorro y revisar los equipos con mayor consumo. |

---

## Resultado final

Las reglas de negocio permiten complementar la predicción del modelo con información orientada al usuario.

La respuesta final del microservicio puede incluir:

- Categoría energética
- IEE
- Probabilidad de predicción
- EcoScore
- Costo estimado mensual
- Ahorro potencial mensual
- Ahorro potencial anual
- Recomendaciones
- Explicación del resultado

De esta manera, el microservicio no se limita a devolver una predicción, sino que transforma el resultado del modelo en información útil para la toma de decisiones.

---

## Separación de responsabilidades

La arquitectura mantiene separadas las responsabilidades entre el modelo predictivo y las reglas de negocio.

| Componente | Responsabilidad |
|------------|-----------------|
| Modelo de Machine Learning | Generar la predicción de la categoría y su probabilidad |
| IEE | Representar el nivel de eficiencia energética mediante un índice de 0 a 100 |
| Reglas de negocio | Calcular costos, ahorros, recomendaciones y explicación |
| FastAPI | Ejecutar la inferencia, aplicar las reglas y construir la respuesta final |
| Spring Boot | Consumir la API de Inteligencia Artificial e integrar el resultado con el backend |

---

## Configuración

Los principales parámetros de negocio pueden mantenerse configurables.

| Parámetro | Valor por defecto |
|-----------|-------------------|
| Tarifa energética | 0.75 USD/kWh |
| Ahorro Eficiente | 5 % |
| Ahorro Moderado | 10 % |
| Ahorro Ineficiente | 20 % |
| Umbral de temperatura | 30 °C |

Esta configuración permite modificar las reglas sin alterar la lógica del modelo de Machine Learning.

---

## Evolución futura

El motor de reglas puede ampliarse progresivamente para incorporar nuevas condiciones y recomendaciones.

Entre las posibles evoluciones se encuentran:

- Reglas más específicas según el perfil del hogar
- Recomendaciones basadas en nuevas variables
- Mayor personalización de las acciones sugeridas
- Técnicas de Explainable AI (XAI)
- Integración futura con modelos generativos

Estas mejoras pueden incorporarse manteniendo separado el motor de reglas del modelo predictivo y sin modificar el contrato actual de integración con el Backend.