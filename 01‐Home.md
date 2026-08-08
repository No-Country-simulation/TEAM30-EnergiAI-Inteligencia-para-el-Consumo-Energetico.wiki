# EnergiAI – Inteligencia para el Consumo Energético

Bienvenido a la documentación técnica y funcional de **EnergiAI**, solución desarrollada por el **TEAM30** para el Hackathon G9-LATAM del programa **Oracle Next Education (ONE)**.

Esta Wiki documenta el desarrollo del proyecto desde el análisis y preparación de los datos hasta la construcción del modelo de Machine Learning y el desarrollo del microservicio de Inteligencia Artificial encargado de realizar las predicciones y aplicar las reglas de negocio.

El objetivo de EnergiAI es analizar el consumo energético de hogares, identificar su nivel de eficiencia energética y proporcionar información que permita comprender el comportamiento energético y detectar oportunidades de optimización.

---

## Resumen del proyecto

EnergiAI integra diferentes componentes tecnológicos para construir una solución de análisis energético:

- **Ciencia de Datos:** Python + Pandas + NumPy + scikit-learn
- **Machine Learning:** scikit-learn
- **Microservicio de Inteligencia Artificial:** Python + FastAPI
- **Backend:** Java + Spring Boot
- **Base de Datos:** PostgreSQL
- **Documentación de API Backend:** Swagger / OpenAPI

El modelo predictivo y las reglas de negocio se encuentran implementados dentro del microservicio FastAPI, que expone sus funcionalidades mediante una API REST preparada para ser consumida por el Backend.

---

## Flujo general de la solución

```text
Datos de entrada
      │
      ▼
Validación de datos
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
# EnergiAI – Inteligencia para el Consumo Energético

Bienvenido a la documentación técnica y funcional de **EnergiAI**, solución desarrollada por el **TEAM30** para el Hackathon G9-LATAM del programa **Oracle Next Education (ONE)**.

Esta Wiki documenta el desarrollo del proyecto desde el análisis y preparación de los datos hasta la construcción del modelo de Machine Learning y el desarrollo del microservicio de Inteligencia Artificial encargado de realizar las predicciones y aplicar las reglas de negocio.

El objetivo de EnergiAI es analizar el consumo energético de hogares, identificar su nivel de eficiencia energética y proporcionar información que permita comprender el comportamiento energético y detectar oportunidades de optimización.

---

## Resumen del proyecto

EnergiAI integra diferentes componentes tecnológicos para construir una solución de análisis energético:

- **Ciencia de Datos:** Python + Pandas + NumPy + scikit-learn
- **Machine Learning:** scikit-learn
- **Microservicio de Inteligencia Artificial:** Python + FastAPI
- **Backend:** Java + Spring Boot
- **Base de Datos:** PostgreSQL
- **Documentación de API Backend:** Swagger / OpenAPI

El modelo predictivo y las reglas de negocio se encuentran implementados dentro del microservicio FastAPI, que expone sus funcionalidades mediante una API REST preparada para ser consumida por el Backend.

---

## Flujo general de la solución

```text
Datos de entrada
      │
      ▼
Validación de datos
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

El Índice de Eficiencia Energética (IEE) forma parte de la metodología utilizada para la construcción de las categorías del modelo y se encuentra documentado en la sección correspondiente.
# Documentación del Proyecto

## Estructura de la Documentación

La documentación se encuentra organizada por etapas para facilitar la comprensión del proyecto:

1. Home (Principal)
2. Documentación técnica general
3. Objetivos y alcance del proyecto
4. Solución propuesta
5. Fuentes y preparación de datos
6. Variables utilizadas
7. Índice de Eficiencia Energética (IEE)
8. Pipeline de Ciencia de Datos
9. Modelos y evaluación
10. Motor de recomendaciones
11. Impacto económico
12. Integración con Backend
13. Despliegue en Oracle Cloud Infrastructure (OCI)
14. Conclusiones

Cada sección describe las decisiones técnicas y metodológicas correspondientes a las diferentes etapas del proyecto.

---

## Estado actual del proyecto

| Etapa | Estado |
|-------|--------|
| Análisis exploratorio de datos (CD1) | ✅ Finalizado |
| Preparación y transformación de datos (CD2) | ✅ Finalizado |
| Construcción del IEE y modelo predictivo (CD3) | ✅ Finalizado |
| Desarrollo del microservicio REST e integración del modelo (CD4) | ✅ Finalizado |
| Integración con Backend | 🔄 Pendiente |
| Despliegue e integración en OCI | 🔄 Pendiente |

> **Nota:** El microservicio de Inteligencia Artificial se encuentra implementado, con el modelo predictivo integrado, las reglas de negocio aplicadas y el endpoint REST funcionando. La siguiente etapa corresponde a su integración con el Backend desarrollado en Spring Boot.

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
- Walter Cosme Tejerina