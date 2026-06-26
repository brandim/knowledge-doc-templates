# SPEC Template — Feature Change Specification

> This template MUST be filled before Phase 2 (Design) of the AI Execution Protocol.
> Every field is mandatory unless marked optional. "Boundary" is more important than "Description".
>
> Save completed SPECs as `docs/specs/SPEC-<yyyy-MM-dd>-<seq>.md`.

---

## SPEC-<yyyy-MM-dd>-<seq>

### 1. Feature Description (What It Does)
- One-paragraph plain-language summary of the change
- User-facing behavior change (if any)
- Internal behavior change (if any)

### 2. Boundary Conditions (What It Does NOT Do) — CRITICAL
- Explicitly list what is OUT OF SCOPE
- What existing behaviors must NOT change
- What edge cases are deliberately excluded
- What dependencies are assumed stable and not modified

Template:
```
- Does NOT modify [existing behavior/API/table]
- Does NOT add [feature X that seems related but is out of scope]
- Assumes [dependency Y] remains stable / at version Z
- Excludes edge case: [description]
```

### 3. Interface / Data Model Changes

#### 3a. API Changes
| Method | Path | Request Body | Response Body | Status Codes | Auth |
|--------|------|-------------|--------------|--------------|------|

#### 3b. DTO / VO Changes
| Class | Field Added | Field Removed | Field Modified | Notes |
|-------|------------|--------------|----------------|-------|

#### 3c. Entity / Table Changes
| Table | Column Added | Column Removed | Column Modified | Migration Script |
|-------|-------------|----------------|-----------------|-----------------|

#### 3d. Enum Changes
| Enum | Values Added | Values Removed | Notes |
|------|-------------|----------------|-------|

### 4. Acceptance Criteria (When Is It Done)
- Each criterion must be testable with a single curl command or build check
- Must cover: happy path, error path, boundary condition

Template:
```
AC-1: [Given] when [Action], then [Expected Result]
AC-2: [Given invalid input] when [Action], then [Error Response]
AC-3: Build passes: mvn clean package -DskipTests -> BUILD SUCCESS
AC-4: ASCII check: zero non-ASCII in source files
AC-5: Regression: existing endpoints still respond 2xx
```

### 5. Impact Scope

#### 5a. Services / Modules Affected
| Module | Change Type | Risk |
|--------|-----------|------|
| {{COMMON_MODULE}} | none / added / modified | Low/Medium/High |
| {{CORE_MODULE}} | none / added / modified | Low/Medium/High |
| {{WEB_MODULE_NAME}} | none / added / modified | Low/Medium/High |

#### 5b. Tables Affected
| Table | Change Type | Existing Data Impact |
|-------|-----------|---------------------|
| | ALTER ADD / ALTER MODIFY / none | None / Backfill needed / Migration risk |

#### 5c. External Systems Affected
| System | Change Type | Contract Change |
|--------|-----------|----------------|
| {{EXTERNAL_SERVICES}} | no change / new endpoint / modified fields | Yes/No |

#### 5d. Restricted Zone Check
- [ ] Does this touch any table in [Restricted Zone — Protected Tables](restricted-zone.md#tables-that-must-not-be-dropped-or-renamed)? -> If YES: requires explicit approval
- [ ] Does this touch any column in [Restricted Zone — Protected Columns](restricted-zone.md#columns-that-must-not-be-removed-or-renamed)? -> If YES: requires explicit approval
- [ ] Does this modify any enum in [Restricted Zone — Protected Enums](restricted-zone.md#enums-that-must-not-have-values-removed)? -> If YES: requires explicit approval
- [ ] Does this violate any constraint in [Restricted Zone — Architecture / API / Data Integrity](restricted-zone.md)? -> If YES: HARD BLOCK

---

## Example

See `docs/specs/examples/` for a completed SPEC.

<!--
  TEMPLATE NOTES
  ==============
  Placeholders: {{COMMON_MODULE}}, {{CORE_MODULE}}, {{WEB_MODULE_NAME}},
                 {{EXTERNAL_SERVICES}}
  This template is nearly universal. Only the module names and external
  system names in the Impact Scope tables need to be replaced.
-->
