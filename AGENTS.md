# {{PROJECT_DISPLAY_NAME}} — AI Development Guide

<!--
  TEMPLATE NOTES
  ==============
  This is a TEMPLATE. Every {{PLACEHOLDER}} must be resolved before use.
  See knowledge-doc-templates/VARIABLES.md for the full variable list.
  Sections marked "TODO: project-specific" require manual input.
-->

## Current State

> Read this section first at the start of every session. It reflects the live state of the codebase.

| Item | Value |
|------|-------|
| Service port | {{SERVICE_PORT}} |
| Active Spring profile | `{{ACTIVE_PROFILE}}` |
| DB | {{DB_ENGINE}} · schema `{{DB_NAME}}` · host via `{{DB_HOST_ENV}}` env |
| Object storage | {{OBJECT_STORAGE}} · bucket via `{{OBJECT_STORAGE_BUCKET_ENV}}` env |
| Cache | {{CACHE_TECH}} |
| Auth | {{AUTH_SCHEME}} |
| External services | {{EXTERNAL_SERVICES}} |
| Swagger UI | {{SWAGGER_UI_URL}} |

### Source file map

<!-- TODO: project-specific — fill each row by scanning the actual codebase.
     See VARIABLES.md "Source File Map" section for extraction commands. -->

| Layer | Key files |
|-------|-----------|
| Entry point | `{{WEB_MODULE}}/.../{{ENTRY_POINT_CLASS}}.java` |
| Config YAML | `{{WEB_MODULE}}/src/main/resources/application.yml` · `application-{{ACTIVE_PROFILE}}.yml` |
| Security | {{SECURITY_CLASSES}} |
| Controllers | {{CONTROLLERS}} |
| Service interfaces | {{SERVICE_INTERFACES}} |
| Service impl | {{SERVICE_IMPLS}} |
| Entities | {{ENTITIES}} |
| DTOs | {{DTOS}} |
| VOs | {{VOS}} |
| MapStruct | {{MAPSTRUCT}} |
| MyBatis mappers | {{MYBATIS_MAPPERS}} |
| SQL XML | {{SQL_XML}} |
| Config props | {{CONFIG_PROPS}} |
| Infrastructure | {{INFRA_SERVICES}} |
| Common | {{COMMON_CLASSES}} |
| DB full DDL | `{{DDL_PATH}}` |
| DB migrations | `db/` — see naming convention below |

### Known stubs / TODOs

<!-- TODO: project-specific — run: grep -rn "TODO\|FIXME\|stub" --include="*.java" -->
{{KNOWN_STUBS}}

---

## Project Overview

{{PROJECT_DESC}}

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Java {{JAVA_VERSION}} |
| Framework | {{FRAMEWORK}} |
| ORM | {{ORM}} |
| Object mapping | {{OBJECT_MAPPER}} |
| Database | {{DB_ENGINE}} |
| Cache | {{CACHE_TECH}} |
| Object storage | {{OBJECT_STORAGE}} |
| Security | {{SECURITY_STACK}} |
| API docs | {{API_DOCS}} |
| Monitoring | {{MONITORING}} |
| Build | {{BUILD_TOOL}} |
| Boilerplate | {{BOILERPLATE}} |

---

## Module Structure

```
{{PROJECT_NAME}}/
{{MODULE_TREE}}
```

<!-- TODO: project-specific — write a one-liner per module describing its responsibility. -->
{{MODULE_DESCRIPTIONS}}

---

## Code Conventions

> **Full document**: [docs/code-conventions.md](docs/code-conventions.md)
>
> Quick reference: {{CONVENTIONS_QUICKREF}}
>
> **Any code change must follow these conventions.**

---

## Restricted Zone Registry (RED LINES)

> **Full document**: [docs/restricted-zone.md](docs/restricted-zone.md)
>
> **Any change touching a Restricted Zone entry requires L2 approval (see CI Gate Rules).**

---

## CI Gate Rules

> **Full document**: [docs/ci-gate-rules.md](docs/ci-gate-rules.md)
>
> **Every change must pass L1 grading; HIGH-risk changes require L2 approval; every AI commit must include L3 traceability metadata.**

---

## Database Migration Convention

**Full DDL**: always keep `{{DDL_PATH}}` up to date with the complete current schema after any schema change.

**Incremental scripts**: one file per change, placed under `db/`, named:

```
db/V<yyyyMMdd>_<seq>__<description>.sql
```

Examples:
```
db/V20260101_01__init_schema.sql
db/V20260102_01__add_user_table.sql
```

Rules:
- `yyyyMMdd` = date the script is written.
- `seq` = two-digit counter for multiple scripts on the same day (`01`, `02`, ...).
- `description` uses lowercase underscores, brief but descriptive.
- Scripts must be idempotent where possible (`IF NOT EXISTS`, `IF EXISTS`).
- Never modify a committed incremental script; always add a new one.

---

## API Reference

> **Moved to [docs/api-reference.md](docs/api-reference.md)** — maintained separately because it changes frequently.
>
> Quick reference: Port {{SERVICE_PORT}}, Base path `{{API_BASE_PATH}}`, `{{ACTIVE_PROFILE}}` profile = no JWT required.

---

## Environment Variables

> **Full document**: [docs/environment-variables.md](docs/environment-variables.md)

---

## Database Schema

> **Moved to [docs/database-schema.md](docs/database-schema.md)** — maintained separately because it changes with every migration.
>
> Quick reference: {{DB_ENGINE}}, charset `{{DB_CHARSET}}`, full DDL at `{{DDL_PATH}}`.

---

## AI Execution Protocol

Every non-trivial task **must** follow this five-phase loop in order. No phase may be skipped. Each phase has explicit entry criteria, deliverables, and a gate condition that must be met before proceeding.

