# AutoValue

Plataforma web de compraventa de vehículos con **índice de oportunidad**: una puntuación de 0 a 100 que indica si el precio de un anuncio es adecuado comparándolo con vehículos equivalentes (precio, kilometraje, antigüedad y equipamiento).

Proyecto Intermodular 2 — 2º CFGS Desarrollo de Aplicaciones Web.

## Stack

| Capa | Tecnología |
|------|------------|
| Frontend | React, Vite, React Router, Tailwind CSS |
| Backend | Java 21, Spring Boot, Spring Security + JWT, Spring Data JPA |
| Base de datos | PostgreSQL, Flyway |
| Imágenes | Cloudinary |
| Despliegue | Docker Compose, Nginx, GitHub Actions |

## Roles

Comprador, vendedor particular, concesionario (con empleados) y administrador, cada uno con su propio panel.

## Documentación

| Documento | Contenido |
|-----------|-----------|
| [Estudio comparativo](docs/01_Estudio_Comparativo.pdf) | Benchmarking frente a Coches.net y AutoScout24 |
| [Análisis y especificación inicial](docs/02_Analisis_Especificacion_Inicial.pdf) | Objetivos, casos de uso, diagrama de clases, reglas de negocio y endpoints de la API |
| [Estructura y tecnologías](docs/03_Estructura_Tecnologias.pdf) | Arquitectura, stack, capas y MVC, estructura de carpetas, seguridad y despliegue |
| [Mockups](docs/04_Mockups.pdf) | Diseño de pantallas y relaciones entre ellas |
| [Planificación](docs/05_Planificacion.pdf) ([GanttProject](docs/05_Planificacion.gan)) | Diagrama de Gantt, temporización de tareas y previsión de inicio y fin |

## Estado

Fase de documentación y diseño. El código del backend (`backend/`) y del frontend (`frontend/`) se añadirá en la fase de implementación siguiendo la estructura descrita en el documento de Estructura y tecnologías.

## Autor

Ismael Zeneddine Ouahidi
