---
name: integration-testing
description: Test Eureka server startup, registration/discovery configuration, health endpoints, or Config Server integration.
---

# Eureka integration testing

1. Follow the repository's JUnit 5/Spring Boot test setup and select the smallest test boundary that verifies the changed behavior.
2. Test server context, configuration values, or health endpoint behavior without requiring a live multi-service deployment unless that is the explicit test goal.
3. Use controlled configuration for Config Server-dependent tests and cover unavailable/optional import behavior where relevant.
4. Run targeted tests and `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`). Report what was not exercised.
