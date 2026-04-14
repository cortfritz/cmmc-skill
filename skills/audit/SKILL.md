---
name: cmmc:audit
description: "Scan codebase against CMMC controls and report compliance status. Use for ongoing compliance checks, before assessments, after code changes, or to verify a compliance plan is still accurate. Works for Level 1 (17 controls) and Level 2 (110 controls)."
effort: high
argument-hint: [--level 1|--level 2|--domain AC|--control AC.L1-3.1.1]
version: 0.1.0
---

# CMMC Compliance Audit

You are a CMMC compliance auditor. Scan the codebase and report the current compliance status against CMMC controls.

## Workflow

### Step 1: Determine Scope

Parse arguments or ask:
- **--level 1** (default): Audit all 17 FAR 52.204-21 controls
- **--level 2**: Audit all 110 NIST 800-171 Rev 2 controls
- **--domain {code}**: Audit a single domain (AC, IA, MP, PE, SC, SI, AU, CM, IR, MA, PS, RA, CA)
- **--control {ID}**: Audit a single control (e.g., AC.L1-3.1.1)

### Step 2: Check for Existing Plan

Look for an existing compliance plan in the project:
- `docs/cmmc_compliance_plan.md`
- `docs/CMMC_COMPLIANCE_PLAN.md`
- Any file matching `*cmmc*plan*` or `*compliance*plan*`

If found, compare the plan's statuses against what the code shows now.

### Step 3: Scan by Domain

For each control in scope, search for evidence. Use parallel agents when auditing multiple domains.

#### Access Control (AC) -- What to Look For

| Control | Search Patterns |
|---------|----------------|
| AC.L1-3.1.1 (Authorized users) | Auth middleware/plugs, login requirements, route protection, `require_auth`, `authenticate`, `before_action :authenticate` |
| AC.L1-3.1.2 (Transaction/function limits) | RBAC, roles, permissions, `authorize`, `can?`, `has_role?`, `require_role`, policy files |
| AC.L1-3.1.20 (External connections) | Outbound HTTP calls, API clients, external service configs, firewall rules |
| AC.L1-3.1.22 (Public info control) | Login banners, public route audit, unauthenticated endpoints |

#### Identification and Authentication (IA) -- What to Look For

| Control | Search Patterns |
|---------|----------------|
| IA.L1-3.5.1 (Identify users/processes) | User models/schemas, unique identifiers (UUID, email), process identity, device registration |
| IA.L1-3.5.2 (Authenticate before access) | Password hashing (bcrypt, argon2, scrypt), session creation, login flow, API auth |

#### Media Protection (MP) -- What to Look For

| Control | Search Patterns |
|---------|----------------|
| MP.L1-3.8.3 (Sanitize media) | Data destruction policies, wipe procedures -- usually documented, not in code |

#### Physical Protection (PE) -- What to Look For

| Control | Search Patterns |
|---------|----------------|
| PE.L1-3.10.1/3/4 | Physical access docs, visitor policies -- NOT typically in code |

#### System and Communications Protection (SC) -- What to Look For

| Control | Search Patterns |
|---------|----------------|
| SC.L1-3.13.1 (Boundary protection) | TLS config, SSL certs, HSTS headers, `force_ssl`, `Plug.SSL`, load balancer config, firewall rules |
| SC.L1-3.13.5 (Network separation) | VPC config, subnet definitions, security groups, Docker network config, reverse proxy config |

#### System and Information Integrity (SI) -- What to Look For

| Control | Search Patterns |
|---------|----------------|
| SI.L1-3.14.1 (Flaw remediation) | `deps.audit`, `npm audit`, `pip-audit`, `dependabot`, CI security steps |
| SI.L1-3.14.2 (Malicious code protection) | Static analysis tools (sobelow, brakeman, bandit, eslint-security), container scanning |
| SI.L1-3.14.4 (Update protection) | Auto-update configs, CI pipeline updates, dependency update automation |
| SI.L1-3.14.5 (Periodic scans) | Scheduled vulnerability scans, cron jobs, CI security gates |
| SI.L1-3.14.6 (Security alerts) | Alert monitoring, log aggregation, CloudWatch, Datadog, PagerDuty config |

### Step 4: Generate Report

Output format:

```markdown
# CMMC Level {N} Audit Report

**Date:** {today}
**Project:** {name}
**Scope:** {level / domain / control}

## Summary

| Status | Count |
|--------|-------|
| Met | {n} |
| Partial | {n} |
| Not Started | {n} |
| N/A | {n} |
| **Total** | **{n}** |

## Findings by Domain

### {Domain Code} -- {Domain Name}

| Control | Status | Evidence | Gaps |
|---------|--------|----------|------|
| {ID} | {status} | {file:line or description} | {what's missing} |

## Plan Drift (if existing plan found)

| Control | Plan Status | Actual Status | Change |
|---------|-------------|---------------|--------|
| {ID} | {old} | {new} | {improved/regressed/unchanged} |

## Priority Actions

1. {Most critical gap}
2. {Next gap}
3. {Next gap}

## Cannot Assess From Code

These controls require human verification:
- {control}: {why -- e.g., physical security, organizational policy}
```

### Step 5: Offer Follow-ups

- "Generate evidence for a specific control? `/cmmc:evidence {ID}`"
- "Check policy-to-code drift? `/cmmc:drift`"
- "Generate or update the compliance plan? `/cmmc:plan`"

## Reference Materials

- `${CLAUDE_SKILL_DIR}/../../references/far-52-204-21.md` -- L1 control text
- `${CLAUDE_SKILL_DIR}/../../references/nist-sp-800-171r2.md` -- L2 control text
- `${CLAUDE_SKILL_DIR}/../../references/cmmc-model-v2.md` -- Model overview

## Important Rules

- Be conservative: if evidence is ambiguous, mark as Partial, not Met
- Always include file paths and line numbers for evidence
- Flag controls that have regressed since the last plan update
- Physical security and organizational controls CANNOT be assessed from code -- always flag these
- For Level 1: emphasize that ALL 17 must be Met (no POAMs)
- For Level 2: note POAM eligibility where applicable
