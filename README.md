# Airline REST (Spring Boot)

Proyecto de práctica con una API REST para gestionar vuelos, pasajeros y
usuarios de una aerolínea, y un cliente Java de consola que la consume.

## Estructura

- `airline-rest-server`: API REST con Spring Boot 3.2.2 (requiere Java 17+).
- `airline-rest-client`: cliente de consola en Java 21 (`java.net.http` + Gson).

## Tecnologías

- Spring Boot (Web, Validation, Security) y Lombok
- Autenticación HTTP Basic con roles: `admin`, `personal`, `usuario`
- Arquitectura por capas: controladores, servicios, repositorios,
  DTOs y mappers, con excepciones propias
- Persistencia en memoria (sin base de datos)

## Cómo ejecutarlo

1. Abre el proyecto en tu IDE y ejecuta `org.educa.airline.Main`
   (servidor, puerto 8080 por defecto).
2. Ejecuta `org.example.Main` en `airline-rest-client`
   (el cliente apunta a `http://localhost:8080`).

## Endpoints principales

| Método | Ruta | Acceso |
|--------|------|--------|
| POST | `/user` | Anónimo (registro) |
| GET | `/user/{username}` | admin, personal, usuario |
| PUT / DELETE | `/user/{username}` | admin, usuario |
| GET | `/flights?ori=&des=` | Autenticado |
| GET | `/flights/{id}?date=yyyy-MM-dd` | Autenticado |
| POST | `/flights/create` | admin |
| DELETE | `/flights/{id}` | admin |
| POST | `/flights/{id}/passenger` | personal |
| GET / PUT / DELETE | `/flights/{id}/passenger/{nif}` | personal |

## Mejoras pendientes

- Sustituir los repositorios en memoria por una base de datos (JPA)
- Añadir tests
