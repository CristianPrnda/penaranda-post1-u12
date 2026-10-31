# Post-contenido — Unidad 12: Despliegue y CI/CD

## Descripción
Repositorio del laboratorio de la Unidad 12 de Programación Web — Séptimo Semestre. Contiene la aplicación Spring Boot dockerizada con un Dockerfile multi-stage y perfiles dev/prod (Parte 1), que se extenderá con un pipeline de integración continua con GitHub Actions y monitoreo con Spring Boot Actuator (Parte 2).

## Parte 1 — Dockerización con Perfiles y Variables de Entorno
El Dockerfile multi-stage compila el proyecto con Maven en una etapa JDK y ejecuta el JAR resultante en una etapa JRE Alpine con un usuario no root. La configuración sensible se externaliza en application.properties con placeholders `${VAR:default}`: sin variables de entorno, la aplicación arranca con el perfil dev (H2 en memoria); con `SPRING_PROFILES_ACTIVE=prod` y las variables `DATASOURCE_URL` / `DATASOURCE_USER` / `DATASOURCE_PASSWORD` (y `JWT_SECRET` si aplica), arranca con la configuración de producción.

## Decisiones de diseño
1. **Placeholders con valor por defecto (`${VAR:default}`) en vez de placeholders estrictos**: permite arrancar sin fricción en local y en CI, y deja los valores reales para producción evitando errores de tipo `PlaceholderResolutionException`.
2. **`application-dev.properties` y `application-prod.properties` como archivos separados en vez de un único archivo con bloques condicionales**: hace explícito qué configuración corresponde a cada ambiente y evita modificaciones accidentales de propiedades de producción durante el desarrollo.
3. **Imagen final `eclipse-temurin` JRE Alpine en vez de distroless**: reduce el tamaño de la imagen significativamente frente al JDK completo sin sacrificar la posibilidad de depurar el contenedor con `docker exec -it`.

## Instrucciones de build local y ejecución con Docker
1. Compilar y empaquetar en local:
   ```bash
   mvn clean package -DskipTests
   ```
2. Construir la imagen Docker:
   ```bash
   docker build -t mi-spring-app:local .
   ```
3. Ejecutar contenedor con perfil `dev` (valores por defecto):
   ```bash
   docker run -d --name mi-app-dev -p 8080:8080 mi-spring-app:local
   curl http://localhost:8080/api/productos
   ```
4. Ejecutar contenedor con perfil `prod` y variables de entorno:
   ```bash
   docker run -d --name mi-app-prod -p 8080:8080 \
     -e SPRING_PROFILES_ACTIVE=prod \
     -e DATASOURCE_URL=jdbc:postgresql://host.docker.internal:5432/appdb \
     -e DATASOURCE_USER=appuser \
     -e DATASOURCE_PASSWORD=apppass \
     -e JWT_SECRET=una-clave-larga-solo-para-produccion \
     mi-spring-app:local
   docker logs -f mi-app-prod
   ```
