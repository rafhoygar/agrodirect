# AgroDirect – Plataforma de Venta Directa y Proximidad (Km 0)

Proyecto Intermodular – **CFGS Desarrollo de Aplicaciones Web (DAW)**  
**Autor:** Hoyo García, Rafael  
**Tablero de planificación (Trello):** [Ver tablero en Trello](https://trello.com/b/YxTPXp4s/agrodirect-mvp-daw)

---

## Descripción del proyecto
**AgroDirect** es una aplicación web responsiva con geolocalización interactiva diseñada para conectar directamente a pequeños agricultores y ganaderos locales con consumidores de su entorno, eliminando intermediarios y facilitando la gestión de catálogo y stock en tiempo real.

## Stack Tecnológico
* **Frontend:** Angular, Tailwind CSS, Leaflet + OpenStreetMap
* **Backend:** Java, Spring Boot, Spring Security (JWT), Hibernate Spatial
* **Base de datos:** PostgreSQL + PostGIS (índices espaciales `GiST`)
* **Infraestructura y CI/CD:** Docker, Docker Compose, Nginx, GitHub Actions (entorno Debian GNU/Linux)

## Estructura prevista del repositorio
```text
agrodirect/
├── backend/            # API REST Spring Boot
├── frontend/           # Aplicación web Angular + Tailwind CSS
├── database/           # Scripts SQL de esquema PostGIS y datos piloto
├── docs/               # Documentación técnica, diagramas y colección Postman
├── .github/workflows/  # Pipelines de Integración Continua (CI)
└── docker-compose.yml  # Orquestación de servicios (PostGIS, Backend, Frontend/Nginx)
```

## Flujo de trabajo Git
* `main`: Versión estable y desplegable de cada hito.
* `develop`: Rama de integración continua del desarrollo.
* `feature/TXX-descripcion`: Ramas individuales vinculadas a las tareas del backlog en Trello.

## Estado actual
* [x] Análisis de requisitos y definición del MVP
* [x] Planificación, seguimiento y control del proyecto (RA3 y RA4)
* [ ] Desarrollo del Producto Mínimo Viable (Diciembre 2026 – Febrero 2027)

