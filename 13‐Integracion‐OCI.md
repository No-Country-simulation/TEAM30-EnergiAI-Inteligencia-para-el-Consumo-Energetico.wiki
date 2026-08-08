# 13. Integración con Oracle Cloud Infrastructure (OCI)

El proyecto contempla el despliegue de sus componentes en **Oracle Cloud Infrastructure (OCI)** con el objetivo de disponer de una arquitectura preparada para la ejecución de la solución en un entorno cloud.

La arquitectura de despliegue deberá permitir que el **Backend desarrollado con Spring Boot** se comunique con el **microservicio de Inteligencia Artificial desarrollado con FastAPI**, manteniendo la separación entre ambos componentes.

Esta sección establece los componentes que deben considerarse para el despliegue y sirve como referencia para la documentación de infraestructura realizada por el equipo responsable.

---

## Componentes de la solución

La solución está compuesta principalmente por:

- Backend desarrollado con **Java + Spring Boot**.
- Microservicio de Inteligencia Artificial desarrollado con **Python + FastAPI**.
- Modelo de Machine Learning serializado (`modelo.pkl`).
- Base de datos utilizada por el Backend.
- Recursos de infraestructura necesarios para la comunicación entre los servicios.

---

## Despliegue en OCI

El despliegue deberá contemplar la disponibilidad de los componentes necesarios para ejecutar la aplicación.

Entre los servicios de OCI que podrán formar parte de la arquitectura se encuentran:

### OCI Compute

Puede utilizarse para ejecutar los servicios de la aplicación, como:

- Backend Spring Boot.
- Microservicio FastAPI.

La distribución definitiva de los servicios dependerá de la arquitectura implementada por el equipo.

### OCI Object Storage

Podrá utilizarse para almacenar recursos que no requieran ejecutarse directamente como servicios, por ejemplo:

- Archivos del proyecto.
- Datasets.
- Recursos utilizados durante el desarrollo.
- Otros archivos necesarios para el despliegue.

> **Nota:** El modelo `modelo.pkl` forma parte del microservicio de Inteligencia Artificial y su mecanismo definitivo de almacenamiento y carga dependerá de la estrategia de despliegue implementada.

---

## Comunicación entre servicios

Una vez desplegados los componentes, deberá garantizarse la comunicación entre:

**Spring Boot → FastAPI**

El Backend deberá poder acceder al endpoint del microservicio de Inteligencia Artificial:

`POST /analisis-energetico`

La configuración de red, direcciones, puertos, seguridad y mecanismos de comunicación dependerá de la arquitectura implementada en OCI.

---

## Documentación que deberá aportar el equipo de Backend / Infraestructura

La documentación definitiva de OCI deberá complementar esta sección con los detalles reales de la infraestructura implementada.

Se recomienda incluir:

- Diagrama de arquitectura desplegada en OCI.
- Servicios de OCI utilizados.
- Ubicación de cada componente.
- Configuración de Compute, si corresponde.
- Configuración de red y comunicación entre servicios.
- Direcciones o endpoints utilizados.
- Puertos utilizados.
- Configuración de seguridad y acceso.
- Ubicación y estrategia de almacenamiento del modelo.
- Configuración de la base de datos.
- Variables de entorno utilizadas.
- Procedimiento de despliegue.
- Evidencias del funcionamiento de los servicios en OCI.

---

## Arquitectura de referencia

De manera conceptual, la integración deberá permitir una comunicación similar a:

**Usuario / Frontend**

↓

**Backend Spring Boot**

↓

**Microservicio FastAPI**

↓

**Modelo de Machine Learning**

↓

**Respuesta al Backend**

La arquitectura definitiva deberá ser documentada por el equipo responsable del despliegue en OCI.

---

## Estado de la integración

El microservicio de Inteligencia Artificial se encuentra implementado y preparado para ser integrado con el Backend.

La etapa de OCI corresponde al despliegue de los componentes y a la configuración de la infraestructura necesaria para que la solución pueda ejecutarse en un entorno cloud.

La documentación final deberá actualizar esta sección con la arquitectura y los servicios de OCI efectivamente utilizados durante el despliegue.