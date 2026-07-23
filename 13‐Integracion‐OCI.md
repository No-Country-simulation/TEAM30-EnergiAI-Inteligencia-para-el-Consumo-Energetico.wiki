# 16. Integración con Oracle Cloud Infrastructure (OCI)

Con el objetivo de disponer de una solución escalable, segura y preparada para un entorno de producción, el proyecto contempla el despliegue de sus componentes utilizando servicios de Oracle Cloud Infrastructure (OCI).

La infraestructura permitirá alojar tanto el backend como el microservicio de Inteligencia Artificial, además de almacenar los recursos necesarios para la operación del sistema.

---

## Componentes principales

### OCI Compute

Se utilizará para desplegar los servicios que conforman la aplicación, incluyendo:

- Backend desarrollado en Spring Boot.
- Microservicio de Inteligencia Artificial desarrollado con FastAPI.

### OCI Object Storage

Será utilizado para almacenar de forma centralizada los recursos del proyecto, tales como:

- Datasets utilizados durante el desarrollo.
- Modelo de Machine Learning serializado (.pkl).
- Archivos y recursos necesarios para el funcionamiento del sistema.

---

## Beneficios de la integración con OCI

La utilización de Oracle Cloud Infrastructure permitirá:

- Centralizar el despliegue de la solución.
- Facilitar la administración de los servicios.
- Escalar los componentes de manera independiente cuando sea necesario.
- Almacenar de forma segura los recursos utilizados por la aplicación.
- Proporcionar un entorno adecuado para la demostración y operación del proyecto durante el hackathon.

**Nota:** La configuración definitiva de los servicios en OCI dependerá de la arquitectura implementada por el equipo durante la fase de despliegue.