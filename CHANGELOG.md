# Changelog

## [0.3.0] - 2027-01-02

### feat
- Autenticación JWT Bearer en `JwtAuthenticationFilter` (configurada por `SecurityConfiguration`): valida firma vía JWKS de tesoreria-core (`app.security.jwk-set-uri`), emisor (`app.security.issuer`) y audiencia (`app.security.audiences`); las únicas rutas públicas son `/actuator/health`, `/actuator/health/**` y `/error`, el resto responde `401 Unauthorized` con JSON cuando falta o es inválido el token
- Autorización por permisos efectivos: `@RequierePermiso("aura.checkout.generar")` en `CheckoutController`, resuelto por `PermisoInterceptor` y `PermisoEvaluator` (`GET /permisoEfectivo/usuario/{userId}` en tesoreria-core con cache de 60 s); los tokens con `ROLE_SERVICE` quedan habilitados por defecto (`permitirServicio = true`)
- Propagación de identidad en llamadas OpenFeign con `FeignAuthorizationConfig`: reenvía el header `Authorization` del request HTTP o, sin request (schedulers/jobs), obtiene un JWT de servicio con `ServiceTokenClient` (`POST /auth/service-token` con client credentials, cache por audiencia); destinos externos sin audiencia registrada no reciben token
- `PermissiveSecurityConfig` reemplaza la cadena de Spring Security por defecto (CSRF, HTTP Basic, form login y logout deshabilitados; la autenticación la resuelve el filtro JWT), con `UserDetailsService` vacío

### changed
- Eliminado `SwaggerSecurityConfig`: Swagger UI ya no usa HTTP Basic ni usuarios en memoria
- `bootstrap.yml`: logging configurable con `APP_LOGGING` (default `info` en lugar de `DEBUG`); `APP_SWAGGER_USERNAME`/`APP_SWAGGER_PASSWORD` quedan vacíos y sin uso; Actuator expone solo `health,info` con probes habilitados y `show-details: never`; springdoc (`/v3/api-docs`, Swagger UI) deshabilitado por defecto y habilitable con `APP_SWAGGER_ENABLED=true`
- `CheckoutController`: requiere permiso `aura.checkout.generar`
- Dependencia `org.springframework.security:spring-security-oauth2-jose` añadida para validar JWT
- Tests: `src/test/resources/application.yml` deshabilita `app.security.enabled` para el contexto de pruebas

### docs
- README, diagramas Mermaid y `generate-docs.yml` sincronizados con la versión 0.3.0; nuevo diagrama de flujo de autenticación/autorización y contexto del sistema actualizado con seguridad JWT, JWKS y token de servicio

## [0.2.3] - 2026-12-28

### ci
- `Dockerfile`: la imagen pasa a ser runtime-only (`eclipse-temurin:25-jre-alpine`); el JAR se compila una sola vez fuera de Docker (`mvn -B verify` en CI o `mvn -DskipTests package` en local) y se copia desde `target/um.tesoreria.aura-service.jar`
- `.dockerignore`: contexto mínimo para la imagen runtime (excluye fuentes, `.git`, `target/*` salvo el JAR y archivos de entorno)
- `maven.yml`, `deploy-develop.yml`, `deploy-staging.yml`: el job de verificación publica el JAR como artefacto (`actions/upload-artifact@v7`) y el job `build-image` lo descarga (`actions/download-artifact@v8`) antes de construir la imagen; en `maven.yml`, `build-image` ahora depende de `build-and-analyze`
- `generate-docs.yml`: `actions/upload-pages-artifact` actualizado de `v3` a `v5`

### docs
- README, `docs/system-context.mmd` y `generate-docs.yml` sincronizados con la versión 0.2.3; se actualiza la descripción de la imagen Docker a runtime-only

## [0.2.2] - 2026-12-13

### deps
- Spring Boot parent: 4.1.2 → 4.2.0
- Spring Cloud: 2025.1.4 → 2026.0.0
- springdoc-openapi-starter-webmvc-ui: 3.1.1 → 3.3.0
- jacoco-maven-plugin: 0.8.15 → 0.8.16

