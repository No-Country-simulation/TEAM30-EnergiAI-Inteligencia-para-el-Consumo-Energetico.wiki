# 11. Impacto Económico

EnergiAI complementa el análisis energético con una estimación del impacto económico asociado al consumo de la vivienda.

El microservicio de Inteligencia Artificial calcula el costo mensual estimado utilizando el consumo energético recibido y una tarifa de referencia configurable.

## Costo mensual estimado

El costo energético se calcula mediante la siguiente fórmula:

**Costo mensual = consumo_kwh × tarifa energética**

La tarifa utilizada por defecto en el proyecto es:

**0.75 USD/kWh**

Este valor se encuentra configurado en el microservicio y puede modificarse sin alterar el modelo de Machine Learning.

---

## Ahorro potencial

El sistema también calcula una estimación del ahorro económico potencial a partir de la categoría energética obtenida por el modelo.

Los porcentajes definidos como reglas de negocio son:

| Categoría | Ahorro potencial estimado |
|-----------|---------------------------|
| Eficiente | 5 % |
| Moderado | 10 % |
| Ineficiente | 20 % |

El cálculo se realiza mediante:

**Ahorro mensual = costo mensual × porcentaje de ahorro**

Mientras que el ahorro anual se obtiene mediante:

**Ahorro anual = ahorro mensual × 12**

Estos valores representan una estimación del potencial de ahorro y no constituyen una garantía, ya que el ahorro real dependerá de los hábitos del usuario, las condiciones de la vivienda y la implementación de las recomendaciones.

---

## Ejemplo

Para un hogar con un consumo de **420 kWh**, el costo mensual estimado sería:

**420 × 0.75 = 315 USD**

Si el modelo clasifica el hogar como **Moderado**, se aplica un ahorro potencial del 10 %:

**315 × 0.10 = 31.50 USD**

El ahorro potencial anual sería:

**31.50 × 12 = 378 USD**

Por lo tanto, el resultado podría incluir:

| Indicador | Resultado |
|-----------|-----------|
| Consumo | 420 kWh |
| Costo mensual estimado | 315 USD |
| Categoría | Moderado |
| Ahorro potencial mensual | 31.50 USD |
| Ahorro potencial anual | 378 USD |

---

## Información económica en la respuesta de la API

El microservicio incorpora estos indicadores dentro de la respuesta final para que el Backend pueda utilizarlos en la aplicación.

Entre los principales datos se encuentran:

- Consumo energético
- Categoría energética
- Costo estimado mensual
- Ahorro potencial mensual
- Ahorro potencial anual

De esta manera, EnergiAI permite relacionar el comportamiento energético con su posible impacto económico y facilita que el usuario comprenda el beneficio potencial de aplicar las recomendaciones generadas por el sistema.

---

## Consideraciones

Los cálculos económicos se implementan como reglas de negocio independientes del modelo de Machine Learning.

El modelo determina la categoría energética y su probabilidad. Posteriormente, el microservicio utiliza dicha categoría para aplicar las reglas correspondientes de ahorro y calcular los indicadores económicos.

Esta separación permite modificar posteriormente la tarifa o los porcentajes de ahorro sin necesidad de volver a entrenar el modelo.