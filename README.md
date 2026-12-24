# GamerZone — Fullstack (Frontend + Backend)
# GamerZone

Aplicación web de la tienda de videojuegos **GamerZone**, integrada con el backend de microservicios a través del API Gateway (catálogo público, autenticación única por roles, registro, contacto y panel de administración de juegos con subida de imágenes).
**Plataforma Fullstack de E-Commerce de videojuegos digitales** desarrollada para la asignatura *Desarrollo Fullstack II (DSY1104)* en **DUOC UC**.

## Estructura del repositorio
![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8.3-646CFF?logo=vite&logoColor=white)
![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1.2-6DB33F?logo=springboot&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-21c%20XE-F80000?logo=oracle&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-187%20tests-6E9F18?logo=vitest&logoColor=white)
![JUnit 5](https://img.shields.io/badge/JUnit%205-133%20tests-25A162?logo=junit5&logoColor=white)

- **Raíz (`/`)**: Frontend en React 18 + Vite (Nginx en Docker, puerto `5173`).
- **`backend/`**: Backend de microservicios Spring Boot + Oracle + API Gateway (puerto `8080`, con su propio `README.md` y `docker-compose.yml`).
---

### Levantar todo con Docker
## Descripción general y alcance

1. Configura `backend/.env` a partir de `backend/.env.example` y levanta el backend:
**GamerZone** es una tienda web de videojuegos digitales basada en una arquitectura de microservicios con **Spring Boot** y **Oracle 21c XE** (*Database per Service*), consumida por una SPA en **React** a través de un **API Gateway** unificado.

- **Incluye:** catálogo público con búsqueda y detalle de juegos, autenticación única por roles (`CLIENTE` / `ADMINISTRADOR`), registro validado con RUT chileno (Módulo 11), carrito persistente con cupones y cotizaciones firmadas (HMAC), checkout idempotente con historial de pedidos, formulario de contacto y panel de administración completo (catálogo con subida de imágenes, pedidos, mensajes de contacto y usuarios).
- **Fuera de alcance:** no integra pasarela de pago real (los pedidos se registran en estado `REGISTRADO_SIN_PAGO`) ni servidor SMTP real para envío de correos electrónicos.

> [!NOTE]
> Este repositorio no incluye capturas de pantalla de la interfaz en producción; puedes probar la aplicación completa en `http://localhost:5173` y explorar los endpoints en `http://localhost:8080/swagger-ui.html`.

---

## Arquitectura del sistema

La solución se despliega en **3 contenedores Docker** (`frontend`, `backend` y `oracle`). Solo se exponen al host los puertos **`5173`** (Nginx/SPA) y **`8080`** (API Gateway).

```mermaid
flowchart TB
    Browser["Navegador del Usuario"]

    subgraph Host["Puertos expuestos al host"]
        FE_Port["localhost:5173"]
        GW_Port["localhost:8080"]
    end

    Browser --> FE_Port
    Browser --> GW_Port

    subgraph DockerFE["Contenedor: frontend"]
        Nginx["Nginx Alpine (SPA React 18 + Vite)"]
    end

    FE_Port --> Nginx

    subgraph Net["Red interna: gamerzone-net"]
        subgraph DockerBE["Contenedor: backend (7 servicios Java 21)"]
            GW["api-gateway :8080 (Rate Limit, CORS, Swagger UI)"]
            Eureka["ms-discovery :8086 (Eureka Server)"]
            Auth["ms-auth :8082 (JWT RS256, JWKS, CSRF, Argon2id)"]
            Catalogo["ms-catalogo :8081 (Productos y Media)"]
            Carrito["ms-carrito :8083 (Carrito, Cupones, Cotización HMAC)"]
            Pedido["ms-pedido :8084 (Checkout Idempotente, Snapshots)"]
            Contacto["ms-contacto :8085 (Mensajes de Contacto)"]
        end

        Media[("Volumen: catalogo_media (/app/media)")]

        subgraph DockerDB["Contenedor: oracle (Oracle 21c XE :1521)"]
            DB_Auth[("MS_AUTH")]
            DB_Catalogo[("MS_CATALOGO")]
            DB_Carrito[("MS_CARRITO")]
            DB_Pedido[("MS_PEDIDO")]
            DB_Contacto[("MS_CONTACTO")]
        end
    end

    GW_Port --> GW
    GW --> Eureka
    GW --> Auth
    GW --> Catalogo
    GW --> Carrito
    GW --> Pedido
    GW --> Contacto

    Catalogo --> Media

    Auth --> DB_Auth
    Catalogo --> DB_Catalogo
    Carrito --> DB_Carrito
    Pedido --> DB_Pedido
    Contacto --> DB_Contacto
```

### Servicios y puertos

| Contenedor | Servicio | Puerto | Expuesto al host | Responsabilidad principal |
| :--- | :--- | :---: | :---: | :--- |
| `frontend` | `nginx` (React SPA) | `5173 -> 80` | Sí | Sirve la SPA compilada (`try_files`) y assets estáticos. |
| `backend` | `api-gateway` | `8080` | Sí | Entrada única HTTP, ruteo vía Eureka, rate limiting, CORS y Swagger UI unificado. |
| `backend` | `ms-catalogo` | `8081` | No | Catálogo público/admin y subida/entrega de imágenes (`/app/media`). |
| `backend` | `ms-auth` | `8082` | No | Registro, login, sesiones (refresh cookie + CSRF), emisión JWT RS256 / JWKS y usuarios admin. |
| `backend` | `ms-carrito` | `8083` | No | Carrito autenticado, cupones, cotizaciones firmadas (HMAC) y reservas. |
| `backend` | `ms-pedido` | `8084` | No | Creación idempotente de pedidos con snapshots inmutables e historial. |
| `backend` | `ms-contacto` | `8085` | No | Formulario público de contacto y gestión admin de mensajes. |
| `backend` | `ms-discovery` | `8086` | No | Servidor Eureka para registro y descubrimiento de servicios. |
| `oracle` | `Oracle 21c XE` | `1521` | No | Base de datos (`XEPDB1`) con 5 esquemas aislados (`MS_*`) y volumen `oracle_data`. |

---

## Funcionalidades principales

### Por rol de usuario

| Rol | Capacidades |
| :--- | :--- |
| **Visitante** | Navegar por inicio, catálogo (`/productos`), detalle de juego (`/detalle/:id`), noticias (`/noticias`), nosotros (`/nosotros`), enviar mensajes de contacto (`/contacto`), registrarse (`/registro`) e iniciar sesión (`/login`). |
| **Cliente** | Gestionar su carrito persistente (`/carrito`), aplicar cupones de descuento, generar cotización firmada, confirmar pedido idempotente y consultar su historial (`/mis-pedidos`). |
| **Administrador** | Acceder al panel `/admin` para crear/editar/activar/desactivar/eliminar juegos, subir portadas/imágenes, revisar pedidos y administrar mensajes de contacto. |

*(Las rutas `/admin/login` redirigen a `/login`, que opera como login único por rol).*

### Seguridad implementada

- **Autenticación JWT RS256 + JWKS:** Access token de 10 minutos almacenado **solo en memoria JS** (nunca en `localStorage` ni `sessionStorage`) y validado por los microservicios vía `/.well-known/jwks.json`.
- **Refresh token seguro y multipestaña:** Cookie `HttpOnly` (`gz_refresh`) con rotación y revocación de familia, sincronizada entre pestañas con **Web Locks API** (`navigator.locks`) y el evento `storage`.
- **Protección CSRF y CORS:** Endpoints de sesión protegidos con `X-CSRF-TOKEN` y validación estricta de `Origin`.
- **Contraseñas e identidad:** Hashing con **Argon2id** y validación de RUT chileno con **Módulo 11**.
- **Rate Limiting por IP en `api-gateway`:**
  - `POST /api/v1/auth/login` y `POST /api/v1/auth/refresh`: **10 solicitudes/minuto**.
  - `POST /api/v1/auth/register` y `POST /api/v1/contact-messages`: **5 solicitudes/hora**.
- **Integridad de compras y medios:** Cotizaciones firmadas con **HMAC**, checkout idempotente (`Idempotency-Key` UUID v4) con snapshots inmutables, validación de imágenes por *magic bytes* (`JPG`/`PNG`/`WEBP`, máx. 5 MB), sanitización HTML con **DOMPurify** y respuestas de error bajo estándar **RFC 7807** (`application/problem+json`).
- **Guards en frontend:** `AdminRoute`, `ClientRoute` y `GuestRoute` para proteger las 12 rutas funcionales de la SPA.

---

## Stack tecnológico

| Capa | Tecnologías |
| :--- | :--- |
| **Frontend** | React 18.3, Vite 8.3, React Router 7, Bootstrap 5.3, Bootstrap Icons, DOMPurify, Nginx Alpine |
| **Backend** | Java 21, Spring Boot 4.1.2, Spring Cloud Gateway, Spring Cloud Netflix Eureka, Flyway, SpringDoc OpenAPI |
| **Persistencia** | Oracle 21c XE (`gvenzl/oracle-xe:21.3.0-slim`), 5 esquemas aislados, 13 migraciones Flyway (`ddl-auto=validate`) |
| **Seguridad** | Argon2id, JWT RS256 / JWKS, HMAC, Cookie `HttpOnly` + CSRF, Rate Limiting por IP, RFC 7807 |
| **Testing** | Vitest, Testing Library, JUnit 5, Spring Test, H2, Oracle PL/SQL (`ROLLBACK`), PowerShell E2E |
| **Infraestructura** | Docker, Docker Compose, GitHub |

---

## Instalación y despliegue rápido (Docker)

### Prerrequisitos

- **Docker Desktop** con soporte WSL2 habilitado (en Windows).
- **Memoria RAM recomendada:** al menos **6–8 GB** asignados a Docker/WSL2 (Oracle 21c XE + 7 servicios JVM en paralelo).
- **Opcional (solo para tests locales fuera de Docker):** Node.js 22 y Java 21.

### Paso 1: Clonar el repositorio

```bash
git clone https://github.com/dapanipiepel/trabajo-fullstack_Gamer-Web.git
cd trabajo-fullstack_Gamer-Web
```

### Paso 2: Configurar `backend/.env`

Copia la plantilla y reemplaza todos los valores `REEMPLAZAR_...` (nunca subas `.env` al repositorio):

```powershell
# PowerShell (Windows)
Copy-Item backend\.env.example backend\.env
```

```bash
# Bash (Linux/macOS)
cp backend/.env.example backend/.env
```

Genera el par de llaves **RSA-2048** en Base64 de una sola línea usando Docker (sin instalar OpenSSL ni Java localmente) y pega `JWT_PRIVATE_KEY` y `JWT_PUBLIC_KEY` en `backend/.env`:

```powershell
docker run --rm eclipse-temurin:21-jre sh -c 'openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out /tmp/k.pem 2>/dev/null; echo JWT_PRIVATE_KEY=$(openssl pkcs8 -topk8 -nocrypt -in /tmp/k.pem -outform DER | base64 -w0); echo JWT_PUBLIC_KEY=$(openssl pkey -in /tmp/k.pem -pubout -outform DER | base64 -w0)'
```

> [!IMPORTANT]
> `BOOTSTRAP_ADMIN_EMAIL` debe usar un dominio permitido (`@duoc.cl`, `@duocuc.cl`, `@profesor.duoc.cl` o `@gmail.com`) y `BOOTSTRAP_ADMIN_PASSWORD` debe tener entre 12 y 128 caracteres. Solo se crea cuando el esquema `MS_AUTH` está vacío.

### Paso 3: Levantar Backend (Oracle + 7 microservicios)

```powershell
cd backend
docker compose up -d --build
docker compose ps
```

2. Desde la raíz del repositorio levanta el frontend:
Espera a que tanto `oracle` como `backend` muestren estado **`healthy`** (el primer arranque tarda unos minutos mientras Oracle inicializa `XEPDB1` y Flyway aplica las migraciones).

```bash
### Paso 4: Levantar Frontend (Nginx + React SPA)

Desde la raíz del repositorio:

```powershell
cd ..
docker compose up -d --build
```

3. Abre `http://localhost:5173` en tu navegador.
*(Si deseas usar una URL distinta para el API Gateway, define `VITE_API_URL` en un `.env` en la raíz usando `.env.example` como referencia).*

## Stack
### URLs de acceso

- **React 18** + **Vite**
- **React Router**
- **Bootstrap 5** y **Bootstrap Icons**
- **DOMPurify** (sanitización de descripciones HTML)
- **Vitest** + **Testing Library**
- **Tienda Web (Frontend):** `http://localhost:5173`
- **API Gateway:** `http://localhost:8080`
- **Swagger UI unificado (5 microservicios):** `http://localhost:8080/swagger-ui.html`
- **JWKS público:** `http://localhost:8080/.well-known/jwks.json`

## Requisitos previos y levantamiento
### Datos iniciales (Flyway `V2`)

1. Levanta primero el repositorio del **backend** (API Gateway disponible en `http://localhost:8080`, con CORS habilitado para `http://localhost:5173`).
2. Luego levanta este frontend con cualquiera de las dos opciones:
- **Catálogo (`ms-catalogo`):** **6 videojuegos** sembrados automáticamente con UUIDs fijos.
- **Cupones (`ms-carrito`):** **`GAMER10`** y **`DUOC2026`** (10% de descuento).
- **Administrador bootstrap (`ms-auth`):** credenciales configuradas en `backend/.env`.

### Desarrollo local
### Apagado seguro

```bash
npm ci
npm run dev
Conserva los datos de Oracle (`oracle_data`) y las imágenes subidas (`catalogo_media`):

```powershell
# Apagar frontend (desde la raíz)
docker compose down

# Apagar backend y Oracle
cd backend
docker compose down
```

Abre `http://localhost:5173`.
*(Usa `docker compose down -v` **únicamente** si deseas borrar por completo la base de datos y las imágenes).*

### Con Docker
---

```bash
docker compose up -d --build
## Resumen de APIs

Todas las rutas se consumen a través de **`http://localhost:8080`**. La documentación interactiva completa está disponible en **[Swagger UI](http://localhost:8080/swagger-ui.html)**.

| Microservicio | Prefijo / Endpoints principales | Descripción |
| :--- | :--- | :--- |
| **`ms-auth`** | `GET /api/v1/auth/csrf`, `POST /api/v1/auth/register`, `POST /api/v1/auth/login`, `POST /api/v1/auth/refresh`, `POST /api/v1/auth/logout`, `GET /api/v1/auth/me`, `GET /.well-known/jwks.json` | Autenticación, CSRF, sesión JWT/cookie y descubrimiento de llaves públicas. |
| **`ms-auth` (Admin)** | `GET/PATCH/DELETE /api/v1/admin/users/**` | Gestión administrativa de usuarios, estado y rol. |
| **`ms-catalogo`** | `GET /api/v1/products`, `GET /api/v1/products/{id}`, `GET /api/v1/products/media/{archivo}` | Consulta pública del catálogo y entrega de imágenes. |
| **`ms-catalogo` (Admin)** | `GET/POST/PUT/PATCH/DELETE /api/v1/admin/products/**`, `POST /api/v1/admin/products/media` | CRUD de videojuegos y carga de imágenes (multipart). |
| **`ms-carrito`** | `GET/DELETE /api/v1/cart`, `POST/PATCH/DELETE /api/v1/cart/items/**`, `PUT/DELETE /api/v1/cart/coupon`, `POST /api/v1/cart/quotes`, `POST/PATCH/DELETE /api/v1/cart/reservations/**` | Carrito autenticado, cupones, cotizaciones HMAC y reservas (alias `/api/v1/carrito`). |
| **`ms-pedido`** | `POST /api/v1/orders`, `GET /api/v1/orders/me`, `GET /api/v1/admin/orders/**` | Checkout idempotente, historial del cliente y vista admin. |
| **`ms-contacto`** | `POST /api/v1/contact-messages`, `GET/PATCH/DELETE /api/v1/admin/contact-messages/**` | Envío público de mensajes y gestión admin (alias `/api/v1/contactos`). |

---

## Estructura del repositorio

```text
trabajo-fullstack_Gamer-Web/
├── backend/
│   ├── api-gateway/                # Spring Cloud Gateway, rate limit, CORS y Swagger UI
│   ├── ms-discovery/               # Servidor Eureka (:8086)
│   ├── ms-auth/                    # Autenticación, JWT RS256, JWKS y usuarios (:8082)
│   ├── ms-catalogo/                # Catálogo de videojuegos y media (:8081)
│   ├── ms-carrito/                 # Carrito, cupones y cotizaciones HMAC (:8083)
│   ├── ms-pedido/                  # Pedidos idempotentes y snapshots (:8084)
│   ├── ms-contacto/                # Mensajes de contacto (:8085)
│   ├── docker/backend/             # Dockerfile unificado y start-backend.sh
│   ├── infra/
│   │   ├── oracle/                 # init-users.sh, compose.test.yml, pruebas/*.sql y test-jwt-integration.ps1
│   │   └── e2e/                    # e2e-gateway.ps1
│   ├── .env.example                # Plantilla de variables de entorno del backend
│   └── docker-compose.yml          # Orquestación de oracle + backend
├── public/                         # Assets estáticos (favicon, portadas, banners, video)
├── src/
│   ├── components/                 # Atomic Design: atoms, molecules, organisms, templates
│   ├── context/                    # SesionContext (JWT en memoria, Web Locks, storage)
│   ├── hooks/                      # useCart
│   ├── pages/                      # Páginas de las 12 rutas funcionales
│   ├── services/                   # Clientes HTTP desacoplados (apiClient, *Api.js)
│   ├── utils/                      # Validaciones RUT, email, imágenes, video y formato
│   └── App.jsx                     # Enrutamiento y guards (AdminRoute, ClientRoute, GuestRoute)
├── .env.example                    # Plantilla VITE_API_URL
├── Dockerfile                      # Multi-etapa node:22-alpine -> nginx:alpine
├── nginx.conf                      # Configuración SPA (try_files)
├── docker-compose.yml              # Orquestación del contenedor frontend
└── package.json                    # Scripts y dependencias del frontend
```

Compila la aplicación en una imagen multi-etapa (`node:22-alpine` → `nginx:alpine`) y la expone en `http://localhost:5173` con soporte de rutas SPA (`try_files`).
---

## Variables de entorno
## Pruebas automatizadas

| Variable | Por defecto | Descripción |
| :--- | :--- | :--- |
| `VITE_API_URL` | `http://localhost:8080` | URL base del API Gateway. Referencia en `.env.example`. |
La suite completa suma **651 verificaciones automatizadas** distribuidas en **5 niveles**:

## Autenticación, sesión y guardias
| Nivel | Suite / Tecnología | Alcance | Verificaciones |
| :---: | :--- | :--- | :---: |
| 1 | **Frontend** (`Vitest` + `Testing Library`) | 38 archivos de test en componentes, páginas, hooks, servicios y utilidades. | **187 tests** |
| 2 | **Backend** (`JUnit 5` + `Spring Test` + `H2`) | 34 archivos / 133 métodos `@Test` en los 7 módulos Java. | **133 tests** |
| 3 | **Oracle PL/SQL** (`backend/infra/oracle/pruebas/`) | 5 scripts que validan constraints, triggers y semillas con `ROLLBACK`. | **222 aserciones** |
| 4 | **Integración Multi-MS** (`test-jwt-integration.ps1`) | JWT/JWKS, rotación refresh, CSRF y persistencia real en Oracle aislado. | **78 verificaciones** |
| 5 | **E2E por Gateway** (`e2e-gateway.ps1`) | Flujo HTTP real extremo a extremo por `http://localhost:8080`. | **31 pasos** |
| | **Total** | | **651 verificaciones** |

- **Login único por roles (`/login`)**: todos los usuarios ingresan por la misma pantalla (`/admin/login` redirige a `/login`). Según el rol devuelto por `ms-auth`, el frontend redirige:
  - `ADMINISTRADOR` → `/admin` (panel de gestión de juegos; el carrito no aplica a este rol).
  - `CLIENTE` → `/` (tienda pública y carrito).
- **Manejo de sesión**:
  - El **JWT de acceso** se almacena **solo en memoria** (nunca en `localStorage` ni `sessionStorage`).
  - El refresco usa una **cookie `HttpOnly`** (`credentials: 'include'`) y solicitudes protegidas con token CSRF (`X-CSRF-TOKEN`).
  - En `localStorage` se guarda únicamente la marca `gz_sesion_activa="1"` (sin token ni datos personales) para restaurar la sesión al recargar y sincronizar inicio/cierre de sesión entre pestañas mediante el evento `storage`.
  - `refrescar()` utiliza una promesa compartida dentro de la pestaña y la **Web Locks API** (`navigator.locks.request('gz-refresh', ...)`) como candado entre pestañas para evitar el uso simultáneo del refresh token.
- **Guardias de ruta**:
  - `AdminRoute`: protege `/admin`. Muestra `"Cargando..."` mientras se restaura sesión, redirige a `/login` si no hay sesión y muestra un aviso de falta de permisos si el rol es `CLIENTE`.
  - `GuestRoute`: envuelve `/login` y `/registro`. Si ya existe sesión activa redirige a `/admin` (`ADMINISTRADOR`) o `/` (`CLIENTE`).
### Comandos para ejecutar cada suite

## Tests y build

**1. Frontend (desde la raíz):**
```bash
npm ci
npx vitest run
npm run build
```

## Estructura de carpetas (`src/`)
**2. Backend (requiere Java 21; ejecutar en cada módulo):**
```powershell
foreach ($svc in 'api-gateway','ms-discovery','ms-auth','ms-catalogo','ms-carrito','ms-pedido','ms-contacto') {
    Push-Location "backend\$svc"
    .\mvnw.cmd test
    Pop-Location
}
```

```text
src/
├── components/
│   ├── atoms/        # Badge, Button, Input
│   ├── molecules/    # DiscountCoupon, FormField, PasswordInput, ProductCard
│   ├── organisms/    # AdminGameForm, Footer, Navbar, ProductGrid, SystemRequirements
│   └── templates/    # MainLayout, AdminRoute, GuestRoute
├── context/          # SesionContext (SesionProvider y useSesion)
├── pages/            # HomePage, CatalogPage, DetailPage, CartPage, ContactPage,
│                     # AboutPage, NewsPage, LoginPage, RegisterPage, AdminPage
├── services/         # apiClient, authApi, catalogoApi, adminCatalogoApi, contactoApi
├── hooks/            # useCart
└── utils/            # cartUtils, emailUtils, imageUtils, rutUtils, sessionStorageUtils
**3. Oracle PL/SQL (`backend/infra/oracle/pruebas/`):**
> [!WARNING]
> Ejecuta los 5 scripts (`pruebas_ms-auth.sql`, `pruebas_ms-carrito.sql`, `pruebas_ms-catalogo.sql`, `pruebas_ms-contacto.sql`, `pruebas_ms-pedido.sql`) **únicamente en esquemas desechables** de prueba (ver `backend/infra/oracle/compose.test.yml` y `test-schemas.sh`), nunca sobre los esquemas `MS_*` administrados por Flyway.

**4. Integración Multi-MS JWT/JWKS + Oracle:**
Con `backend/infra/oracle/.env` configurado y el contenedor `gamerzone-oracle-test` en ejecución:
```powershell
powershell -ExecutionPolicy Bypass -File backend\infra\oracle\test-jwt-integration.ps1
```

**5. E2E por API Gateway:**
Con `oracle` y `backend` levantados y en estado `healthy`:
```powershell
powershell -ExecutionPolicy Bypass -File backend\infra\e2e\e2e-gateway.ps1
```

---

## Solución de problemas frecuentes

| Síntoma | Causa probable | Solución |
| :--- | :--- | :--- |
| `backend` aún no responde o falla el healthcheck | Oracle 21c XE y los 7 servicios JVM están arrancando (especialmente en el primer build). | Espera a que `docker compose ps` muestre `healthy` en `oracle` y `backend` (`start_period` de 90 s y 240 s respectivamente). Revisa logs con `docker compose logs -f backend`. |
| Respuesta **HTTP 429 Too Many Requests** | Se excedió el *Rate Limit* por IP en `api-gateway` (`login`/`refresh`: 10/min; `register`/`contact-messages`: 5/h). | Espera a que se reinicie la ventana de tiempo antes de reintentar o ejecutar nuevamente la suite E2E. |
| Oracle se detiene o el sistema se queda sin memoria | Límite de RAM insuficiente en WSL2 / Docker Desktop. | Asigna al menos 6–8 GB de RAM en `%UserProfile%\.wslconfig` (en Windows) y ejecuta `wsl --shutdown` antes de reiniciar Docker Desktop. |

---

## Equipo de desarrollo

| Integrante | GitHub | Proyecto |
| :--- | :--- | :--- |
| **Kamen** | [@BadPek](https://github.com/BadPek) | GamerZone — DSY1104 (DUOC UC) |
| **Daniel Rivas** | [@dapanipiepel](https://github.com/dapanipiepel) | GamerZone — DSY1104 (DUOC UC) |
| **Sara Tigreros** | [@isatigreros](https://github.com/isatigreros) | GamerZone — DSY1104 (DUOC UC) |

---

<sub>Proyecto académico desarrollado para Desarrollo Fullstack II (DSY1104) — DUOC UC.</sub>
