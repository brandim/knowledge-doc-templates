# Project Variables — Template Placeholder Reference

> This file is the **Step 2 deliverable**: the authoritative list of placeholders
> that appear across the template package. Every `{{PLACEHOLDER}}` found in the
> templates MUST be resolved before the generated docs are committed.
>
> Extraction method: AI scans the target project (recommended) or run
> `extract-project-vars.sh` first and feed the output to the AI.

## How to Use

1. Scan the target project using the "Source" column below.
2. Fill in the "Value" column for every variable.
3. Render each template by replacing `{{PLACEHOLDER}}` with the resolved value.
4. Any variable that cannot be resolved MUST be left as
   `TODO: confirm with user` in the generated doc and listed in the final report.
5. After rendering, grep for `{{` to confirm zero placeholder residue.

## Variable Index

### Project Identity

| Placeholder | Source | Extraction Method | Example (from SDMX project) | Used In |
|-------------|--------|-------------------|----------------------------|---------|
| `{{PROJECT_NAME}}` | `pom.xml` `<name>` or `<artifactId>` | `mvn help:evaluate -Dexpression=project.name` | `sdmx-center-service` | AGENTS.md title, docs/README.md, docs/adr/README.md, api-reference.md, database-schema.md |
| `{{PROJECT_DISPLAY_NAME}}` | `README.md` first heading | read first `#` line | `SDMX Center Service` | AGENTS.md H1, docs/README.md H1 |
| `{{PROJECT_DESC}}` | `README.md` first paragraph | read line after first heading | `FCSC SDMX Center file management backend...` | AGENTS.md Project Overview |
| `{{BASE_PACKAGE}}` | `*Application.java` `package` declaration | `grep -r "^package" **/*Application.java` | `cc.fcsc` | AGENTS.md Module Structure, code-conventions |
| `{{ENTRY_POINT_CLASS}}` | `*Application.java` filename | `find . -name "*Application.java"` | `SdmxCenterApplication` | AGENTS.md Source file map |
| `{{ENTRY_POINT_MODULE}}` | module containing `*Application.java` | `find . -path "*Application.java" \| grep -oP '^\./[^/]+'` | `sdmx-web` | AGENTS.md Source file map, Build & Run |

### Runtime Configuration

| Placeholder | Source | Extraction Method | Example | Used In |
|-------------|--------|-------------------|---------|---------|
| `{{SERVICE_PORT}}` | `application.yml` `server.port` | `grep port:` | `8688` | AGENTS.md Current State, api-reference, Phase 4 verify |
| `{{ACTIVE_PROFILE}}` | `application.yml` `spring.profiles.default` or `active` | `grep profiles:` | `dev` | AGENTS.md Current State, api-reference |
| `{{API_BASE_PATH}}` | controller `@RequestMapping` value | `grep -r "@RequestMapping" **/controller/` | `/api/v1/` | AGENTS.md API Reference, api-reference, restricted-zone API constraints |
| `{{SWAGGER_UI_URL}}` | derived from SERVICE_PORT | `http://localhost:{{SERVICE_PORT}}/swagger-ui.html` | `http://localhost:8688/swagger-ui.html` | AGENTS.md Current State, Phase 5 Result |
| `{{JAR_NAME}}` | `pom.xml` `<finalName>` or `<artifactId>-<version>` | `mvn help:evaluate -Dexpression=project.build.finalName` | `sdmx-web-1.0.0-SNAPSHOT` | AGENTS.md Build & Run, Phase 4 verify |
| `{{WEB_MODULE}}` | module that produces the runnable jar | the module with `spring-boot-maven-plugin` | `sdmx-web` | AGENTS.md Build & Run |

### Database

| Placeholder | Source | Extraction Method | Example | Used In |
|-------------|--------|-------------------|---------|---------|
| `{{DB_ENGINE}}` | `pom.xml` JDBC driver dependency | `grep -A2 "mysql\|postgres\|h2"` | `MySQL 8.0` | AGENTS.md Tech Stack, database-schema |
| `{{DB_NAME}}` | `application-*.yml` datasource URL | `grep -oE "/[a-z_]+(\?|$)"` | `sdmx_center` | AGENTS.md Current State, environment-variables |
| `{{DB_HOST_ENV}}` | yml `${VAR:...}` in datasource URL | `grep -oE '\$\{[A-Z_]+' datasource` | `DB_HOST` | AGENTS.md Current State, environment-variables |
| `{{DDL_PATH}}` | location of full DDL script | `find . -name "init.sql"` | `db/init.sql` | AGENTS.md, database-schema |
| `{{DB_CHARSET}}` | `init.sql` `CHARSET=` or `COLLATE=` | `grep -i charset init.sql` | `utf8mb4_unicode_ci` | AGENTS.md Database Schema, database-schema |
| `{{DATABASE_TABLES}}` | full DDL or entity `@TableName` scan | `grep -r "@TableName" **/entity/` or read DDL | `CREATE TABLE ...` blocks | database-schema.md |

