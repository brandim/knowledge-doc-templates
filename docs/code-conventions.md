# Code Conventions

## Language

**English-only repository.** Every artifact tracked in this repository must be written in English. The hard prohibition is on **CJK characters and full-width punctuation**: no Chinese / Japanese / Korean text, no full-width parentheses, commas, colons, quotes, etc. Common Latin typographic punctuation (en dash, em dash, middle dot, curly quotes) is allowed in Markdown documentation.

The rule applies to:

- All source files: code, identifiers, comments, Javadoc, log messages, exception messages, configuration values.
- All Markdown documentation: `README.md`, `AGENTS.md`, `CLAUDE.md`, `docs/**`, and any other `*.md` under version control.
- Git commit messages and PR/MR descriptions.
- DDL scripts (statements and inline comments).
- Mermaid/PlantUML diagrams and any code-block content embedded in docs.

Extra rule for **source files** (e.g. `*.java`, `*.xml`, `*.yml`, `*.yaml`, `*.properties`, `*.sql`, `*.sh`): keep them strictly ASCII to avoid encoding issues across IDEs / build tools. Latin typographic punctuation is only tolerated inside Markdown.

Exception: localized strings intentionally exposed to end users (none today). When such content is added, it must be externalized into i18n resource bundles, not hard-coded into source files.

When replying to the user in Chinese, the agent still produces all written artifacts (code, docs, commit messages) in English.

## 1. Unified Response Format

All controller methods return a unified response wrapper (e.g. `R<T>`). Never return raw entities or throw HTTP exceptions directly.

```java
return R.ok(service.getById(id));  // success with data
return R.ok();                      // success, no data
// failures -> GlobalExceptionHandler via BizException
```

Response JSON:
```json
{ "code": 200, "message": "OK", "data": { ... } }
```
`data` is omitted when null (`@JsonInclude(NON_NULL)`).

## 2. Business Exceptions

Always throw a business exception class (e.g. `BizException`). Never throw raw `RuntimeException`.

```java
throw new BizException(ResultCode.NOT_FOUND);
throw new BizException(ResultCode.INVALID_STATUS, "Only Draft can be edited");
```

## 3. Entity Convention

- All entities extend a base entity class (e.g. `BaseEntity`).
- Audit fields (`createTime` / `updateTime` / `createBy` / `updateBy`) are set in the service layer, not the controller.
- Soft-delete field: `deleted` (0 = active, 1 = deleted).

## 4. DTO / VO Conversion

Use an object-mapping framework (e.g. MapStruct interfaces). Never copy fields manually between DTO/Entity/VO.

```java
Entity entity = mapper.toEntity(dto);
VO vo        = mapper.toVO(entity);
mapper.updateEntity(dto, entity);  // partial update onto existing entity
```

When adding new conversion methods, declare them in the mapper interface; the framework generates the implementation.

## 5. ORM / SQL

<!-- TODO: project-specific — adapt this section to your ORM (MyBatis / JPA / jOOQ).
     The example below assumes MyBatis with XML mappers. -->

- All SQL lives in XML files under `src/main/resources/mapper/` (or equivalent).
- All queries must include `WHERE deleted = 0`.
- Delete operations only set `deleted = 1`; never physically delete rows.
- Dynamic updates: `<if test="field != null">` for optional/workflow fields; unconditional for business fields that support null-clearing.

## 6. Configuration Injection

Use `@ConfigurationProperties` + a Properties class. Never use `@Value` in service classes.

```java
// correct
@ConfigurationProperties(prefix = "app.external")
public class ExternalProperties { ... }
```

## 7. Dependency Injection

Constructor injection via `@RequiredArgsConstructor` (Lombok) or explicit constructors. Never use field-level `@Autowired`.

## 8. Transactions

- Standard methods: `@Transactional(rollbackFor = Exception.class)`.
- `REQUIRES_NEW` methods must live in a **separate `@Component`** to avoid Spring AOP self-invocation bypass.

<!--
  TEMPLATE NOTES
  ==============
  Sections 1-8 above are GENERIC Spring Boot conventions. They use abstract
  class names (R<T>, BizException, BaseEntity) — replace with the actual class
  names from your common module.

  Sections 9+ below are PROJECT-SPECIFIC. Replace the status machine and
  business rules with your project's domain conventions. If your project has
  no status machine, delete section 9. Add additional business-rule sections
  as needed.
-->

## 9. {{STATUS_MACHINE_TITLE}}
<!-- TODO: project-specific — replace with your domain's status machine.
     If the project has no status machine, delete this entire section. -->

{{STATUS_MACHINE}}

Full enum values (see `{{STATUS_ENUM_CLASS}}.java`):
{{STATUS_ENUM_CLASSIFICATION}}

## 10. {{BUSINESS_RULE_TITLE}}
<!-- TODO: project-specific — replace with your project's domain-specific rules.
     Common examples: multi-tenant context headers, region isolation,
     feature flags, rate-limiting rules. Delete if not applicable. -->

{{BUSINESS_RULES}}