### Phase 1 — Plan

**Trigger**: any task touching more than one file, introducing new behaviour, or with ambiguous scope.

**Activities**
- Read all relevant files using the source file map above.
- **Apply L1 Risk Auto-Grading** (see CI Gate Rules): classify the change as LOW / MEDIUM / HIGH based on what it touches. If HIGH, proceed to L2 Restricted Zone check before continuing.
- State the approach in plain text: what changes, what does not, and why.
- If multiple approaches exist, choose one and justify briefly.
- Flag unknowns or risks (e.g. schema migration on a live table, breaking API change).
- If the change touches any Restricted Zone entry, present the L2 approval request and **halt until explicit user approval** is given.

**Deliverable**: written plan including risk grade + (if HIGH) L2 approval status, before any code is produced.

**Gate**: present the plan and **wait for explicit user confirmation** ("continue" / "ok" / "proceed") before advancing to Phase 2. Do not write any code until confirmed.

---

### Phase 2 — Design

**Trigger**: always, immediately after Phase 1 is confirmed.

**Activities**
- Define data contracts: new/changed fields in DTO / VO / entity / SQL schema.
- Define API contracts: HTTP method / path / request body / response body / status codes / auth.
- Define status-machine impact: allowed statuses / transitions.
- Identify reuse opportunities: existing common classes, mappers, SQL fragments.
- List every file to create or modify with a one-line description.

**Deliverable**: file-change manifest and contract definitions in the response.

**Gate**: present the design and **wait for explicit user confirmation** before advancing to Phase 3. Do not write implementation code until confirmed.

---

### Phase 3 — Implement

**Trigger**: always, after Phase 2 is confirmed.

Apply changes in dependency order:
1. SQL schema — update `{{DDL_PATH}}` (full DDL) **and** add `db/V<yyyyMMdd>_<seq>__<desc>.sql` (incremental)
2. Entity
3. DTO / VO
4. MapStruct interface (or equivalent object mapper)
5. MyBatis XML (or equivalent ORM mapping)
6. Service interface -> impl
7. Controller

Follow all conventions in the **Code Conventions** section. Keep each change minimal.

**Deliverable**: all files in the Phase 2 manifest created/modified, matching the agreed contracts exactly.

---

### Phase 4 — Verify

**Trigger**: always, immediately after Phase 3.

Run each check and record the actual result:

```bash
# 1. Build
mvn clean package -DskipTests
# expected: BUILD SUCCESS

# 2a. Source files: strictly ASCII (no non-ASCII at all)
grep -rn '[^\x00-\x7F]' \
  --include="*.java" --include="*.xml" --include="*.yml" --include="*.yaml" \
  --include="*.sql" --include="*.sh" --include="*.properties" \
  --exclude-dir=target --exclude-dir=.idea --exclude-dir=.git --exclude-dir=logs .
# expected: zero hits

# 2b. Markdown docs: only CJK characters and full-width punctuation are forbidden
find . -type d \( -name target -o -name .idea -o -name .git -o -name logs -o -name node_modules \) -prune -o \
  -type f -name '*.md' -print | xargs perl -CSD -ne 'print "$ARGV:$.: $_" if /[\x{3000}-\x{303F}\x{3040}-\x{30FF}\x{4E00}-\x{9FFF}\x{FF00}-\x{FFEF}]/'
# expected: zero hits

# 3. Start and confirm new endpoints appear
java -jar {{WEB_MODULE}}/target/{{JAR_NAME}}.jar --spring.profiles.active={{ACTIVE_PROFILE}} &
curl -s http://localhost:{{SERVICE_PORT}}/v3/api-docs | grep -o '"[A-Z]*","{{API_BASE_PATH}}[^"]*"' | sort

# 4. Smoke-test each new endpoint (even a 4xx confirms routing is correct)

# 5. Regression: confirm existing endpoints still respond
curl -s -o /dev/null -w "%{http_code}" http://localhost:{{SERVICE_PORT}}{{API_BASE_PATH}}<existing-endpoint>

# 6. Kill the process after verification
pkill -f "{{WEB_MODULE}}.*jar"
```

**Deliverable**: verification report listing each check, command used, and actual outcome.

**Gate**: BUILD SUCCESS + zero non-ASCII + all new endpoints registered + no regression + process killed.

---

### Phase 5 — Result

**Trigger**: always, as the final response after Phase 4 passes.

**Deliverable**: structured result block:

```
## Result

| Phase | Status | Notes |
|-------|--------|-------|
| Plan      | PASS | ... |
| Design    | PASS | ... |
| Implement | PASS | ... |
| Verify    | PASS | build OK · endpoints registered · no regression |
| Result    | DONE | ... |

### Risk & Traceability
- Risk Grade: LOW / MEDIUM / HIGH
- Approval: auto / user-confirmed / restricted-zone-approved
- Spec: SPEC-<date>-<seq>

### Files changed
- `path/to/file` — one-line description
...

### Known limitations / TODOs
- ...

### Swagger UI
{{SWAGGER_UI_URL}}
```

If Phase 4 did not pass, do **not** report success. Describe what failed and what must be fixed.

---

## Build & Run

```bash
# Build (skip tests)
mvn clean package -DskipTests

# Run locally ({{ACTIVE_PROFILE}} profile)
java -jar {{WEB_MODULE}}/target/{{JAR_NAME}}.jar --spring.profiles.active={{ACTIVE_PROFILE}}

# Production (after extracting the assembly ZIP)
./bin/command.sh start prod
./bin/command.sh stop
./bin/command.sh status
```

Spring profiles: `dev` (local default) · `test` · `prod`