### Object Storage / Cache / External Services

| Placeholder | Source | Extraction Method | Example | Used In |
|-------------|--------|-------------------|---------|---------|
| `{{OBJECT_STORAGE}}` | `pom.xml` dependency (minio/s3/oss) | `grep -i "minio\|aws\|aliyun"` | `MinIO` | AGENTS.md Current State |
| `{{OBJECT_STORAGE_BUCKET_ENV}}` | yml `${VAR}` for bucket | `grep -i bucket` | `MINIO_BUCKET` | AGENTS.md Current State, environment-variables |
| `{{CACHE_TECH}}` | `pom.xml` redis/caffeine dependency | `grep -i redis\|caffeine` | `Redis (Spring Data Redis — currently disabled)` | AGENTS.md Current State, Tech Stack |
| `{{AUTH_SCHEME}}` | security config classes | `grep -r "OAuth2\|JWT\|Keycloak\|Basic" **/security/` | `Keycloak JWT` | AGENTS.md Current State, api-reference |
| `{{EXTERNAL_SERVICES}}` | custom `@ConfigurationProperties` classes | `grep -r "@ConfigurationProperties" **/config/` | `.Stat push via sdmx.stat.process-url` | AGENTS.md Current State |

### Tech Stack

| Placeholder | Source | Extraction Method | Example | Used In |
|-------------|--------|-------------------|---------|---------|
| `{{JAVA_VERSION}}` | `pom.xml` `java.version` or `maven.compiler.release` | `grep "java.version\|maven.compiler"` | `17` | AGENTS.md Tech Stack |
| `{{FRAMEWORK}}` | `pom.xml` spring-boot parent | `grep "spring-boot-starter-parent"` | `Spring Boot 3.1.0` | AGENTS.md Tech Stack |
| `{{ORM}}` | `pom.xml` mybatis/jpa dependency | `grep -i "mybatis\|jpa\|hibernate"` | `MyBatis 3.0.3 + PageHelper 2.1.0` | AGENTS.md Tech Stack |
| `{{OBJECT_MAPPER}}` | `pom.xml` mapstruct dependency | `grep -i mapstruct` | `MapStruct 1.5.5` | AGENTS.md Tech Stack |
| `{{API_DOCS}}` | `pom.xml` springdoc dependency | `grep -i springdoc\|swagger` | `Springdoc OpenAPI 2.3.0 (Swagger UI)` | AGENTS.md Tech Stack |
| `{{MONITORING}}` | `pom.xml` actuator/micrometer | `grep -i actuator\|micrometer` | `Spring Actuator + Micrometer Prometheus` | AGENTS.md Tech Stack |
| `{{BUILD_TOOL}}` | presence of `pom.xml` or `build.gradle` | `ls pom.xml build.gradle` | `Maven (multi-module)` | AGENTS.md Tech Stack |
| `{{BOILERPLATE}}` | `pom.xml` lombok dependency | `grep -i lombok` | `Lombok 1.18.30` | AGENTS.md Tech Stack |
| `{{SECURITY_STACK}}` | `pom.xml` security dependencies | `grep -i "spring-security\|oauth2"` | `Spring Security + OAuth2 Resource Server + Keycloak JWT` | AGENTS.md Tech Stack |

### Module Structure

| Placeholder | Source | Extraction Method | Example | Used In |
|-------------|--------|-------------------|---------|---------|
| `{{MODULES}}` | `pom.xml` `<modules>` | `mvn help:evaluate -Dexpression=project.modules` | `sdmx-common, sdmx-core, sdmx-web` | AGENTS.md Module Structure |
| `{{COMMON_MODULE}}` | first `<module>` in pom | `<modules>` first entry | `sdmx-common` | AGENTS.md, restricted-zone arch constraints |
| `{{CORE_MODULE}}` | module with entities/services | module containing `**/entity/` | `sdmx-core` | AGENTS.md, restricted-zone arch constraints |
| `{{WEB_MODULE_NAME}}` | module with controllers | module containing `**/controller/` | `sdmx-web` | AGENTS.md, restricted-zone arch constraints |
| `{{MODULE_TREE}}` | derived from MODULES | hand-formatted tree block | (see AGENTS.md template) | AGENTS.md Module Structure |
| `{{MODULE_DESCRIPTIONS}}` | scan each module's top packages | one-liner per module | `sdmx-common/ # R<T>, exceptions...` | AGENTS.md Module Structure |

### Source File Map (per layer)