### changed
- Se eliminó `JacksonConfiguration`: ya no se define un `ObjectMapper` propio. El servicio usa el mapper auto-configurado por Spring Boot 4.2 (Jackson 3, `tools.jackson.databind`), y cualquier ajuste de serialización se hace ahora con propiedades `spring.jackson.*` en lugar de un `@Bean`
- `AuraCheckoutAdapter` y `AuraCobranzasAdapter`: el `ObjectMapper` inyectado pasa a `tools.jackson.databind.ObjectMapper` (Jackson 3). Las anotaciones de los DTOs siguen siendo `com.fasterxml.jackson.annotation.*`, que es el paquete de anotaciones de Jackson 3
- Importante para nuevo código: los tipos de Jackson 2 (`com.fasterxml.jackson.databind.*`) ya no son los que usa la autoconfiguración; las importaciones de databind deben ser `tools.jackson.databind.*`

### docs
- README, `docs/system-context.mmd` y `generate-docs.yml` sincronizados con la versión 0.2.2 y Spring Boot 4.2.0

## [0.2.1] - 2026-10-28

### fix
- `KafkaProducerConfig`: se eliminaron `KEY_SERIALIZER_CLASS_CONFIG` y `VALUE_SERIALIZER_CLASS_CONFIG` de las properties del `ProducerFactory`; los serializers se pasan como instancias a `DefaultKafkaProducerFactory` (`StringSerializer` y `JacksonJsonSerializer` sin type info), evitando la doble configuración de serializers
- `bootstrap.yml`: `spring.kafka.bootstrap-servers` se puede sobreescribir con la variable `SPRING_KAFKA_BOOTSTRAP_SERVERS` (default `kafka:9092`)

### changed
- `bootstrap.yml`: `spring.kafka.admin.fail-fast: true` y `modify-topic-configs: true`, de modo que el arranque falla si no puede administrar el topic y se aplican sus configuraciones (`min.insync.replicas`) también sobre un topic existente

### test
- `AuraApplicationTests`: el exclude de auto-configuración apunta a `org.springframework.boot.kafka.autoconfigure.KafkaAutoConfiguration` (paquete de Boot 4); el nombre anterior se ignoraba en silencio. Se quitó la propiedad inexistente `spring.kafka.enabled`

### docs
- README y `generate-docs.yml` sincronizados con la versión 0.2.1; se documenta `SPRING_KAFKA_BOOTSTRAP_SERVERS`

## [0.2.0] - 2026-10-27

### feat
- `KafkaTopicsConfiguration` declara `aura-payments-topic` como bean `NewTopic`; Spring Boot lo crea al arrancar mediante el `KafkaAdmin` auto-configurado (el servicio es dueño del topic porque solo lo produce)
- Particiones y replication factor del topic son configurables por entorno y `min.insync.replicas` se ajusta a `min(2, réplicas)`, de modo que un broker único sigue siendo válido

### changed
- `bootstrap.yml`: nuevas variables `APP_KAFKA_TOPIC_PARTITIONS` y `APP_KAFKA_TOPIC_REPLICAS` (default `1`) bajo `app.kafka.topics`

### test
- `KafkaTopicsConfigurationTest` verifica nombre, particiones, replication factor y `min.insync.replicas` con 1 y 3 réplicas

### docs
- README y `generate-docs.yml` sincronizados con la versión 0.2.0; README documenta la creación automática del topic y las nuevas variables de entorno

## [0.1.4] - 2026-10-23

### feat
- `KafkaProducerConfig` define explícitamente `ProducerFactory` y `KafkaTemplate` de `aura-payments-topic` con `StringSerializer` para la clave y `JacksonJsonSerializer` sin type info para el valor; `KafkaProducerConfigTest` verifica que el evento se serializa como JSON sin cabecera `__TypeId__`

### changed
- `aura-payments-topic` deja de emitir `__TypeId__`: el contrato es el JSON del evento. Se eliminaron los serializers de `spring.kafka.producer` del `bootstrap.yml` (los define la configuración explícita) y el `KafkaTestConfig` mock de tests, que ya no era necesario
- `bootstrap.yml`: Consul discovery con `query-passing: true` para resolver solo instancias con los checks en passing (Feign/LoadBalancer)

### deps
- Spring Boot parent: 4.1.1 → 4.1.2
- Spring Cloud: 2025.1.3 → 2025.1.4
- springdoc-openapi-starter-webmvc-ui: 3.0.3 → 3.1.1
- jacoco-maven-plugin: 0.8.13 → 0.8.15

### docs
- `generate-docs.yml`: la versión y la versión de Spring Boot mostradas en la página de GitHub Pages generada se sincronizan con el servicio (0.1.3 → 0.1.4, Spring Boot 4.1.1 → 4.1.2)

## [0.1.3] - 2026-10-21

