[中文](README.zh-CN.md) | **English**

# AI Coding Knowledge Documentation Template Package

> Reusable templates for bootstrapping an AI development knowledge base in any
> Spring Boot (or similar) backend project.

## What This Package Contains

| File | Target Location in New Project | Placeholders | Notes |
|------|-------------------------------|--------------|-------|
| `AGENTS.md` | `./AGENTS.md` (project root) | Many | Development guide read at every AI session — covers the five-phase protocol, tech stack, module structure, code conventions, and build commands |
| `CLAUDE.md` | `./CLAUDE.md` (project root) | None | Claude Code entry point — directs the AI to read AGENTS.md and lists key doc references |
| `docs/README.md` | `docs/README.md` | 2 | Documentation index — lists every file under docs/ with its purpose and suggested reading order |
| `docs/code-conventions.md` | `docs/code-conventions.md` | Several | Coding standards: unified response format, exception handling, Entity/DTO conventions, ORM rules, and transaction management |
| `docs/restricted-zone.md` | `docs/restricted-zone.md` | Many | Red-line registry: protected tables, columns, enums, architecture constraints, and API contracts — any change requires approval |
| `docs/ci-gate-rules.md` | `docs/ci-gate-rules.md` | 3 | Risk auto-grading (LOW/MEDIUM/HIGH) with approval workflows and AI commit traceability metadata format |
| `docs/spec-template.md` | `docs/spec-template.md` | 4 | Feature change specification template — covers boundary conditions, interface changes, impact scope, and acceptance criteria |
| `docs/adr/README.md` | `docs/adr/README.md` | 2 | Architecture Decision Record (ADR) index — aggregates all recorded technical decisions and their rationale |
| `docs/environment-variables.md` | `docs/environment-variables.md` | 3 | Environment variable reference: name, purpose, default value, and required flag — auto-generatable from application.yml |
| `docs/api-reference.md` | `docs/api-reference.md` | 6 | API reference: paths, methods, request/response examples — auto-generatable from Controller source |
| `docs/database-schema.md` | `docs/database-schema.md` | 5 | Database schema doc: tables, columns, indexes, and constraints — auto-generatable from DDL or Entity classes |
| `VARIABLES.md` | (reference only — do NOT copy to target project) | — | Placeholder reference manual: source, extraction method, and example for every variable — used only during bootstrap |

## How to Use

### Option A: AI-Driven Bootstrap (Recommended)

1. Copy this entire directory into the target project (or reference it from here).
2. Open the target project in your AI coding tool.
3. Send the AI the bootstrap prompt (see "Bootstrap Prompt" below).
4. The AI will scan the project, extract variables, render templates, and write
   the files to the correct locations.
5. Review the generated docs, fill in `TODO: project-specific` markers.

### Option B: Manual

1. Copy each template file to its target location (see table above).
2. Open `VARIABLES.md` and extract each variable from the target project.
3. Replace every `{{PLACEHOLDER}}` in the copied files.
4. Fill in `TODO: project-specific` markers.

## Bootstrap Prompt

See [bootstrap-prompt.md](bootstrap-prompt.md) for the full version (with compact fallback) and post-render verification scripts.

## Verification Checklist (post-generation)

- [ ] `grep -r '{{' .` returns zero hits (no placeholder residue)
- [ ] Every file path in AGENTS.md Source file map exists in the project
- [ ] restricted-zone.md table names match entity table names
- [ ] environment-variables.md covers all `${VAR}` in yml files
- [ ] api-reference.md endpoint count matches controller method count
- [ ] No dead links (all relative paths resolve)
- [ ] Source files pass ASCII check
- [ ] All `TODO: project-specific` markers are listed in the final report

## Using with Frontend Projects

The template skeleton (five-phase protocol, CI Gate, ADR, SPEC) is framework-agnostic.
Only tech-stack-specific sections need swapping.

### Overall Approach

1. Copy templates as you would for a backend project.
2. Replace Spring Boot–specific content (tech stack table, code conventions, restricted-zone entries) with frontend equivalents.
3. Run the same Bootstrap Prompt — the AI will extract variables from `package.json`, `vite.config.*`, `.env*`, etc.

### Files That Need Adaptation

| File | Backend Content | Frontend Replacement |
|------|----------------|---------------------|
| `AGENTS.md` | Java / Spring Boot tech stack table | Framework (React/Vue/Angular), build tool (Vite/Webpack), state management, UI library |
| `docs/code-conventions.md` | Entity/DTO/ORM/transaction rules | Component conventions, TypeScript strict settings, state management rules, styling approach |
| `docs/restricted-zone.md` | Protected tables, columns, enums | Protected routes, public component APIs, global store structure, `localStorage` keys |
| `docs/database-schema.md` | DB table/column reference | Delete, or repurpose as a data-model doc (Pinia/Zustand store schema) |
| `docs/api-reference.md` | Controller endpoint list | Backend API contract consumed by the frontend, or SDK/public methods exposed |
| `docs/environment-variables.md` | `application.yml` variables | `.env` file variables (`VITE_*`, `NEXT_PUBLIC_*`, etc.) |

### Frontend Variables to Add to `VARIABLES.md`

| Variable | Extraction Source |
|----------|------------------|
| `FRAMEWORK` | `package.json` → `react` / `vue` / `angular` |
| `BUILD_TOOL` | `vite` / `webpack` / `next.js` |
| `LANG` | `TypeScript` / `JavaScript` |
| `STATE_MANAGEMENT` | `pinia` / `zustand` / `redux` |
| `UI_LIBRARY` | `ant-design-vue` / `element-plus` / `shadcn-ui` |
| `PACKAGE_MANAGER` | `pnpm` / `npm` / `yarn` |
| `ROUTES` | `src/router/` route definitions |
| `STORES` | `src/stores/` or `src/store/` |
| `COMPONENTS` | `src/components/` public components |
| `ENV_VARS` | `.env*` files — all `VITE_*` / `NEXT_PUBLIC_*` variables |

## Template Design Principles

1. **Universal structure, project-specific content** — the skeleton (sections,
   tables, headings) is reusable; only the cell contents need filling.
2. **TODO markers over guessing** — when the AI cannot infer a value, it leaves
   `TODO: confirm with user` rather than fabricating.
3. **HTML comments for guidance** — each template has a `TEMPLATE NOTES` comment
   block at the bottom explaining what needs replacing and how.
4. **Variables.md as single source of truth** — every placeholder is documented
   with its source, extraction method, and example.
5. **Sections 1-8 of code-conventions are generic Spring Boot** — they apply to
   any Spring Boot project. Sections 9+ are domain-specific and may be deleted.