| Placeholder | Source | Extraction Method | Example | Used In |
|-------------|--------|-------------------|---------|---------|
| `{{CONTROLLERS}}` | `**/controller/*.java` | `find . -path "*/controller/*.java"` | `FileController, SubmissionController, StatisticsController` | AGENTS.md Source file map |
| `{{SERVICE_INTERFACES}}` | `**/service/*.java` (excl. impl) | `find . -path "*/service/*.java" -not -path "*/impl/*"` | `FileService, SubmissionService` | AGENTS.md Source file map |
| `{{SERVICE_IMPLS}}` | `**/service/impl/*.java` | `find . -path "*/service/impl/*.java"` | `FileServiceImpl, SubmissionServiceImpl...` | AGENTS.md Source file map |
| `{{ENTITIES}}` | `**/entity/*.java` | `find . -path "*/entity/*.java"` | `BaseEntity, SdmxSubmission, SysFile` | AGENTS.md Source file map, restricted-zone |
| `{{DTOS}}` | `**/dto/*.java` | `find . -path "*/dto/*.java"` | `SubmissionCreateDTO, FileUploadDTO...` | AGENTS.md Source file map |
| `{{VOS}}` | `**/vo/*.java` | `find . -path "*/vo/*.java"` | `SubmissionVO, FileVO...` | AGENTS.md Source file map |
| `{{MAPSTRUCT}}` | `**/mapstruct/*.java` | `find . -path "*/mapstruct/*.java"` | `SubmissionMapper, FileMapper` | AGENTS.md Source file map |
| `{{MYBATIS_MAPPERS}}` | `**/mapper/*.java` (interfaces) | `find . -path "*/mapper/*.java" -not -name "*Item*"` | `SdmxSubmissionMapper, SysFileMapper` | AGENTS.md Source file map |
| `{{SQL_XML}}` | `**/resources/mapper/*.xml` | `find . -path "*/mapper/*.xml"` | `SdmxSubmissionMapper.xml, SysFileMapper.xml` | AGENTS.md Source file map |
| `{{CONFIG_PROPS}}` | `**/config/*Properties.java` | `find . -path "*/config/*Properties.java"` | `MinioProperties, StatProperties...` | AGENTS.md Source file map |
| `{{INFRA_SERVICES}}` | infra classes (minio/redis/http) | `find . -path "*/minio/*.java" -o -path "*/redis/*.java"` | `MinioService, RedisService, RemoteHttpClient` | AGENTS.md Source file map |
| `{{COMMON_CLASSES}}` | `**/common/**/*.java` key classes | `find . -path "*/common/**/*.java"` | `R, ResultCode, BizException, GlobalExceptionHandler` | AGENTS.md Source file map |
| `{{SECURITY_CLASSES}}` | `**/security/*.java` or `**/config/*Security*.java` | `find . -path "*/security/*.java" -o -path "*/config/*Security*.java"` | `SecurityConfig, JwtAuthConverter` | AGENTS.md Source file map |

### Domain-Specific (HIGH manual input required)

| Placeholder | Source | Extraction Method | Example | Used In |
|-------------|--------|-------------------|---------|---------|
| `{{PROTECTED_TABLES}}` | scan `@TableName` / entity -> table | `grep -r "@TableName" **/entity/` | `sdmx_submission, sys_file` | restricted-zone |
| `{{PROTECTED_TABLE_REASONS}}` | business knowledge | manual | (per-table reason + standard ref) | restricted-zone |
| `{{PROTECTED_COLUMNS}}` | business-critical columns | manual + entity scan | `id, submission_no, status, lso_code...` | restricted-zone |
| `{{PROTECTED_ENUMS}}` | `**/enums/*.java` | `find . -path "*/enums/*.java"` | `SubmissionStatus, LsoCode` | restricted-zone |
| `{{ENUM_VALUES}}` | each enum's constants | `grep -A20 "enum" **/enums/*.java` | `Draft, Generated, Validated...` | restricted-zone, code-conventions |
| `{{STATUS_MACHINE}}` | enum + transition logic | manual analysis | (ASCII diagram + classification) | code-conventions §9 |
| `{{STATUS_ENUM_CLASS}}` | status enum class name | `find . -path "*/enums/*Status*.java"` | `SubmissionStatus` | code-conventions.md §9 |
| `{{STATUS_ENUM_CLASSIFICATION}}` | classification of status values | manual (business rules) | `Normal: Draft, Active; Terminal: Cancelled, Archived` | code-conventions.md §9 |
| `{{STATUS_MACHINE_TITLE}}` | section heading for status machine | derived from STATUS_ENUM_CLASS | `Submission Status Machine` | code-conventions.md §9 |
| `{{BUSINESS_RULES}}` | business-specific conventions | manual | `X-Lso-Code header authoritative...` | code-conventions §10+ |
| `{{BUSINESS_RULE_TITLE}}` | title for project-specific convention section | manual (business domain) | `Region Context (LSO Code)` | code-conventions.md §10 |
| `{{DATA_INTEGRITY_RULES}}` | industry-standard derived | manual | `submission_no must never be regenerated...` | restricted-zone Data Integrity |
| `{{API_CONTRACT_RULES}}` | API stability & versioning policy | manual (architect input) | `Base path /api/v1/; never remove a published field` | restricted-zone.md |
| `{{RESTRICTED_ZONE_STANDARDS}}` | referenced industry standards | manual (compliance/architect) | `ISO 27001 A.14.2.6, FCSC Secure SDLC §5.3` | restricted-zone.md |
| `{{KNOWN_STUBS}}` | `grep -r "TODO\|FIXME\|stub"` in source | `grep -rn "TODO\|stub" --include="*.java"` | `callExternalProcessAndPublish()...` | AGENTS.md Known stubs |

