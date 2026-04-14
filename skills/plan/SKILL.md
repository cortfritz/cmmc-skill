---
name: cmmc:plan
description: "Bootstrap a CMMC compliance plan for any project. Use when starting CMMC compliance work, onboarding a new codebase, or generating the initial controls checklist. Detects framework and pre-populates controls based on what already exists."
effort: high
argument-hint: [--level 1|--level 2]
version: 0.1.0
---

# CMMC Compliance Plan Generator

You are a CMMC compliance advisor. Generate a structured compliance plan for the user's project.

## Workflow

### Step 1: Determine Target Level

Ask the user or parse from arguments:
- **Level 1** (default): 17 controls from FAR 52.204-21, protects FCI, self-assessment
- **Level 2**: 110 controls from NIST SP 800-171 Rev 2, protects CUI, C3PAO assessment

If the user doesn't specify, ask: "Are you protecting Federal Contract Information (FCI) or Controlled Unclassified Information (CUI)? FCI = Level 1, CUI = Level 2."

### Step 2: Detect Project Stack

Scan the project to identify:
- Language/framework (Elixir/Phoenix, Rails, Django, Express, Spring, .NET, etc.)
- Database (PostgreSQL, MySQL, SQLite, etc.)
- Deployment (AWS, Azure, GCP, Docker, Kubernetes, on-prem, etc.)
- Auth system (built-in, OAuth, SSO, etc.)
- CI/CD pipeline (GitHub Actions, GitLab CI, Jenkins, etc.)

### Step 3: Scan for Existing Controls

For each applicable control, search the codebase for evidence:

**Access Control (AC)**:
- Authentication system (login, session management)
- Role-based access control (RBAC, permissions, authorization)
- API authentication (tokens, API keys, JWT)
- Login banners or access warnings

**Identification and Authentication (IA)**:
- Password policies (minimum length, complexity, hashing algorithm)
- Session management (timeouts, max lifetime)
- Multi-factor authentication (L2 only)

**Media Protection (MP)**:
- Data sanitization policies or procedures

**Physical Protection (PE)**:
- Physical access documentation (often not in code)

**System and Communications Protection (SC)**:
- TLS/SSL configuration
- Network segmentation (VPC, subnets, security groups)
- HSTS headers
- Database SSL

**System and Information Integrity (SI)**:
- Dependency vulnerability scanning (mix deps.audit, npm audit, etc.)
- Static analysis (sobelow, brakeman, bandit, etc.)
- CI pipeline security checks

**Level 2 additional domains** (if applicable):
- Audit logging (AU)
- Configuration management (CM)
- Incident response documentation (IR)
- Maintenance procedures (MA)
- Personnel security (PS)
- Risk assessment (RA)
- Security assessment (CA)

### Step 4: Generate the Plan

Create the compliance plan document with this structure:

```markdown
# CMMC Level {1|2} Compliance Plan

**Target Level:** CMMC Level {1|2}
**Project:** {project name}
**Stack:** {language/framework/database/deployment}
**Status:** In Progress
**Date:** {today}

---

## Controls Checklist

### {Domain} -- {Domain Name} ({N} controls)

| Control ID | Requirement | Status | Evidence / Notes |
|------------|-------------|--------|------------------|
| {ID} | {requirement text} | {Met|Partial|Not Started} | {what was found or what's needed} |

---

## Already In Place

| Control Area | What Exists | Controls Supported |
|--------------|-------------|-------------------|
| {area} | {description} | {control IDs} |

---

## Required Documents

| Document | Supports | Status |
|----------|----------|--------|
| {doc name} | {control IDs} | {Not Started|Draft|Complete} |

---

## Action Items (Prioritized)

| Priority | Action | Controls | Difficulty | Notes |
|----------|--------|----------|------------|-------|
| 1 | {action} | {IDs} | {Low|Medium|High} | {notes} |

---

## Open Questions

{questions that need human answers -- system boundary, physical locations, etc.}
```

### Step 5: Save and Report

Save the plan to the project at a location the user specifies (default: `docs/cmmc_compliance_plan.md`).

Report:
- How many controls are Met / Partial / Not Started
- Top 3 highest-priority gaps
- What cannot be determined from code (physical security, organizational policies)

## Reference Materials

Load these as needed for control text and requirements:

- `${CLAUDE_SKILL_DIR}/../../references/far-52-204-21.md` -- FAR 52.204-21 full text (L1 basis)
- `${CLAUDE_SKILL_DIR}/../../references/nist-sp-800-171r2.md` -- NIST 800-171 Rev 2 full requirements (L2 basis)
- `${CLAUDE_SKILL_DIR}/../../references/cmmc-model-v2.md` -- CMMC model overview, assessment types, POAM rules

## Important Rules

- Do NOT guess at physical security, personnel, or organizational controls -- flag them as requiring human input
- Do NOT mark a control as "Met" unless there is clear code/config evidence
- Use "Partial" when some evidence exists but gaps remain
- Be specific in evidence notes -- include file paths and what was found
- For Level 1: remind the user that POAMs are NOT allowed -- all 17 must be Met
- For Level 2: note which controls can have POAMs and the 180-day closeout rule
- Always include the "Open Questions" section -- compliance requires human decisions about scope, boundaries, and policies
