# EnergiAI – Inteligencia para el Consumo Energético

Bienvenido a la documentación técnica y funcional de **EnergiAI**, solución desarrollada por el **TEAM30** para el Hackathon G9-LATAM del programa **Oracle Next Education (ONE)**.

Esta Wiki documenta la evolución del proyecto desde el análisis y preparación de los datos hasta la construcción del modelo de Machine Learning y el desarrollo del microservicio REST encargado de realizar las predicciones y aplicar las reglas de negocio.

El objetivo de EnergiAI es analizar el consumo energético de hogares, identificar su nivel de eficiencia energética y proporcionar información que permita comprender el comportamiento energético y detectar oportunidades de optimización.

---

## Resumen del proyecto

EnergiAI integra diferentes componentes tecnológicos para construir una solución completa de análisis energético:

- **Ciencia de Datos:** Python + Pandas + NumPy + scikit-learn
- **Machine Learning:** scikit-learn
- **Microservicio de inferencia:** Python + FastAPI
- **Backend:** Java + Spring Boot
- **Base de Datos:** PostgreSQL
- **Documentación de API Backend:** Swagger / OpenAPI

El proyecto se encuentra actualmente en la etapa de integración entre el **microservicio de Ciencia de Datos** y el **Backend**, con el modelo predictivo y las reglas de negocio ya implementados y funcionando mediante una API REST.

---

## Flujo general de la solución

```text
Datos de entrada
      │
      ▼
Preparación y validación de datos
      │
      ▼
Índice de Eficiencia Energética (IEE)
      │
      ▼
Modelo de Machine Learning
      │
      ▼
Clasificación energética
      │
      ▼
Reglas de negocio
      │
      ├── Costo estimado
      ├── Ahorro potencial
      ├── Recomendaciones
      └── Explicación
      │
      ▼
API REST FastAPI
      │
      ▼
Backend Spring Boot
```
---
# Documentación del Proyecto

## Estructura de la Documentación

La documentación se encuentra organizada por etapas para facilitar la comprensión del proyecto:

1. Objetivos y alcance del proyecto
2. Solución propuesta
3. Fuentes y preparación de datos
4. Variables utilizadas
5. Índice de Eficiencia Energética (IEE)
6. Pipeline de Ciencia de Datos
7. Modelos y evaluación
8. Motor de recomendaciones
9. Impacto económico
10. API REST y microservicio de inferencia
11. Integración con Backend
12. Despliegue en Oracle Cloud Infrastructure (OCI)
13. Resultados
14. Conclusiones

Cada sección describe las decisiones técnicas y metodológicas correspondientes a la etapa del proyecto.

---

## Estado actual del proyecto

El desarrollo se encuentra organizado en diferentes etapas:

| Etapa | Estado |
|-------|--------|
| Análisis exploratorio de datos (CD1) | ✅ Finalizado |
| Preparación y transformación de datos (CD2) | ✅ Finalizado |
| Construcción del IEE y modelo predictivo (CD3) | ✅ Finalizado |
| Desarrollo del microservicio REST e integración del modelo (CD4) | ✅ Finalizado |
| Integración con Backend | 🔄 Pendiente |
| Despliegue e integración en OCI | 🔄 Pendiente |

> **Nota:** El microservicio de Ciencia de Datos ya cuenta con el modelo predictivo integrado y expone los resultados mediante una API REST. La siguiente etapa consiste en realizar su integración con el Backend desarrollado en Spring Boot.

---

## Equipo

### Backend
- Geremy Quiñonez
- Hernan Camoretti
- Mabel Cárdenas Fernández

### Data Scientist
- Adriana Rodriguez
- Julio Cesar Solano
- Jorge Gongora Naranjo

### Data Analyst
- Juan Esteban Rodríguez Aranda

### QA Tester
- Walter Cosme Teje

