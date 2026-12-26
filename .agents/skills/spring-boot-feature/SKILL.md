---
name: spring-boot-feature
description: Implement or modify Eureka server behavior, discovery configuration, health exposure, or Config Server integration.
---

# Eureka feature workflow

1. Trace the behavior through the Eureka application class, `application.yml`, active profiles, and Config Server import.
2. Identify client-visible effects on registration, discovery URLs, instance identity, and health endpoints. Preserve the existing Eureka client contract.
3. Keep environment-specific values externalized and avoid adding business-service responsibilities to this repository.
4. Add focused Spring Boot/configuration tests for the changed behavior without depending on a live registry where possible.
5. Run targeted tests and `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`); report any external runtime not verified.