### fix
- `bootstrap.yml`: el health check de Consul ahora consulta `/actuator/health/readiness` (`health-check-path`) y poda la instancia tras 5 minutos en estado crítico (`health-check-critical-timeout: 5m`)

### docs
- `generate-docs.yml`: la versión mostrada en la página de GitHub Pages generada se sincroniza con la del servicio (`0.1.2` → `0.1.3`)

## [0.1.2] - 2026-10-18

### ci
- `deploy-staging.yml`: el job `deploy` usa una matriz de entornos (`staging`, `staging-new`) con `fail-fast: false`; cada ejecución corre en el runner self-hosted del entorno (`[self-hosted, linux, <entorno>]`) y el nombre del job lo refleja (`Deploy staging service (<entorno>)`)

### fix
- `generate-docs.yml`: corregido el nombre del proyecto en la wiki generada ("UM.tesoreria.core-service" → "UM.tesoreria.aura-service")

### docs
- `generate-docs.yml`: la versión mostrada en la página de GitHub Pages generada se sincroniza con la del servicio (`0.1.0` → `0.1.2`)

## [0.1.1] - 2026-09-06

### deps
- Dependencia Kafka migrada de `org.springframework.kafka:spring-kafka` a `org.springframework.boot:spring-boot-starter-kafka` (4.1.1), según la convención de starters de Spring Boot 4; `spring-kafka` se sigue resolviendo de forma transitiva vía `spring-boot-kafka`

## [0.1.0] - 2026-09-06

### feat
- Nuevo módulo **cobranza** con arquitectura hexagonal: polling automático de cobranzas (pagos) de Aura
- `AuraCobranzasScheduled`: polling online cada 15 minutos del día en curso (`0 */15 * * * *`) y nightly a las 02:00 del día anterior para canales batch (`0 0 2 * * *`)
- `PollCobranzasUseCaseImpl`: obtiene convenios activos de tesoreria-core, consulta cobranzas por convenio en la Aura GIRE API y publica los pagos
- Adapter `AuraCoreConvenioAdapter` via OpenFeign contra `tesoreria-core-service` (`GET /api/tesoreria/core/aura/convenio/active`)
- Adapter `AuraCobranzasAdapter` via OpenFeign (`GET /aura-api/v0/cobranzas`) reutilizando el token OAuth2 de `AuraTokenService`
- `AuraPaymentKafkaProducer`: publica `AuraPaymentProcessedEvent` en Kafka con clave `cpe_debtId` (topic default `aura-payments-topic`)
- Nuevas variables de entorno en `bootstrap.yml`: `APP_AURA_SCHEDULER_CRON`, `APP_AURA_SCHEDULER_CRON_NIGHTLY`, `APP_AURA_KAFKA_TOPIC`

### deps
- Spring Boot parent: 4.1.0 → 4.1.1
- Spring Cloud: 2025.1.2 → 2025.1.3

### ci
- `generate-docs.yml`: los SVG generados se copian a `docs/` y se genera `index.html` para GitHub Pages

### test
- `KafkaTestConfig` con `KafkaTemplate` mockeado para el contexto de pruebas

## [0.0.2] - 2026-08-22

### fix
- Corregido nombre de paso en `deploy-develop.yml` y `deploy-staging.yml`: "Deploy tesoreria core service" → "Deploy tesoreria aura service"

### docs
- Añadidos badges de tecnología en README (Java, Spring Boot, Maven, Docker, Kafka, Consul, GitHub Actions, SonarCloud)

## [0.0.1] - 2026-08-22

### feat
- Inicialización del servicio Spring Boot 4.1.0 con Java 25, Consul discovery, Kafka, OpenFeign, actuator y cache Caffeine
- Endpoint `GET /api/tesoreria/aura/hello/` (`HelloTestController`)
- Seguridad Swagger UI con HTTP Basic via `SwaggerSecurityConfig`
- Workflow `deploy-develop.yml`: verify, build Docker y deploy self-hosted en rama `develop`
- Workflow `deploy-staging.yml`: verify, build Docker y deploy self-hosted en rama `staging`
- Workflow `maven.yml`: build + SonarCloud + imagen Docker en rama `main`
- Workflow `generate-docs.yml`: validación Mermaid, generación de wiki y deploy a GitHub Pages
- `Dockerfile` multi-stage con `maven:3-eclipse-temurin-25-alpine` (build) y `eclipse-temurin:25-jre-alpine` (runtime), usuario no privilegiado
