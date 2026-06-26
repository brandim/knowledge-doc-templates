# {{PROJECT_DISPLAY_NAME}} — Documentation Index

This directory contains the AI development knowledge base and technical reference documents for the {{PROJECT_DISPLAY_NAME}} project.

## Reading Order

1. **[AGENTS.md](../AGENTS.md)** — Start here. The authoritative AI development guide and execution protocol.
2. **[CLAUDE.md](../CLAUDE.md)** — Claude Code-specific loading instructions.

## Document Map

### Development Protocol

| Document | Purpose | Read When |
|----------|---------|-----------|
| [AGENTS.md](../AGENTS.md) | AI execution protocol, module structure, migration rules | Every session start |
| [CLAUDE.md](../CLAUDE.md) | Claude Code-specific instructions and conditional document loading | Every session start |
| [ci-gate-rules.md](ci-gate-rules.md) | L1 risk grading, L2 restricted-zone approval, L3 traceability | Planning any change |
| [spec-template.md](spec-template.md) | Feature change specification template | Before Phase 2 (Design) |

### Constraints and Standards

| Document | Purpose | Read When |
|----------|---------|-----------|
| [restricted-zone.md](restricted-zone.md) | RED LINES: tables, columns, enums, architecture and API contract constraints | Any DB/API/architecture change |
| [code-conventions.md](code-conventions.md) | Language rules, response format, ORM, DI, transaction patterns | Writing or reviewing code |

### Technical Reference

| Document | Purpose | Read When |
|----------|---------|-----------|
| [api-reference.md](api-reference.md) | REST endpoint summary | Integrating with the API |
| [database-schema.md](database-schema.md) | Table/column reference | Any schema change |
| [environment-variables.md](environment-variables.md) | Runtime configuration | Local setup, deployment, or env change |

### Architecture Decisions

| Document | Purpose |
|----------|---------|
| [adr/README.md](adr/README.md) | ADR index |
| [adr/YYYYMMDD-*.md](adr/) | Individual architecture decision records ({{ADR_COUNT}} total) |

## Conventions

- All documents are written in English.
- Source files must be strictly ASCII; Markdown allows common Latin typographic punctuation.
- Cross-document links use relative paths from the containing directory.
- When a document changes, update any other document that references it.

<!--
  TEMPLATE NOTES
  ==============
  Placeholders: {{PROJECT_DISPLAY_NAME}}, {{ADR_COUNT}}
  The document map structure is universal. Only the project name and ADR count
  need to be filled in.
-->