### Environment Variables Table

| Placeholder | Source | Extraction Method | Example | Used In |
|-------------|--------|-------------------|---------|---------|
| `{{ENV_VARS_TABLE}}` | all `${VAR:default}` in yml files | `grep -oE '\$\{[A-Z_]+:[^}]*\}' application*.yml` | (full table) | environment-variables.md |
| `{{ENV_VARS_NOTES}}` | profile-specific behaviors | manual | `Redis vars unused until enabled...` | environment-variables.md |

### API Reference

| Placeholder | Source | Extraction Method | Example | Used In |
|-------------|--------|-------------------|---------|---------|
| `{{API_ENDPOINT_TABLES}}` | `@RequestMapping` / `@GetMapping` etc. | `grep -rn "@.*Mapping" **/controller/` | (per-controller tables) | api-reference.md |
| `{{AUTH_DETAILS}}` | security config | manual | `dev: open; other: JWT; ADMIN for delete` | api-reference.md Auth section |
| `{{PUBLIC_PATHS}}` | `SecurityConfig` permitAll paths | `grep -A5 "permitAll"` | `/actuator/**, /swagger-ui/**` | api-reference.md |

### ADR

| Placeholder | Source | Extraction Method | Example | Used In |
|-------------|--------|-------------------|---------|---------|
| `{{ADR_COUNT}}` | count files in `docs/adr/` | `find docs/adr -name "*.md" ! -name "README.md" \| wc -l` | `11` | docs/README.md |
| `{{ADR_INDEX}}` | `docs/adr/*.md` titles (excl. README) | `grep "^# " docs/adr/[0-9]*.md` | (index table rows) | docs/adr/README.md |

### Code Conventions Quick Reference

| Placeholder | Source | Extraction Method | Example | Used In |
|-------------|--------|-------------------|---------|---------|
| `{{CONVENTIONS_QUICKREF}}` | summary of code-conventions.md | derived from sections 1-10 | `R<T>; BizException; MapStruct; ...` | AGENTS.md Code Conventions quick ref |
| `{{CONVENTION_SECTIONS}}` | project-specific conventions beyond 1-8 | manual | `§9 Status Machine; §10 Region Context` | code-conventions.md |

## Resolution Priority

When the same value can be sourced multiple ways, use this priority:

1. **Declared config** (yml/properties) — authoritative for runtime values
2. **POM / build file** — authoritative for tech stack and versions
3. **Source code** (annotations, package declarations) — authoritative for structure
4. **Existing docs** (README) — fallback for descriptions
5. **AI inference** — last resort; mark as `TODO: confirm` if uncertain

## Variables That CANNOT Be Auto-Extracted

These require human or domain-expert input. The AI MUST mark them `TODO` and
list them in the final report:

- `{{PROTECTED_TABLE_REASONS}}` — why each table is protected (business + standard ref)
- `{{DATA_INTEGRITY_RULES}}` — industry-standard-derived constraints
- `{{STATUS_MACHINE}}` — state transitions (enum values are auto, transitions are manual)
- `{{STATUS_ENUM_CLASSIFICATION}}` — classification of status values (business rules)
- `{{BUSINESS_RULES}}` — project-specific conventions beyond generic Spring Boot patterns
- `{{BUSINESS_RULE_TITLE}}` — title for project-specific convention section (domain knowledge)
- `{{API_CONTRACT_RULES}}` — API stability and versioning policy (architect input)
- `{{RESTRICTED_ZONE_STANDARDS}}` — referenced industry standards (compliance/architect)
- `{{KNOWN_STUBS}}` — requires reading TODO comments and understanding intent
- `{{ADR_INDEX}}` content — decision rationale cannot be inferred from code alone
