---
name: microservice-code-review
description: Review Eureka registry changes for discovery compatibility, configuration safety, health exposure, and deployment regressions.
---

# Eureka registry review

Review the diff and report actionable findings by severity; do not rewrite code unless asked.

- Check registration/discovery URLs, instance identity, profile precedence, and compatibility with configured clients.
- Check Config Server optionality and behavior when configuration is unavailable.
- Check health/management endpoint exposure and externalized environment values.
- Ensure no credentials, local settings, or business-service assumptions are introduced.
- Check relevant tests and state whether behavior was verified against a live registry.
