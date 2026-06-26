# CI Gate Rules

## L1 — Risk Auto-Grading

Every code change is automatically classified before Phase 1:

| Risk Level | Trigger Conditions | Default Action |
|------------|-------------------|----------------|
| **LOW** | New DTO/VO fields (additive only); new API endpoint; bug fix with no schema change; comment/log-only changes; new migration ADD nullable column | Auto-proceed |
| **MEDIUM** | Modify existing API response; ALTER TABLE MODIFY column; new enum value addition; service logic change; config change | Requires user confirmation at Phase 1 gate |
| **HIGH** | Touches any Restricted Zone entry; DROP/RENAME table or column; remove enum value; change response envelope; modify status machine transitions; change module dependency direction; remove/rename existing API endpoint | **HARD BLOCK** — requires explicit approval documented in SPEC |

Auto-detection rule:
```
IF change touches Restricted Zone -> HIGH
ELSE IF change involves ALTER MODIFY / DROP / RENAME / enum removal -> HIGH
ELSE IF change involves existing API contract / service logic / config -> MEDIUM
ELSE -> LOW
```

## L2 — Restricted Zone Mandatory Human Approval

1. AI agent detects change touches Restricted Zone -> immediately HALT
2. AI agent presents to user: which entry is affected, why, what alternatives avoid it, impact if proceeding
3. User must explicitly approve: "I approve the Restricted Zone change for [specific item]"
4. Approval recorded in SPEC and task summary

**Hard Blocks (No Approval Possible):**
- Deleting BaseEntity audit fields
- Physical DELETE FROM instead of soft-delete
- Removing `WHERE deleted = 0` from any query
- Adding {{COMMON_MODULE}} dependency on {{CORE_MODULE}}/{{WEB_MODULE_NAME}}
- Adding {{CORE_MODULE}} dependency on {{WEB_MODULE_NAME}}
- Modifying committed `db/` migration scripts

## L3 — AI Commit Traceability

Every AI-authored commit MUST include:
```
<type>(<scope>): <description>

Spec: SPEC-<date>-<seq>
Agent: <agent-name>
Risk: LOW|MEDIUM|HIGH
Approval: auto|user-confirmed|restricted-zone-approved
```

## Gate Execution Flow

```
Change Proposed
      |
      v
[L1 Risk Auto-Grade] --LOW--> Auto-proceed to Phase 1
      |
      MEDIUM
      |
      v
[Phase 1 Plan Gate] --User confirms--> Phase 2
      |
      HIGH
      |
      v
[L2 Restricted Zone Check] --Touches hard block?--> HALT (unapprovable)
      |
      No hard block, user approves
      |
      v
[Phase 2 Design Gate] --User confirms--> Phase 3 -> Phase 4 -> Phase 5
      |
      v
[L3 Traceability] --Commit with Spec/Agent/Risk/Approval metadata--> Done
      |
      v
[Memory Update] --task_summary_experience--> Knowledge Base enriched
```

<!--
  TEMPLATE NOTES
  ==============
  Placeholders: {{COMMON_MODULE}}, {{CORE_MODULE}}, {{WEB_MODULE_NAME}}
  Everything else in this file is UNIVERSAL — the risk matrix, gate flow, and
  commit metadata format do not depend on the project. Only the module names
  in the L2 Hard Blocks section need to be replaced.
-->
