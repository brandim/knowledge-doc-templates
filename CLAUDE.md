# Claude Code Instructions

The authoritative development guide for this project is **[AGENTS.md](./AGENTS.md)**.

Read `AGENTS.md` in full at the start of every session before taking any action.

When a task involves database changes, API contract changes, or touches any Restricted Zone entry, also read:
- [docs/restricted-zone.md](docs/restricted-zone.md) — RED LINES that must not be violated
- [docs/ci-gate-rules.md](docs/ci-gate-rules.md) — Risk grading and approval rules

## Claude Code-specific notes

- Follow the five-phase protocol in `AGENTS.md` (Plan -> Design -> Implement -> Verify -> Result).
- Phases 1 and 2 each require **explicit user confirmation** before proceeding.
- Use parallel tool calls where inputs are independent (e.g. reading multiple files simultaneously).
- All code, comments, and messages must be in **English only** (enforced in Phase 4 via grep).
- The English-only rule applies to the **entire repository**: source files, Markdown documentation, commit messages, and SQL scripts. See `AGENTS.md` -> Code Conventions -> Language for the full scope. When the user converses in Chinese, the agent still produces all written artifacts in English.
- For feature changes, fill the SPEC template at [docs/spec-template.md](docs/spec-template.md) before Phase 2 and save completed SPECs to `docs/specs/`.
- Architecture decisions are logged at [docs/adr/](docs/adr/).
- The full documentation index is at [docs/README.md](docs/README.md).

<!--
  TEMPLATE NOTES
  ==============
  This file is nearly universal — it contains NO project-specific placeholders.
  Copy it verbatim into the new project root. No changes needed unless the
  project uses a non-standard docs layout.
-->
