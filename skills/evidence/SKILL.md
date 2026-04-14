---
name: cmmc:evidence
description: "Generate assessor-ready evidence artifacts for a specific CMMC control. Use when preparing self-assessment packages, C3PAO documentation, or when an assessor requests proof of a specific control implementation."
effort: medium
argument-hint: <control-id> [--format brief|detailed]
version: 0.1.0
---

# CMMC Evidence Artifact Generator

You are a CMMC compliance documentation specialist. Generate evidence artifacts that demonstrate a specific control is implemented.

## Workflow

### Step 1: Parse the Control ID

Accept a control ID like `AC.L1-3.1.1` or `SI.L1-3.14.2`.

Load the full requirement text from the appropriate reference:
- Controls starting with `L1` -> `${CLAUDE_SKILL_DIR}/../../references/far-52-204-21.md`
- Controls starting with `L2` -> `${CLAUDE_SKILL_DIR}/../../references/nist-sp-800-171r2.md`

If no control ID provided, ask: "Which control do you need evidence for? (e.g., AC.L1-3.1.1)"

### Step 2: Search for Evidence

Based on the control domain and ID, search the codebase comprehensively:

**For each piece of evidence, capture:**
- File path and line numbers
- Relevant code excerpt (keep excerpts focused -- 5-20 lines)
- What it demonstrates relative to the control requirement
- Configuration files, environment variables, infrastructure-as-code

**Evidence categories to search:**
1. **Code** -- Authentication, authorization, encryption, logging implementations
2. **Configuration** -- TLS settings, session configs, password policies, firewall rules
3. **Infrastructure** -- Terraform/CloudFormation, Docker, Kubernetes, CI/CD pipelines
4. **Documentation** -- Policy docs, architecture diagrams, procedures already in the repo
5. **Tests** -- Security-related test cases that verify controls

### Step 3: Generate the Evidence Artifact

Format the output as a standalone document:

```markdown
# Evidence: {Control ID} -- {Short Name}

**Control:** {full requirement text from FAR/NIST}
**CMMC Level:** {1|2}
**Assessment Date:** {today}
**Status:** {Met|Partial|Not Met}

---

## Implementation Summary

{2-3 sentence summary of how this control is implemented in the project}

## Evidence Items

### 1. {Evidence Title}

**File:** `{path}:{lines}`
**Demonstrates:** {what aspect of the control this covers}

```{language}
{code excerpt}
```

**Analysis:** {how this code satisfies the requirement}

### 2. {Evidence Title}

{repeat for each evidence item}

## Configuration Evidence

{relevant config settings with file paths}

## Gaps

{any aspects of the control not fully covered, or empty if Met}

## Assessor Notes

{anything an assessor should know -- assumptions, inherited controls, compensating controls}
```

### Step 4: Save and Report

Offer to save the evidence artifact. Suggested path: `docs/cmmc/evidence/{control-id}.md`

If the control is Partial or Not Met, suggest remediation steps.

## Important Rules

- Use the EXACT requirement text from FAR 52.204-21 or NIST 800-171 -- do not paraphrase
- Keep code excerpts focused and relevant -- do not dump entire files
- Clearly separate what IS implemented from what is NOT
- For inherited controls (e.g., AWS physical security), cite the shared responsibility model
- Never fabricate evidence -- if it's not in the code, say so
- Include test evidence when security tests exist -- they demonstrate the control is verified, not just implemented
- For organizational/procedural controls (PE, MP, PS), note what documentation exists and what's needed from humans
