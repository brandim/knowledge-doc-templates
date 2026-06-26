# Environment Variables

All variables are injected through Spring Boot externalized configuration. `{{ACTIVE_PROFILE}}` profile uses the defaults below; `prod` profile must override sensitive values via environment variables or a secret store.

| Variable | Default | Required | Sensitive | Profile | Description |
|----------|---------|----------|-----------|---------|-------------|
{{ENV_VARS_TABLE}}

## Notes

{{ENV_VARS_NOTES}}

<!--
  TEMPLATE NOTES
  ==============
  Placeholders: {{ACTIVE_PROFILE}}, {{ENV_VARS_TABLE}}, {{ENV_VARS_NOTES}}

  How to auto-generate ENV_VARS_TABLE:
  1. Extract all ${VAR:default} patterns from application*.yml:
     grep -oE '\$\{[A-Z_]+:[^}]*\}' src/main/resources/application*.yml
  2. For each variable, determine:
     - Default: the value after ':' inside ${}
     - Required: Yes if no default or default is empty
     - Sensitive: Yes if name contains PASSWORD, SECRET, TOKEN, KEY
     - Profile: which profiles use it (check application-{profile}.yml)
     - Description: infer from variable name + context

  ENV_VARS_NOTES: document profile-specific behaviors, e.g.:
  - Which vars are unused until a feature is enabled
  - Which vars are only validated in non-dev profiles
  - Which vars should be empty when auth is disabled
-->
