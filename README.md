<div align="center">

<a href="https://eidan210.github.io/portafolio-junior/">
  <img src="docs/assets/banner.svg" alt="Librería Campus" width="100%"/>
</a>

<br/>

![Java](https://img.shields.io/badge/Java-25-15803D?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.1.2-15803D?style=for-the-badge&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-database-15803D?style=for-the-badge&logo=mysql&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-build-15803D?style=for-the-badge&logo=gradle&logoColor=white)
![Swagger](https://img.shields.io/badge/OpenAPI-Swagger_UI-15803D?style=for-the-badge&logo=swagger&logoColor=white)

**API REST para la librería del campus.**<br/>
Libros, autores, socios y préstamos con multas por retraso.

[Funciones](#funciones) ·
[Endpoints](#endpoints) ·
[Reglas de negocio](#reglas-de-negocio) ·
[Arquitectura](#arquitectura) ·
[Instalación](#instalación) ·
[Aprendizajes](#aprendizajes)

</div>

---

## Sobre el proyecto

Una librería necesita saber qué libros tiene, cuáles están prestados, a quién y hasta cuándo, y cobrar una multa justa cuando alguien devuelve tarde. Esta API resuelve ese flujo con **Spring Boot**, **Spring Data JPA** y **MySQL**: el CRUD de libros con paginación, el préstamo y la devolución, y el cálculo de la multa según el tipo de socio.

Es el proyecto de práctica del curso de **Spring Boot** en Campuslands, construido paso a paso: entidades y relaciones, repositorios con consultas derivadas y JPQL, DTOs, validación, manejo global de errores e inyección de dependencias con varias implementaciones.

## Funciones

<img src="docs/assets/features.svg" alt="Libros, préstamos, multas y errores" width="100%"/>

<details>
<summary><b>Ver todas las funciones</b></summary>

- **CRUD de libros** con paginación (`page`, `size`) y respuesta `201 Created` con cabecera `Location` al crear.
- **Préstamos:** un socio se lleva un libro disponible y la fecha límite queda a **14 días**.
- **Devoluciones:** se calculan los días de retraso y la multa, y el libro vuelve a estar disponible.
- **Validación** de las peticiones con Bean Validation (`@NotBlank`, `@Size`, `@Positive`).
- **Errores claros:** `404` si el recurso no existe y `409` si el libro no está disponible o el préstamo ya se devolvió.
- **Avisos** de préstamos por correo o por SMS, con dos implementaciones de la misma interfaz.
- **Datos iniciales:** con la base vacía, al arrancar carga tres libros con sus autores, crea un socio de prueba y hace un préstamo y una devolución de ejemplo.
- **Documentación interactiva** con springdoc-openapi y una colección de Postman en [`docs/`](docs/libreria.postman_collection.json).

</details>

## Endpoints

La API corre en `http://localhost:8081`. Con la app arriba, Swagger UI está en `/swagger-ui/index.html`.

| Método | Ruta | Qué hace |
|---|---|---|
| `GET` | `/api/libros?page=0&size=5` | Lista los libros por páginas |
| `GET` | `/api/libros/{id}` | Busca un libro por su ID |
| `GET` | `/api/libros/disponibles` | Títulos de los libros disponibles |
| `POST` | `/api/libros` | Crea un libro |
| `PUT` | `/api/libros/{id}` | Actualiza un libro |
| `DELETE` | `/api/libros/{id}` | Elimina un libro (`204`) |
| `GET` | `/api/libros/aviso` | Recordatorio de préstamos |
| `GET` | `/api/libros/aviso-sms` | Recordatorio de préstamos por SMS |
| `POST` | `/api/prestamos` | Presta un libro a un socio |
| `PUT` | `/api/prestamos/{id}/devolucion` | Registra la devolución y la multa |

<details>
<summary><b>Ver ejemplos de petición</b></summary>

<br/>

Crear un libro:

```json
POST /api/libros
{
  "titulo": "Clean Code",
  "isbn": "978-0132350884",
  "anioPublicacion": 2008,
  "autorId": 2
}
```

Prestar un libro:

```json
POST /api/prestamos
{
  "libroId": 1,
  "socioId": 1
}
```

</details>

## Reglas de negocio

<img src="docs/assets/flow.svg" alt="Socio, préstamo, plazo de 14 días, devolución y multa" width="100%"/>

| Regla | Detalle |
|---|---|
| Plazo del préstamo | 14 días desde la fecha del préstamo |
| Multa estándar | $1.000 por cada día de retraso |
| Multa de estudiante | $500 por día de retraso, con un tope de $5.000 |
| Libro prestado | No se puede volver a prestar hasta que se devuelva (`409`) |
| Devolución repetida | Un préstamo ya devuelto no se puede devolver otra vez (`409`) |

La multa se elige con inyección de dependencias: `MultaEstandar` es la implementación `@Primary` y `MultaEstudiante` se pide con `@Qualifier`. La fecha de hoy sale de un bean `Clock` con la zona de Bogotá, así no depende de la zona del servidor.

## Arquitectura

<img src="docs/assets/architecture.svg" alt="Cliente, Controller, Service, Repository y MySQL" width="100%"/>

<img src="docs/assets/entities.svg" alt="Entidades Autor, Libro, Prestamo y Socio con sus relaciones" width="100%"/>

<details>
<summary><b>Ver los paquetes y las relaciones</b></summary>

```
src/main/java/com/campus/libreria
├── controller/     LibroController, PrestamoController
├── service/        LibroService, PrestamoService
├── repository/     consultas derivadas y JPQL (préstamos vencidos)
├── entity/         Libro, Autor, Socio, Prestamo
├── dto/            peticiones y respuestas (records)
├── mapper/         entidad ↔ DTO
├── multa/          CalculadoraMulta: estándar y estudiante
├── notificacion/   Notificador: correo y SMS
├── exception/      excepciones propias y GlobalExceptionHandler
└── config/         CORS, Clock y datos iniciales
```

| Entidad | Relación |
|---|---|
| `Libro` | Pertenece a un `Autor`; el ISBN es único |
| `Prestamo` | Une un `Libro` con un `Socio`, con fecha límite, devolución y multa |
| `Socio` | Marca si es estudiante, lo que cambia la multa |

</details>

## Instalación

**Requisitos:** JDK 25 y MySQL. Gradle viene con el wrapper.

1. Crea la base de datos y el usuario que usa la app:

   ```sql
   CREATE DATABASE libreriaCampusPersonal;
   CREATE USER 'libreria_app'@'localhost' IDENTIFIED BY 'tu_contraseña';
   GRANT ALL PRIVILEGES ON libreriaCampusPersonal.* TO 'libreria_app'@'localhost';
   ```

2. Define la contraseña como variable de entorno:

   ```bash
   export DB_PASSWORD=tu_contraseña        # Windows PowerShell: $env:DB_PASSWORD="tu_contraseña"
   ```

3. Arranca la API:

   ```bash
   ./gradlew bootRun                       # Windows: gradlew.bat bootRun
   ```

Hibernate crea las tablas (`ddl-auto=update`) y la app queda en `http://localhost:8081`.

> [!NOTE]
> Los socios todavía no tienen endpoint propio. Para probar los préstamos puedes usar el socio de prueba que crea la app al arrancar o añadir otros directamente en la base de datos.

## Aprendizajes

- Separar **entidad** y **DTO** para no exponer el modelo de la base de datos.
- Poner la lógica en las entidades (`marcarPrestado`, `registrarDevolucion`) y no solo en los servicios.
- Elegir entre varias implementaciones de una interfaz con `@Primary` y `@Qualifier`.
- Centralizar los errores con `@RestControllerAdvice` y devolver el código HTTP correcto.
- Inyectar un `Clock` para que las fechas no dependan de la zona horaria del servidor.

<div align="center">
<br/>
<sub>Hecho por <a href="https://github.com/Eidan210">Eidan210</a> · <a href="https://eidan210.github.io/portafolio-junior/">Ver mi portafolio</a></sub>
</div>
