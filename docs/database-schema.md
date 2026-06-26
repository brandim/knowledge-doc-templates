# Database Schema

> This document is the authoritative schema reference for the {{PROJECT_DISPLAY_NAME}}.
> Keep it in sync with `{{DDL_PATH}}` whenever a migration is applied.
> The full DDL lives in `{{DDL_PATH}}`; this file is the human-readable summary.

Engine: {{DB_ENGINE}} · Charset: `{{DB_CHARSET}}`

<!-- TODO: project-specific — generate a table for each entity/table.
     For each table, list: column name, type, description.
     Source: scan entity classes or read the DDL script directly.

     Pattern for each table:

     ## Table: `table_name`

     | Column | Type | Description |
     |--------|------|-------------|
     | id | BIGINT UNSIGNED | Primary key, auto-increment |
     | ... | ... | ... |
     | create_time / update_time | DATETIME(3) | Audit timestamps |
     | create_by / update_by | VARCHAR(64) | Audit user |
     | deleted | TINYINT UNSIGNED | 0 = active, 1 = deleted |
-->

{{DATABASE_TABLES}}

<!--
  TEMPLATE NOTES
  ==============
  Placeholders: {{PROJECT_DISPLAY_NAME}}, {{DDL_PATH}}, {{DB_ENGINE}},
                 {{DB_CHARSET}}, {{DATABASE_TABLES}}

  How to auto-generate DATABASE_TABLES:
  1. Read the DDL script ({{DDL_PATH}}) or scan entity classes
  2. For each CREATE TABLE, extract column name + type + comment
  3. Format as a Markdown table with a ## heading per table
  4. Always include the BaseEntity audit columns row at the end of each table
     (create_time, update_time, create_by, update_by, deleted) — these are
     universal if your entities extend BaseEntity
-->
