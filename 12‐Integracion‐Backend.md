# 12. Integración con Backend

La integración entre el microservicio de Inteligencia Artificial y el Backend se realiza mediante una API REST desarrollada con **FastAPI**.

El Backend desarrollado con **Spring Boot** consume el endpoint de análisis energético y utiliza la respuesta generada por el microservicio para continuar con el procesamiento de la aplicación.

Esta sección documenta el **contrato de integración entre ambos componentes**. La implementación interna del Backend y su arquitectura específica serán documentadas por el equipo responsable del Backend.

---

## Contrato de integración

### Endpoint

| Método | Endpoint | Descripción |
| ------ | -------- | ----------- |
| POST | `/analisis-energetico` | Analiza el consumo energético de un hogar. |

### Ejemplo de solicitud

El Backend debe enviar al microservicio una solicitud con la siguiente estructura:

```json
{
  "consumo_kwh": 420,
  "cantidad_personas": 4,
  "cantidad_equipos": 10,
  "temperatura_exterior": 28,
  "uso_horario_pico": true
}
```
### Ejemplo de respuesta

El microservicio procesa la información, ejecuta el modelo de Machine Learning y aplica las reglas de negocio antes de devolver el resultado.

Ejemplo:

```json
{
  "categoria": "Moderado",
  "probabilidad": 0.86,
  "costo_estimado_mensual": 315.0,
  "ahorro_potencial_mensual": 31.5,
  "ahorro_potencial_anual": 378.0,
  "recomendaciones": [
    "Reducir el uso de equipos durante los horarios pico.",
    "Revisar los equipos con mayor consumo energético.",
    "Optimizar el uso de electrodomésticos."
  ]
}
```

## Responsabilidades de cada componente

### Microservicio de Inteligencia Artificial

El microservicio FastAPI es responsable de:

- Recibir los datos enviados por el Backend
- Ejecutar la inferencia del modelo
- Obtener la categoría energética y la probabilidad
- Aplicar las reglas de negocio
- Calcular los indicadores económicos
- Generar las recomendaciones
- Devolver la respuesta en formato JSON

### Backend

El Backend es responsable de:

- Recibir la solicitud de la aplicación
- Preparar y enviar la petición al microservicio de IA
- Consumir la respuesta de FastAPI
- Integrar los resultados dentro de la aplicación
- Gestionar la persistencia y demás procesos propios del Backend
- Devolver la información correspondiente al usuario

---

## Documentación de la integración por parte del Backend

El equipo Backend deberá complementar esta sección o su documentación específica con los detalles de implementación de Spring Boot.

Se recomienda incluir:

- Diagrama de arquitectura o comunicación entre componentes
- Flujo de una solicitud desde el Backend hacia FastAPI
- Cliente HTTP utilizado para consumir el microservicio
- DTOs utilizados para la petición y respuesta
- Configuración de la URL del microservicio
- Manejo de errores y respuestas HTTP
- Integración con la base de datos, cuando corresponda
- Evidencias de las pruebas de integración

> **Nota:** Esta documentación no define cómo debe implementarse internamente el Backend. El equipo Backend podrá utilizar su propia arquitectura, clases, servicios y mecanismos de comunicación siempre que respete el contrato de la API definido anteriormente.

---

## Estado de la integración

El microservicio de Inteligencia Artificial se encuentra implementado y funcionando mediante FastAPI.

El contrato de comunicación ya está definido mediante el endpoint:

**POST /analisis-energetico**

La integración con Spring Boot se realizará utilizando la estructura de entrada y salida presentada en esta sección.

La documentación específica de la implementación del Backend será responsabilidad del equipo correspondiente.