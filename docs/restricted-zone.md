# Restricted Zone Registry (RED LINES)

> **Standard references**: {{RESTRICTED_ZONE_STANDARDS}}
> <!-- TODO: project-specific — list the industry standards relevant to your domain.
>      Example: SDMX Governance Framework (SIS-CC/OECD), DAMA-DMBOK2, ISO 27001:2022 Annex A.5 -->

## Tables That Must Not Be Dropped or Renamed

<!-- TODO: project-specific — scan entities to populate this table.
     For each business-critical table, explain WHY it is protected and which
     standard reference applies. -->

| Table | Reason | Standard Ref |
|-------|--------|-------------|
{{PROTECTED_TABLES}}

## Columns That Must Not Be Removed or Renamed

<!-- TODO: project-specific — identify business-critical columns per table.
     Always include: PKs, FK targets, soft-delete flags, audit timestamps,
     permanent identifiers, status/state columns. -->

| Table | Column | Reason | Standard Ref |
|-------|--------|--------|-------------|
{{PROTECTED_COLUMNS}}

<!-- Common columns that are ALWAYS protected (keep this row as-is):
| All tables | `id`, `create_time`, `update_time`, `create_by`, `update_by` | BaseEntity audit fields, system-managed | Audit trail |
-->

## Enums That Must Not Have Values Removed

<!-- TODO: project-specific — scan enum classes. For each enum stored in the DB,
     list all current values. Removing any value = data corruption risk. -->

| Enum | Values | Reason |
|------|--------|--------|
{{PROTECTED_ENUMS}}

## Architecture Constraints

<!-- TODO: project-specific — replace module names with your actual modules.
     The pattern below assumes a 3-module Maven layout (common/core/web). -->

- {{COMMON_MODULE}} MUST NOT depend on {{CORE_MODULE}} or {{WEB_MODULE_NAME}}
- {{CORE_MODULE}} MUST NOT depend on {{WEB_MODULE_NAME}} or Spring Security
- Controllers MUST NOT contain business logic (only parameter extraction, delegation, response wrapping)
- REQUIRES_NEW methods MUST NOT be in the same class as the caller (AOP self-invocation bypass)
- Migration scripts under `db/` MUST NOT be modified after commit; always add a new one
- New enum values (status machine, etc.) may be added only with explicit transition rule updates

## API Contract Constraints

- Response format: `R<T>` envelope `{ code, message, data }` — never change the envelope structure
- `{{API_BASE_PATH}}` prefix — never remove or change
{{API_CONTRACT_RULES}}
<!-- TODO: project-specific — add project-specific API contract rules here.
     Common examples: authoritative headers, idempotency rules, soft-delete enforcement. -->
- GET endpoints must be safe and idempotent — never mutate state (RFC 7231 Sec 4.2.1)
- DELETE must always be soft-delete (`SET deleted=1`), never physical

## Data Integrity Constraints (Industry Standard Derived)

<!-- TODO: project-specific — derive these from your domain's industry standards.
     These are NON-NEGOTIABLE constraints that protect data lineage, audit
     evidence, and regulatory compliance. Each must cite a standard reference. -->

{{DATA_INTEGRITY_RULES}}

<!--
  TEMPLATE NOTES
  ==============
  This is the most manual-input-heavy template. The AI can auto-extract:
    - PROTECTED_TABLES (from @TableName / entity scan)
    - PROTECTED_ENUMS + ENUM_VALUES (from enum classes)
    - Architecture constraints (from module dependency analysis)

  But these REQUIRE human/domain-expert input:
    - PROTECTED_TABLE_REASONS (business rationale + standard ref)
    - PROTECTED_COLUMNS (which columns are business-critical)
    - DATA_INTEGRITY_RULES (industry-standard-derived constraints)
    - RESTRICTED_ZONE_STANDARDS (which standards apply to this domain)
-->
