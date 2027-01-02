# UM.tesoreria.aura-service

![Java](https://img.shields.io/badge/Java-25-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.0-green)
![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-2026.0.0-green)
![Maven](https://img.shields.io/badge/Maven-build-blue)
![Docker](https://img.shields.io/badge/Docker-runtime--only-blue)
![Kafka](https://img.shields.io/badge/Kafka-producer-black)
![OpenFeign](https://img.shields.io/badge/OpenFeign-HTTP%20client-brightgreen)
![Consul](https://img.shields.io/badge/Consul-service%20discovery-pink)
![Caffeine](https://img.shields.io/badge/Caffeine-cache-orange)
![Swagger UI](https://img.shields.io/badge/Swagger%20UI-openapi-85EA2D)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI/CD-blueviolet)
![SonarCloud](https://img.shields.io/badge/SonarCloud-quality%20gate-yellow)
![Spring Security](https://img.shields.io/badge/Spring%20Security-JWT-6DB33F?logo=springsecurity&logoColor=white)

**Versión:** 0.3.0

Servicio Spring Boot 4.2.0 (Java 25) del módulo Aura de Tesoreria UM.

## Características

- Registro en Consul con service discovery
- Comunicación entre servicios via OpenFeign
- Generación de checkout links contra la Aura GIRE API (módulo **checkout**)
- Polling programado de cobranzas de Aura y publicación de eventos de pago a Kafka (módulo **cobranza**)
- Productor Kafka (`AuraPaymentProcessedEvent`, topic `aura-payments-topic`)
- Creación automática del topic `aura-payments-topic` al arrancar (`KafkaTopicsConfiguration`, vía `NewTopic`/`KafkaAdmin`), con particiones y replication factor configurables
- Seguridad con JWT Bearer (JWKS, issuer y audiencia de tesoreria-core) y autorización por permisos efectivos (`@RequierePermiso`)
- Propagación de `Authorization` en OpenFeign; sin request HTTP (schedulers) emite JWT de servicio con client credentials
- Swagger UI deshabilitado por defecto (`APP_SWAGGER_ENABLED=true` para habilitarlo); ya no usa HTTP Basic
- Actuator (health con probes, info; `show-details: never`)
- Cache Caffeine
- Serialización JSON con la auto-configuración de Jackson 3 de Spring Boot 4.2; el servicio no define un `ObjectMapper` propio
- Imagen Docker runtime-only (JRE 25 Alpine); el JAR se compila fuera de Docker y se copia desde `target/`

## Endpoints

Todos los endpoints requieren `Authorization: Bearer <JWT>`; solo `/actuator/health`, `/actuator/health/**` y `/error` son públicos.

| Método | Ruta | Descripción | Permiso |
|--------|------|-------------|---------|
| GET | `/api/tesoreria/aura/hello/` | Hello World | JWT válido |
| POST | `/api/tesoreria/aura/checkout/generate` | Generar checkout link individual | `aura.checkout.generar` |
| POST | `/api/tesoreria/aura/checkout/generate-bulk` | Generar checkout links masivamente | `aura.checkout.generar` |

### Seguridad

- `JwtAuthenticationFilter` valida el JWT contra el JWKS de tesoreria-core (`app.security.jwk-set-uri`), emisor (`app.security.issuer`) y audiencia (`app.security.audiences`), y carga `roles`/`authorities` del token. Se puede deshabilitar con `app.security.enabled=false`.
- `PermisoInterceptor` evalúa `@RequierePermiso` más el permiso efectivo del usuario en tesoreria-core (`GET /permisoEfectivo/usuario/{userId}`, cache de 60 s). Los tokens con `ROLE_SERVICE` están permitidos por defecto (`permitirServicio=true`).
- `FeignAuthorizationConfig` reenvía el `Authorization` del request HTTP entrante; fuera de un request (schedulers/jobs) usa `ServiceTokenClient` para obtener un JWT de servicio (`POST /auth/service-token`, cache por audiencia).

## Arquitectura

Los módulos **checkout** y **cobranza** siguen el patrón de **Arquitectura Hexagonal** (Ports & Adapters):

| Capa | Responsabilidad |
|------|----------------|
| **Domain** | Modelos (`CheckoutLink`, `Cobranza`, `AuraConvenio`) y puertos (`GenerateCheckoutLinkUseCase`, `PollCobranzasUseCase`, `AuraCobranzasPort`) |
| **Application** | Servicios (`CheckoutService`, `CobranzasService`) e implementación de casos de uso (`GenerateCheckoutLinkUseCaseImpl`, `PollCobranzasUseCaseImpl`) |
| **Infrastructure - Web** | Controller REST, DTOs de entrada/salida y mapper |
| **Infrastructure - Client / Core** | Adapter hacia Aura GIRE API y tesoreria-core via OpenFeign, servicio de tokens OAuth2 |
| **Infrastructure - Scheduled / Messaging** | Driver adapter `AuraCobranzasScheduled` (crons de polling) y producer `AuraPaymentKafkaProducer` |

El módulo **cobranza** no expone endpoints: se dispara por scheduler (`APP_AURA_SCHEDULER_CRON`, cada 15 min para el día en curso; `APP_AURA_SCHEDULER_CRON_NIGHTLY`, 02:00 para el día anterior), consulta los convenios activos en tesoreria-core, obtiene las cobranzas de la Aura GIRE API y publica cada pago como `AuraPaymentProcessedEvent` en Kafka (`APP_AURA_KAFKA_TOPIC`).

### Diagramas

Los diagramas Mermaid se encuentran en [`docs/`](docs/) y son validados automáticamente por el workflow `generate-docs.yml`:

| Diagrama | Archivo | Descripción |
|----------|---------|-------------|
| Arquitectura Hexagonal | [`hexagonal-architecture.mmd`](docs/hexagonal-architecture.mmd) | Capas y dependencias del módulo checkout |
| Secuencia de Checkout | [`checkout-sequence.mmd`](docs/checkout-sequence.mmd) | Flujo de generación de checkout link |
| Secuencia de Cobranzas | [`cobranza-sequence.mmd`](docs/cobranza-sequence.mmd) | Flujo de polling de cobranzas y publicación Kafka |
| Diagrama de Clases | [`class-diagram.mmd`](docs/class-diagram.mmd) | Modelos, puertos, adaptadores y DTOs |
| Contexto del Sistema | [`system-context.mmd`](docs/system-context.mmd) | Servicio Aura y sistemas externos |
| Seguridad JWT y Permisos | [`security-flow.mmd`](docs/security-flow.mmd) | Autenticación JWT, evaluación de permisos y token de servicio Feign |

## Configuración

Puerto por defecto: `8098` (variable `APP_PORT`).

Variables de entorno principales:

| Variable | Default | Descripción |
|----------|---------|-------------|
| `APP_PORT` | `8098` | Puerto del servicio |
| `APP_LOGGING` | `info` | Nivel de logging (`um.tesoreria.aura`, `web`, `springframework.cloud.config`) |
| `APP_SWAGGER_ENABLED` | `false` | Habilita `/v3/api-docs` y Swagger UI |
| `APP_SWAGGER_USERNAME` / `APP_SWAGGER_PASSWORD` | vacío | **Sin uso**: Swagger ya no usa HTTP Basic |
| `APP_SECURITY_ENABLED` (`app.security.enabled`) | `true` | Activa la cadena JWT y de permisos |
| `APP_SECURITY_JWK_SET_URI` (`app.security.jwk-set-uri`) | `http://tesoreria-core-service:8092/api/tesoreria/core/auth/jwks` | JWKS para validar JWT |
| `APP_SECURITY_ISSUER` (`app.security.issuer`) | `tesoreria-core` | Emisor esperado |
| `APP_SECURITY_AUDIENCES` (`app.security.audiences`) | `tesoreria,tesoreria-aura-service` | Audiencias aceptadas (separadas por coma) |
| `APP_CORE_BASE_URL` (`app.core.base-url`) | `http://tesoreria-core-service:8092/api/tesoreria/core` | Base de tesoreria-core para permisos y token de servicio |
| `APP_SERVICE_CLIENT_ID` / `APP_SERVICE_CLIENT_SECRET` | vacío | Credenciales client credentials para JWT de servicio |
| `APP_AURA_SCHEDULER_CRON` | `0 */15 * * * *` | Cron polling cobranzas online (día en curso) |
| `APP_AURA_SCHEDULER_CRON_NIGHTLY` | `0 0 2 * * *` | Cron polling cobranzas batch (día anterior) |
| `APP_AURA_KAFKA_TOPIC` | `aura-payments-topic` | Topic Kafka de eventos de pago |
| `APP_KAFKA_TOPIC_PARTITIONS` | `1` | Particiones del topic creado al arrancar |
| `APP_KAFKA_TOPIC_REPLICAS` | `1` | Replication factor del topic; `min.insync.replicas` se fija a `min(2, réplicas)` |
| `SPRING_KAFKA_BOOTSTRAP_SERVERS` | `kafka:9092` | Brokers Kafka (`spring.kafka.bootstrap-servers`) |

## CI/CD

| Workflow | Trigger | Descripción |
|----------|---------|-------------|
| `maven.yml` | push/PR a `main` | Build + SonarCloud + publicación del JAR como artefacto + imagen Docker |
| `deploy-develop.yml` | push/PR a `develop` | Deploy a entorno develop (JAR como artefacto + imagen Docker) |
| `deploy-staging.yml` | push/PR a `staging` | Deploy a entornos `staging` y `staging-new` (matriz; JAR como artefacto + imagen Docker) |
| `generate-docs.yml` | PRs + push a `main` | Documentación + GitHub Pages |
