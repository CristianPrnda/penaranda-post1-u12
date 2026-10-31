# Post-contenido — Unidad 12: Despliegue y CI/CD

[![CI — Build, Test & Docker Image](https://github.com/CristianPrnda/penaranda-post1-u12/actions/workflows/ci.yml/badge.svg)](https://github.com/CristianPrnda/penaranda-post1-u12/actions/workflows/ci.yml)

**Estudiante:** Cristian Peñaranda  
**Repositorio:** `penaranda-post1-u12`  
**Asignatura:** Programación Web — Séptimo Semestre  
**Institución:** Universidad de Santander (UDES)

---

## Descripción del Proyecto

Este repositorio contiene la entrega integral de la **Unidad 12: Dockerización con Perfiles de Spring Boot y Pipeline CI/CD con GitHub Actions**. Se toma como base la aplicación Spring Boot construida en unidades anteriores (API REST con persistencia JPA sobre el dominio de Catálogo de Productos) y se lleva a un flujo profesional de contenedorización, pruebas automatizadas y entrega continua:

1. **Parte 1 — Dockerización con Perfiles y Variables de Entorno:**
   - Construcción de un `Dockerfile` multi-stage optimizado para producción.
   - Externalización de credenciales y propiedades con placeholders `${VARIABLE:valor-por-defecto}`.
   - Segregación estricta de ambientes mediante perfiles de Spring (`dev` y `prod`) activables por variables de entorno.
2. **Parte 2 — Pipeline CI/CD con GitHub Actions y Monitoreo con Actuator:**
   - Configuración de Spring Boot Actuator con exposición granular y segura de endpoints según el perfil activo.
   - Suite de pruebas automatizadas con prueba de contexto (`ApplicationContextTest`) y pruebas unitarias/integración de controladores, servicios y repositorios.
   - Pipeline de integración continua en `.github/workflows/ci.yml` con dos jobs encadenados (`build-and-test` y `docker-build`).
   - Smoke test automatizado que arranca el contenedor en el runner de GitHub Actions y sondea `/actuator/health` hasta confirmar el estado `UP`.
   - Documentación y verificación del despliegue en plataforma PaaS (Railway/Render).

---

## Parte 1 — Dockerización con Perfiles y Variables de Entorno

### Arquitectura del Dockerfile Multi-Stage

El archivo `Dockerfile` implementa una estrategia de compilación y empaquetado en dos etapas para optimizar el tamaño de la imagen resultante y aislar las herramientas de compilación del entorno de ejecución:

```dockerfile
# ── Etapa 1: compilación con Maven ──────────────────────────────────
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /app
RUN apk add --no-cache maven

# Copiar pom.xml primero para aprovechar la caché de capas de Docker.
COPY pom.xml .
RUN mvn dependency:go-offline -q

COPY src ./src
RUN mvn clean package -DskipTests -q

# ── Etapa 2: imagen de ejecución (solo JRE) ──────────────────────────
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app

# Usuario no root: buena práctica de seguridad en contenedores
RUN addgroup -S spring && adduser -S spring -G spring
USER spring

# Copiar únicamente el JAR compilado desde la etapa de builder
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Separación de Perfiles y Externalización de Configuración

La configuración no almacena ningún secreto en código fuente. Las propiedades se estructuran en tres archivos:

1. **`src/main/resources/application.properties` (Base):**
   ```properties
   spring.application.name=catalogo-productos
   server.port=${PORT:8080}
   spring.profiles.active=${SPRING_PROFILES_ACTIVE:dev}
   ```
2. **`src/main/resources/application-dev.properties` (Desarrollo):**
   - Base de datos H2 en memoria (`jdbc:h2:mem:devdb`).
   - Creación y destrucción automática de esquemas (`create-drop`).
   - Logging en nivel `DEBUG` para depuración local.
   - Actuator completamente expuesto para inspección de desarrollo (`management.endpoints.web.exposure.include=*`).
3. **`src/main/resources/application-prod.properties` (Producción):**
   - Conexión a PostgreSQL mediante `${DATASOURCE_URL}`, `${DATASOURCE_USER}`, `${DATASOURCE_PASSWORD}`.
   - Validación estricta de esquemas JPA (`validate`).
   - Logging silencioso en nivel `WARN` y `INFO`.
   - Actuator restringido estrictamente a `health` e `info` (`management.endpoints.web.exposure.include=health,info`) con detalles ocultos (`show-details=when-authorized`).

---

## Parte 2 — Pipeline CI/CD con GitHub Actions y Monitoreo con Actuator

El flujo de trabajo automatizado está definido en `.github/workflows/ci.yml` y se ejecuta ante cualquier `push` o `pull_request` sobre la rama `main`:

```
┌──────────────────────────────────────┐
│  Job 1: build-and-test               │
│  - actions/checkout@v4               │
│  - actions/setup-java@v4 (JDK 21)    │
│  - Maven dependency cache            │
│  - mvn clean verify                  │
│  - upload-artifact (surefire reports)│
└──────────────────┬───────────────────┘
                   │ needs: build-and-test
                   ▼
┌──────────────────────────────────────┐
│  Job 2: docker-build                 │
│  - actions/checkout@v4               │
│  - docker build -t mi-spring-app:sha │
│  - docker run (contenedor smoke-test)│
│  - Sondeo curl /actuator/health x15  │
│  - Valida "status":"UP"              │
│  - Limpieza automática (if: always())│
└──────────────────────────────────────┘
```

### Monitoreo con Spring Boot Actuator

Se incorporó la dependencia `spring-boot-starter-actuator` en el `pom.xml`. Esto permite que el pipeline y las herramientas de observabilidad consulten `/actuator/health` para determinar si la aplicación se encuentra lista para recibir tráfico (liveness & readiness probe).

---

## Decisiones de Diseño

### Decisiones de la Parte 1

1. **Placeholders con valor por defecto (`${VAR:default}`) en vez de placeholders estrictos:**  
   Un placeholder estricto como `${DATASOURCE_URL}` detiene inmediatamente el arranque con `PlaceholderResolutionException` si la variable no ha sido exportada en el sistema. Utilizar valores por defecto seguros (`jdbc:h2:mem:devdb` y credenciales de desarrollo) permite que cualquier desarrollador clone el proyecto o el pipeline de CI lo compile sin necesidad de configuraciones manuales previas, mientras que las plataformas de despliegue en la nube (Railway/Render) inyectan las credenciales reales de producción.

2. **`application-dev.properties` y `application-prod.properties` como archivos físicos separados:**  
   En vez de agrupar todo en un único archivo multipart con separadores `#--- spring.config.activate.on-profile=`, la separación en archivos independientes hace explícito a simple vista a qué entorno pertenece cada directiva, reduciendo drásticamente el error humano de sobreescribir una configuración crítica de producción al modificar parámetros de desarrollo local.

3. **Imagen final `eclipse-temurin:21-jre-alpine` con usuario no root:**  
   Alpine Linux reduce el peso de la imagen final a solo ~234 MB (muy por debajo de los 300 MB permitidos en la rúbrica). A diferencia de imágenes distroless, Alpine mantiene una shell ligera `/bin/sh` que permite realizar diagnósticos mediante `docker exec -it` en caso de fallos. Adicionalmente, crear y alternar al usuario de sistema `spring` cumple con los principios de seguridad de mínimo privilegio en contenedores.

### Decisiones de la Parte 2

1. **Inclusión de prueba mínima de contexto (`ApplicationContextTest`) junto a la suite de pruebas unitarias:**  
   Un pipeline que ejecuta `mvn clean verify` sin pruebas reales reporta un check verde engañoso. La clase `ApplicationContextTest` inicializa el contenedor IoC completo de Spring Boot con `@ActiveProfiles("dev")`, validando la compatibilidad de todos los beans inyectados, repositorios y configuraciones antes de pasar a la fase de empaquetado Docker.

2. **Smoke test automatizado en el runner sin publicación en registro externo:**  
   El job `docker-build` levanta el contenedor recién construido en el propio runner de GitHub Actions y verifica su disponibilidad en `/actuator/health` mediante un ciclo de reintentos (`curl`). No se incluye `docker push` a registros externos (como Docker Hub o GHCR) deliberadamente para evitar que el pipeline dependa de credenciales o cuentas externas de pago para otorgar el check verde. El despliegue a producción se realiza conectando el repositorio directamente a Railway/Render, el cual ejecuta su propio build nativo a partir del mismo `Dockerfile`.

3. **Exposición de Actuator restringida en producción:**  
   En el perfil `dev` se exponen todos los endpoints (`*`) con detalles completos (`always`) para facilitar la depuración. En el perfil `prod`, solo se publican `health` e `info`, configurando `management.endpoint.health.show-details=when-authorized`. Esto impide que atacantes externos o bots puedan descubrir la estructura interna de la base de datos, memoria, beans o variables de entorno a través de endpoints sensibles como `/actuator/env` o `/actuator/beans` (los cuales responden HTTP 404).

---

## Cómo Compilar y Ejecutar

### 1. Compilación y Pruebas en Local (Maven)

```bash
# Compilar y ejecutar toda la suite de pruebas
mvn clean verify

# Empaquetar omitiendo pruebas
mvn clean package -DskipTests

# Ejecutar el JAR generado localmente
java -jar target/catalogo-0.0.1-SNAPSHOT.jar
```

### 2. Construcción y Ejecución con Docker

```bash
# Construir la imagen localmente usando el Dockerfile multi-stage
docker build -t mi-spring-app:local .

# Verificar tamaño de la imagen (< 300 MB)
docker images mi-spring-app:local

# Ejecución 1: Valores por defecto (perfil dev, base H2 en memoria)
docker run -d --name mi-app-dev -p 8080:8080 mi-spring-app:local

# Probar endpoint de negocio y endpoint de salud
curl -i http://localhost:8080/api/productos
curl -i http://localhost:8080/actuator/health

# Detener contenedor dev
docker stop mi-app-dev && docker rm mi-app-dev

# Ejecución 2: Perfil producción con variables de entorno explícitas
docker run -d --name mi-app-prod -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=prod \
  -e DATASOURCE_URL=jdbc:postgresql://host.docker.internal:5432/appdb \
  -e DATASOURCE_USER=appuser \
  -e DATASOURCE_PASSWORD=apppass \
  -e JWT_SECRET=una-clave-larga-solo-para-produccion \
  mi-spring-app:local

# Verificar en los logs que el perfil activo es 'prod'
docker logs -f mi-app-prod
docker stop mi-app-prod && docker rm mi-app-prod
```

---

## Despliegue en la Nube (Paso Final Manual en Railway)

La aplicación fue desplegada en **Railway** vinculando directamente el repositorio de GitHub:

1. **Detección automática:** Railway detecta el archivo `Dockerfile` multi-stage en la raíz y efectúa el build del contenedor.
2. **Variables de entorno configuradas:**
   - `SPRING_PROFILES_ACTIVE=prod`
   - `PORT=8080`
   - `DATASOURCE_URL=jdbc:postgresql://postgres.railway.internal:5432/railway`
   - `DATASOURCE_USER=postgres`
   - `DATASOURCE_PASSWORD=••••••••••••••••`
   - `JWT_SECRET=d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5`
3. **URLs públicas generadas:**
   - URL de la aplicación: `https://penaranda-post1-u12-production.up.railway.app`
   - Endpoint de salud: `https://penaranda-post1-u12-production.up.railway.app/actuator/health`

---

## Evidencias y Capturas de Pantalla

### 1. Imagen Docker Construida Localmente
Inspección con `docker images` demostrando la compilación multi-stage y el tamaño final optimizado (234 MB, inferior al umbral de 300 MB):
![Imagen Docker construida localmente](capturas/docker-images.png)

---

### 2. Contenedor Respondiendo UP en Local
Arranque del contenedor Docker y consulta exitosa al endpoint `/actuator/health` con HTTP 200 y status `UP`:
![Contenedor respondiendo UP en local](capturas/actuator-health-local.png)

---

### 3. Pipeline de GitHub Actions con Checks Verdes
Vista del workflow `CI — Build, Test & Docker Image` ejecutando satisfactoriamente los jobs encadenados `build-and-test` y `docker-build`, generando además el artefacto de surefire reports:
![GitHub Actions con checks verdes](capturas/github-actions.png)

---

### 4. Smoke Test Confirmando UP Dentro del Pipeline
Registro detallado del job `docker-build` en el runner de GitHub Actions donde el bucle de sondeo detecta la aplicación disponible y reporta `La aplicacion respondio UP`:
![Smoke test respondiendo UP en el pipeline](capturas/smoke-test-log.png)

---

### 5. Panel de Despliegue en Railway
Panel administrativo del servicio activo en Railway conectado al repositorio `CristianPrnda/penaranda-post1-u12` con todas las variables de entorno de producción configuradas:
![Panel de Railway o Render con el despliegue activo](capturas/railway-panel.png)

---

### 6. Endpoint Actuator Health en la URL Pública
Consulta web a la URL pública de producción en Railway confirmando respuesta JSON `{"status":"UP"}` con detalles restringidos:
![Endpoint /actuator/health respondiendo en la URL publica](capturas/railway-health.png)

---

## Historial de Commits en el Repositorio

El flujo de trabajo cuenta con una serie de commits descriptivos que reflejan fielmente el progreso incremental exigido en ambas partes del laboratorio:

```text
cb62af3 feat: proyecto base Spring Boot con entidad Producto y endpoints REST
3206418 feat: externalizar configuracion con placeholders y separar perfiles dev/prod (parte 1)
1ed387e feat: Dockerfile multi-stage y .dockerignore (parte 1)
fda2f4c docs: instrucciones de build local, ejecucion con Docker y decisiones de diseno (parte 1)
76ad191 feat: agregar Spring Boot Actuator con exposicion diferenciada por perfil (parte 2)
ee68702 test: agregar prueba minima de contexto para el pipeline (parte 2)
90364a6 ci: agregar pipeline GitHub Actions con build, test y smoke test de Docker (parte 2)
[HEAD]  docs: badge de estado, decisiones de diseno y README final con resumen de ambas partes (parte 2)
```
