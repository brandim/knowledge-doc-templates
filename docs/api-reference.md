# API Reference

> This document is the authoritative API reference for the {{PROJECT_DISPLAY_NAME}}.
> Keep it in sync whenever endpoints are added, removed, or changed.

Port: **{{SERVICE_PORT}}** · Base path: `{{API_BASE_PATH}}`

## Auth

{{AUTH_DETAILS}}

<!--
  TODO: project-specific — fill in auth details. Common patterns:
  - dev profile: all endpoints open, no JWT required
  - other profiles: Bearer JWT required
  - role-based access (e.g. ADMIN for delete)
  - public paths (actuator, swagger, api-docs)
-->

Public paths: {{PUBLIC_PATHS}}

## Endpoints

<!-- TODO: project-specific — generate endpoint tables by scanning controllers.
     For each controller, extract @RequestMapping / @GetMapping / @PostMapping etc.
     Command: grep -rn "@.*Mapping" **/controller/

     Group by controller. Each table:
     | Method | Path | Description | Auth |
-->

{{API_ENDPOINT_TABLES}}

## Public Endpoints

| Path | Description |
|------|-------------|
| `/swagger-ui.html` | Swagger UI |
| `/v3/api-docs` | OpenAPI JSON |
| `/actuator/health` | Health check |
| `/actuator/prometheus` | Prometheus metrics |

<!--
  TEMPLATE NOTES
  ==============
  Placeholders: {{PROJECT_DISPLAY_NAME}}, {{SERVICE_PORT}}, {{API_BASE_PATH}},
                 {{AUTH_DETAILS}}, {{PUBLIC_PATHS}}, {{API_ENDPOINT_TABLES}}

  The "Public Endpoints" table at the bottom is universal for Spring Boot
  projects with Actuator + Springdoc. Keep it as-is unless your project
  uses different monitoring/docs tools.
-->
