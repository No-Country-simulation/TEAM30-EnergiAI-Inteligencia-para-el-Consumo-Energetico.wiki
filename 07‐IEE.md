# 09 – Índice de Eficiencia Energética (IEE)

El **Índice de Eficiencia Energética (IEE)** es uno de los componentes centrales de EnergiAI. Su objetivo es representar mediante un valor entre **0 y 100** el nivel de eficiencia energética de un hogar.

El IEE fue construido por CD3 a partir del análisis de las variables disponibles en el dataset Smart Home preparado a nivel de hogar.

## Variables analizadas

Inicialmente se analizaron las cinco variables disponibles:

- `consumo_kwh`
- `cantidad_personas`
- `cantidad_equipos`
- `temperatura_exterior`
- `uso_horario_pico`

El análisis realizado por CD3 determinó que `cantidad_equipos` y `uso_horario_pico` no aportaban capacidad de discriminación dentro del conjunto de datos utilizado, mientras que `temperatura_exterior` no presentó una relación significativa con el consumo energético.

Por este motivo, estas tres variables no fueron incorporadas directamente al cálculo del IEE.

Sin embargo, se conservaron como variables de entrada del modelo y de la API para mantener la compatibilidad con el contrato definido para el sistema.

## Construcción del IEE

El índice se construyó utilizando dos indicadores:

1. **Eficiencia por consumo absoluto**
2. **Eficiencia por consumo por persona**

El consumo por persona se obtiene mediante:

**Consumo por persona = consumo_kwh / cantidad_personas**

Ambos indicadores fueron normalizados mediante el método **Min-Max**, utilizando los valores mínimo y máximo obtenidos del conjunto de entrenamiento.

Posteriormente, la escala fue invertida para que los valores de menor consumo representaran una mayor eficiencia energética.

## Fórmula

El IEE se obtiene mediante el promedio de los dos indicadores de eficiencia:

**IEE = ((Eficiencia_consumo + Eficiencia_persona) / 2) × 100**

No se asignaron pesos diferentes a los indicadores. Se utilizó una ponderación equivalente del **50 % para cada componente**, debido a que ambos representan dimensiones complementarias del comportamiento energético y presentaron una baja correlación entre sí.

## Interpretación

El resultado se expresa en una escala de **0 a 100**:

| Rango del IEE | Nivel de eficiencia |
|---|---|
| 80 – 100 | Eficiente |
| 50 – 79 | Moderado |
| 0 – 49 | Ineficiente |

Los valores más altos representan un mejor desempeño energético, mientras que los valores más bajos representan un menor nivel de eficiencia.

## Variables conservadas por compatibilidad con la API

Aunque `cantidad_equipos`, `temperatura_exterior` y `uso_horario_pico` no tuvieron una participación significativa en la construcción actual del IEE, se mantienen dentro del contrato de entrada del sistema.

Esto permite conservar una estructura estable de la API y facilita futuras versiones del modelo.

La importancia de estas variables podría cambiar al incorporar nuevos datos con mayor diversidad de hogares y comportamientos energéticos. CD3 recomienda conservarlas y continuar recopilando esta información para futuras iteraciones del modelo.

## Ejemplo

Una respuesta del modelo puede presentar:

```json
{
  "categoria": "Moderado",
  "probabilidad": 0.86
}
```
El IEE constituye la base utilizada para generar las categorías de eficiencia que posteriormente son procesadas por el microservicio y el motor de reglas de negocio.