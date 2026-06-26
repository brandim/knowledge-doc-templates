# Bootstrap Prompt — Render Knowledge Docs for a New Project

> Copy the prompt below and paste it into your AI coding tool after the templates
> have been copied to the correct locations in the target project.
>
> Assumption: the entire `knowledge-doc-templates/` directory is temporarily
> present in the target project root as a reference. `VARIABLES.md` inside it
> contains the authoritative placeholder definitions.

---

## Full Version

```text
You are bootstrapping the knowledge documentation for this project.

## Context
The template package has been copied to this project at:
- `./knowledge-doc-templates/VARIABLES.md` — placeholder reference (do not copy to target docs)
- `./AGENTS.md` — template
- `./CLAUDE.md` — template
- `./docs/*.md` — templates
- `./docs/adr/README.md` — template

## Task
Render all templates by replacing every `{{PLACEHOLDER}}` with real values extracted from this project's source code. Do NOT invent values.

## Step 1 — Read reference
Read `knowledge-doc-templates/VARIABLES.md` to understand all placeholders, their sources, and extraction methods.

## Step 2 — Extract variables
Scan the codebase and extract:
- `pom.xml` / `build.gradle` → PROJECT_NAME, PROJECT_DISPLAY_NAME, JAVA_VERSION, FRAMEWORK, ORM, MODULES
- `src/main/resources/application*.yml` → SERVICE_PORT, ACTIVE_PROFILE, DB_NAME, DB_HOST_ENV, AUTH_SCHEME, EXTERNAL_SERVICES, ENV_VARS
- `**/*Application.java` → ENTRY_POINT_CLASS, ENTRY_POINT_MODULE, BASE_PACKAGE
- `**/controller/*.java` → CONTROLLERS, API_BASE_PATH
- `**/service/*.java` → SERVICE_INTERFACES, SERVICE_IMPLS
- `**/entity/*.java` → ENTITIES, PROTECTED_TABLES
- `**/enums/*.java` → PROTECTED_ENUMS, ENUM_VALUES
- `**/security/*.java` → AUTH_SCHEME, SECURITY_CLASSES
- `**/mapper/*.java` / `**/mapstruct/*.java` → MYBATIS_MAPPERS, MAPSTRUCT
- `README.md` (if exists) → PROJECT_DESC
- `db/init.sql` or `docs/sql/init.sql` → DDL_PATH, DB_CHARSET

## Step 3 — Render templates
Replace placeholders in these files:
1. `./AGENTS.md`
2. `./CLAUDE.md` (copy verbatim if no changes needed)
3. `./docs/README.md`
4. `./docs/code-conventions.md`
5. `./docs/restricted-zone.md`
6. `./docs/ci-gate-rules.md`
7. `./docs/spec-template.md`
8. `./docs/adr/README.md`
9. `./docs/environment-variables.md`
10. `./docs/api-reference.md`
11. `./docs/database-schema.md`

For any value that cannot be confidently extracted, leave the placeholder as `TODO: confirm with user` and list it in the final report.

## Step 4 — Restricted Zone draft
Populate `./docs/restricted-zone.md` with:
- Protected Tables (from entity scan)
- Protected Columns (PKs, FKs, soft-delete flags, audit fields, status fields)
- Protected Enums (from enum classes)
Mark business rationale and data-integrity rules as `TODO` if not obvious.

## Step 5 — Seed ADRs
If identifiable architectural decisions exist (ORM choice, auth scheme, module split, framework version), write them as `docs/adr/YYYYMMDD-<kebab-case-description>.md` (e.g. `20260625-use-mybatis-plus-as-orm.md`), and update `docs/adr/README.md`. Use date prefix instead of sequential numbers to avoid filename collisions in parallel development.

## Step 6 — Report
Output a Markdown table:
| File | Placeholders Resolved | TODOs Left |
And a summary of all `TODO: confirm with user` items.

## Rules
- All output files must be English-only.
- Source files must remain strictly ASCII.
- Use relative links between docs.
- Do NOT delete existing project files.
- Do NOT modify `knowledge-doc-templates/` — it is reference only.
```

---

## Compact Version (when `VARIABLES.md` is not available)

```text
You are bootstrapping knowledge docs for this project. Templates are already placed at:
- ./AGENTS.md, ./CLAUDE.md
- ./docs/*.md
- ./docs/adr/README.md

Scan the codebase, replace all {{PLACEHOLDER}} values with real extracted values. For anything you cannot confidently determine, leave "TODO: confirm with user". Focus on: project name, port, profile, tech stack, modules, controllers, services, entities, enums, DB schema, env vars, endpoints. Generate environment-variables.md and api-reference.md from application*.yml and controller source. Output a report of resolved placeholders and remaining TODOs.
```

---

## Post-Render Verification

After the AI finishes, run these checks in the target project:

```bash
# 1. Zero placeholder residue
grep -r '{{' --include="*.md" . | grep -v 'knowledge-doc-templates'

# 2. All internal relative links are valid
# (manual spot-check or use a Markdown link checker)

# 3. No CJK / full-width punctuation in generated docs
find . -type d \( -name target -o -name .idea -o -name .git \) -prune -o \
  -type f -name '*.md' -print | xargs perl -CSD -ne \
  'print "$ARGV:$.: $_" if /[\x{3000}-\x{303F}\x{3040}-\x{30FF}\x{4E00}-\x{9FFF}\x{FF00}-\x{FFEF}]/'
```
