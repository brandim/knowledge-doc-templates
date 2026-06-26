# Architecture Decision Records

This directory contains the ADR log for the {{PROJECT_DISPLAY_NAME}} project.

## Format

Each ADR follows the [Michael Nygard template](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions):

- **Filename**: `YYYYMMDD-<kebab-case-description>.md` (e.g. `20260625-use-redis-for-caching.md`)
- **Title**: `YYYYMMDD — short description`
- **Status**: Accepted / Deprecated / Superseded by `YYYYMMDD-*.md`
- **Context**: What is the issue that we are seeing that is motivating this decision?
- **Decision**: What is the change that we are proposing/making?
- **Consequences**: What becomes easier or harder because of this change?

## Index

<!-- TODO: project-specific — populate as ADRs are written.
     Each row: | [YYYYMMDD](YYYYMMDD-title.md) | short title | date | Accepted | -->

| ADR | Title | Date | Status |
|-----|-------|------|--------|
{{ADR_INDEX}}

<!--
  TEMPLATE NOTES
  ==============
  Placeholders: {{PROJECT_DISPLAY_NAME}}, {{ADR_INDEX}}
  For a brand-new project, the index table will be empty. As architectural
  decisions are made, add rows. The AI should seed initial ADRs from
  identifiable tech choices (ORM, auth scheme, module split).
-->
