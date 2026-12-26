# Ecomera Eureka Service Registry

## Project context

This Java 17 / Spring Boot 3.5.11 application enables the Spring Cloud Netflix Eureka Server. Its application configuration optionally imports from Config Server; Actuator, Web, Config client, and Eureka Server dependencies are present. The application class is under `src/main/java/com/ecomera/eureka`, configuration is `src/main/resources/application.yml`, and tests are under `src/test`. This repository hosts service discovery infrastructure; it does not contain business-service APIs or application persistence.

The server and Config Server integration are implemented/configured in code, but availability of either runtime service is not established by this repository.

## Engineering conventions

- Preserve Eureka server configuration and the service registration contract consumed by clients. Check port, default zone, self-registration/fetch behavior, and profile/import precedence before changing settings.
- Keep service discovery infrastructure separate from business logic. Avoid adding unrelated API, persistence, or dependencies.
- Keep credentials and environment-specific values externalized; do not commit secrets or workstation-specific configuration.
- Use constructor injection and existing Spring Boot conventions if application code is needed. Keep health/management endpoints intentional and appropriately exposed.

## Testing and workflow

- Tests use JUnit 5/Spring Boot test support. Add focused configuration/context tests for changed server or registration behavior.
- Inspect application configuration, profile behavior, and tests before editing. Do not rely on a live Eureka deployment for ordinary tests.
- Run relevant tests and `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`). Report actual results and any unavailable external dependency.
- Do not commit, push, merge, or deploy without explicit authorization.

## Definition of Done

- Discovery behavior meets acceptance criteria and preserves client registration compatibility.
- Relevant configuration and failure behavior are tested; actual verification results are reported.
- No secrets or unrelated changes are present, and the complete diff has been reviewed.
