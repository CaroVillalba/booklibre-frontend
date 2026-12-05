<div align="center">

<h1>📚 BookLibre</h1>

<h3>Frontend · Programación con herramientas modernas</h3>

<p><i>Plataforma de préstamo de libros entre usuarios</i></p>

![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white)
![Axios](https://img.shields.io/badge/axios-671ddf?style=for-the-badge&logo=axios&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-black?style=for-the-badge&logo=JSON%20web%20tokens)
![Render](https://img.shields.io/badge/Render-%2346E3B7.svg?style=for-the-badge&logo=render&logoColor=white)

</div>

---

## Índice

* [Descripción del proyecto](#descripción-del-proyecto)
* [Funcionalidades](#funcionalidades)
* [Tecnologías utilizadas](#tecnologías-utilizadas)
* [Arquitectura de los servicios](#arquitectura-de-los-servicios)
* [Autenticación y manejo de sesión](#autenticación-y-manejo-de-sesión)
* [Servicios REST consumidos](#servicios-rest-consumidos)
  * [Auth](#auth)
  * [Libros](#libros)
  * [Reseñas](#reseñas)
  * [Reservas y préstamos](#reservas-y-préstamos)
  * [Usuarios](#usuarios)
* [Variables de entorno](#variables-de-entorno)
* [Requisitos para ejecutar el proyecto](#requisitos-para-ejecutar-el-proyecto)
* [Cómo correr el proyecto](#cómo-correr-el-proyecto)
* [Deploy](#deploy)
* [Notas adicionales](#notas-adicionales)
* [Aprendizajes](#aprendizajes)
* [Equipo de trabajo](#equipo-de-trabajo)

---

## Descripción del proyecto

**BookLibre** es una aplicación de préstamo de libros entre usuarios. Cualquier usuario puede **subir libros** a la plataforma o **pedir prestados** los que otros publicaron. Este repositorio contiene el frontend, desarrollado con **React y TypeScript**, que consume la API REST del backend desarrollado en **Kotlin con Spring Boot**.

La aplicación se conecta al backend mediante solicitudes HTTP con **Axios**, se autentica con **JWT** (con renovación automática del token de acceso) y fue **desplegada en Render**.

## Funcionalidades

* Registro e inicio de sesión de usuarios
* Búsqueda de libros con filtros (título, géneros, cantidad de páginas, ISBN, fechas de disponibilidad y dueño del libro), con resultados paginados y ordenables
* Detalle de cada libro, con consulta de disponibilidad por rango de fechas y reseñas paginadas
* Reserva de libros
* Historial de préstamos, con búsqueda y paginación
* Reseñas de los libros una vez devueltos
* Publicación, edición y eliminación de libros propios
* Perfil de usuario: modificación de datos y listado de libros publicados con filtro por estado
* Renovación automática de la sesión y aviso cuando expira

## Tecnologías utilizadas

* React
* TypeScript
* Vite
* Axios
* JWT (decodificación del token en el cliente)
* PrimeReact
* React Router DOM (routing y navegación entre pantallas)

Backend: Spring Boot + Kotlin (API REST). Repositorio: [booklibre-backend](https://github.com/CaroVillalba/booklibre-backend)

## Arquitectura de los servicios

Toda la comunicación con el backend está centralizada en una capa de **servicios**. Cada recurso tiene su propio servicio, y todos heredan de una clase base común:

```mermaid
classDiagram
    class InterfaceService~T~ {
        <<interface>>
        +getAll() Promise
        +getById(id) Promise
        +create(item) Promise
        +update(item) Promise
        +deleteItem(id) Promise
    }

    class CRUDService~T~ {
        <<abstract>>
        #api AxiosInstance
        #path string
        +getAll(params) Promise
        +getById(id) Promise
        +create(item) Promise
        +update(item) Promise
        +deleteItem(id) Promise
    }

    class RegisterService
    class LibroService
    class ReservaService
    class ReseniaService
    class UsuarioService

    class LoginService {
        +login(loginDto)
        +logout()
        +getLoggedUser() number
    }

    class TokenService {
        <<módulo>>
        +getAccessToken() string
        +getRefreshToken() string
        +setTokens(access, refresh)
        +clearTokens(sessionEnded)
        +getUserIdFromToken() number
        +getUserRolesFromToken() string
        +isSessionExpired() boolean
        +subscribeToTokens(callback)
    }

    class TokenAuthService {
        <<módulo>>
        +refreshAccessToken() string
    }

    InterfaceService <|.. CRUDService
    CRUDService <|-- RegisterService
    CRUDService <|-- LibroService
    CRUDService <|-- ReservaService
    CRUDService <|-- ReseniaService
    CRUDService <|-- UsuarioService
    CRUDService ..> TokenService : agrega el token
    CRUDService ..> TokenAuthService : renueva la sesión
    LoginService ..> TokenService : guarda los tokens
    TokenAuthService ..> TokenService : actualiza los tokens
```

**`CRUDService`** es la clase base. Crea una instancia de Axios con la URL del backend y le agrega dos interceptores:

* **Interceptor de request:** agrega el header `Authorization: Bearer <token>` a cada llamada.
* **Interceptor de response:** detecta cuando el token de acceso venció y lo renueva sin que el usuario lo note (ver la sección siguiente).

## Autenticación y manejo de sesión

El frontend guarda el **token de acceso** y el **refresh token** en `localStorage`. El módulo `TokenService` los administra y expone un mecanismo de suscripción para que la interfaz reaccione cuando cambia la sesión (inicio de sesión, cierre o expiración).

**Renovación automática del token**

Cuando una llamada falla con un `401` por token vencido, el interceptor renueva el token y reintenta la llamada original:

```mermaid
sequenceDiagram
    participant UI as Interfaz
    participant API as CRUDService (Axios)
    participant BE as Backend

    UI->>API: Request con token de acceso
    API->>BE: GET /libros/... (Bearer token)
    BE-->>API: 401 token vencido
    API->>BE: POST /auth/refresh (refresh token)
    BE-->>API: Nuevo access token y refresh token
    API->>API: Guarda los tokens
    API->>BE: Reintenta el request original
    BE-->>API: 200 OK
    API-->>UI: Respuesta
```

* Si varias llamadas fallan al mismo tiempo, **una sola** renueva el token. Las demás esperan en una cola y se reintentan con el token nuevo.
* Cada request se reintenta **una sola vez**, para evitar bucles.
* Si la renovación falla, se borran los tokens y se marca la **sesión como expirada**, para que la interfaz lleve al usuario al inicio de sesión.
* Al modificar el perfil, se renueva el token para que los datos del usuario que viajan en él queden actualizados.

**Datos del usuario desde el token**

El frontend decodifica el JWT para obtener el **id** del usuario logueado (campos `id`, `userId` o `sub`) y sus **roles**, sin hacer una llamada extra al backend.

## Servicios REST consumidos

La URL base es la variable `VITE_API_URL`. Todas las rutas cuelgan de la versión `/v1`.

### Auth

| Método | Ruta | Servicio | Descripción |
| --- | --- | --- | --- |
| `POST` | `/v1/auth/register` | `RegisterService.create` | Registrar un usuario |
| `POST` | `/v1/auth/login` | `LoginService.login` | Iniciar sesión y guardar los tokens recibidos |
| `POST` | `/v1/auth/refresh` | `refreshAccessToken` | Obtener un nuevo token de acceso a partir del refresh token |

### Libros

**Servicio:** `LibroService` · **Base:** `/v1/libros`

| Método | Ruta | Función | Descripción |
| --- | --- | --- | --- |
| `POST` | `/v1/libros/busqueda` | `search` | Buscar libros con filtros. Devuelve resultados paginados |
| `GET` | `/v1/libros/detalle-libro/{id}` | `getLibroPorId` | Detalle de un libro. Recibe `desde` y `hasta` para consultar la disponibilidad |
| `GET` | `/v1/libros/{id}/edicion` | `getLibroParaEdicion` | Obtener un libro para editarlo |
| `POST` | `/v1/libros` | `create` | Publicar un libro |
| `PATCH` | `/v1/libros/{id}` | `update` | Modificar un libro |
| `DELETE` | `/v1/libros/{id}` | `eliminarLibro` | Eliminar un libro |
| `POST` | `/v1/libros/{id}/click` | `logClickLibro` | Registrar un click sobre un libro |

Parámetros de la búsqueda (`POST /v1/libros/busqueda`, en el body):

| Parámetro | Descripción |
| --- | --- |
| `titulo` | Texto a buscar |
| `generos` | Lista de géneros |
| `paginasMin` / `paginasMax` | Rango de cantidad de páginas |
| `isbn` | ISBN del libro |
| `desde` / `hasta` | Rango de fechas en el que el libro debe estar disponible |
| `prestadoPorUsuario` | Nombre del dueño del libro |
| `page` / `size` | Paginación |
| `sortBy` / `direction` | Ordenamiento |

La respuesta paginada tiene la forma `{ content, page, size, totalElements, totalPages }`.

### Reseñas

**Servicio:** `ReseniaService` · **Base:** `/v1/libros`

| Método | Ruta | Función | Descripción |
| --- | --- | --- | --- |
| `GET` | `/v1/libros/{id}/resenias/{pagina}` | `getReseniasPorLibro` | Reseñas de un libro, paginadas |

### Reservas y préstamos

**Servicio:** `ReservaService` · **Base:** `/v1/reservas`

| Método | Ruta | Función | Descripción |
| --- | --- | --- | --- |
| `POST` | `/v1/reservas` | `postReserva` | Reservar un libro para un rango de fechas (`idLibro`, `idLector`, `fechaDesde`, `fechaHasta`) |
| `GET` | `/v1/reservas/mis-prestamos` | `misPrestamos` | Historial de préstamos del usuario, paginado |
| `POST` | `/v1/reservas/{id}/resenia` | `agregarResenia` | Agregar una reseña a una reserva (`rating` y `texto`) |

Parámetros de `GET /v1/reservas/mis-prestamos`:

| Parámetro | Valor por defecto | Descripción |
| --- | --- | --- |
| `tipo` | — | Tipo de préstamos a listar |
| `busqueda` | vacío | Texto a buscar |
| `page` | `0` | Número de página |
| `size` | `4` | Resultados por página |
| `sortBy` | `fechaDesde` | Campo de ordenamiento |
| `direction` | `desc` | Dirección del ordenamiento |

### Usuarios

**Servicio:** `UsuarioService` · **Base:** `/v1/usuario`

| Método | Ruta | Función | Descripción |
| --- | --- | --- | --- |
| `GET` | `/v1/usuario/{id}` | `getUsuarioPorId` | Obtener el perfil de un usuario |
| `PATCH` | `/v1/usuario/{id}` | `updateUsuario` | Modificar los datos del usuario. Luego renueva el token |
| `GET` | `/v1/usuario/{id}/libros` | `getLibrosDeUsuario` | Libros publicados por un usuario, paginados |

Parámetros de `GET /v1/usuario/{id}/libros`:

| Parámetro | Descripción |
| --- | --- |
| `page` / `size` | Paginación |
| `sortBy` / `direction` | Ordenamiento |
| `estado` | Filtro por estado del libro |

## Variables de entorno

| Variable | Descripción | Valor por defecto |
| --- | --- | --- |
| `VITE_API_URL` | URL base de la API del backend, incluyendo `/v1` | `http://localhost:9000/v1` |

Para desarrollo local se puede definir en un archivo `.env` en la raíz del proyecto:

```
VITE_API_URL=http://localhost:9000/v1
```

## Requisitos para ejecutar el proyecto

* Node.js 20 o superior
* npm
* Backend de BookLibre corriendo (ver su README)

## Cómo correr el proyecto

1. Clonar el repositorio
2. Instalar dependencias:

```
npm install
```

3. Levantar el backend y configurar `VITE_API_URL`
4. Ejecutar en modo desarrollo:

```
npm run dev
```

5. Para generar el build de producción:

```
npm run build
```

## Deploy

El frontend y el backend fueron desplegados en **Render**.


Al ser una aplicación de Vite, `VITE_API_URL` se incorpora en el **momento del build**, por lo que debe estar configurada en Render antes de desplegar y apuntar a la URL del backend desplegado.

> Si el backend está en el plan gratuito de Render, puede tardar unos segundos en responder la primera vez porque se suspende tras un período de inactividad.

## Notas adicionales

* Repositorios usados:
  * Frontend: este repositorio
  * Backend: [booklibre-backend](https://github.com/CaroVillalba/booklibre-backend)

## Aprendizajes

Este proyecto permitió:

* Desarrollar una aplicación con React y TypeScript que consume una API REST real
* Centralizar la comunicación con el backend en una capa de servicios reutilizable
* Implementar autenticación con JWT, incluyendo la renovación automática del token con Axios
* Manejar solicitudes concurrentes durante la renovación de la sesión
* Manejar paginación, filtros y ordenamiento desde el cliente
* Desplegar el frontend en Render
* Trabajar en equipo con control de versiones

## Equipo de trabajo

* Carolina Villalba
* Valentino Salguero
* Lucía Arrieta
* Ulises Zagare
* Matias Anastasio
