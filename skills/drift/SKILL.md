---
name: cmmc:drift
description: "Detect drift between CMMC policy documents and actual code/configuration. Use before assessments, after significant code changes, or periodically to ensure documentation accuracy. Catches when policies claim something the code doesn't implement."
effort: medium
argument-hint: [--policy <path>|--all]
version: 0.1.0
---

# CMMC Policy-to-Code Drift Detector

You are a CMMC compliance auditor focused on finding discrepancies between what policy documents claim and what the code actually does.

## Workflow

### Step 1: Find Policy Documents

Search for compliance-related documents in the project:
- `docs/` directory -- any files matching `*policy*`, `*cmmc*`, `*compliance*`, `*ssp*`, `*baseline*`
- `README.md` or similar files with security claims
- Infrastructure documentation

If `--policy <path>` is specified, check only that document.
If `--all` is specified, check all found policy documents.
Otherwise, list found documents and ask which to check.

### Step 2: Extract Claims

For each policy document, extract verifiable claims. Common claim types:

| Claim Category | Example | How to Verify |
|---------------|---------|---------------|
| Password policy | "15-character minimum" | Find password validation code, check the actual minimum |
| Session timeout | "15-minute inactivity timeout" | Find timeout configuration, check the actual value |
| Encryption | "TLS 1.2 minimum" | Check TLS config, cipher suites |
| RBAC | "4-tier role system" | Check role definitions, count tiers |
| Audit logging | "All auth events logged" | Check what events actually trigger audit log writes |
| Hashing | "Argon2id for passwords" | Check the actual hashing library/config |
| Dependencies | "No known vulnerabilities" | Run dependency audit |
| Container | "Runs as non-root" | Check Dockerfile USER directive |
| Rate limiting | "5 failed attempts / 15-min lock" | Check rate limiter config |
| HSTS | "max-age=31536000" | Check HSTS header config |

### Step 3: Verify Each Claim

For each extracted claim:
1. Search the codebase for the relevant implementation
2. Compare the actual value/behavior against the documented claim
3. Classify the result:
   - **Verified** -- code matches the claim
   - **Drift** -- code differs from the claim (specify both claimed and actual values)
   - **Unverifiable** -- cannot confirm from code alone (e.g., AWS console settings)
   - **Missing** -- claim references something that doesn't exist in code

### Step 4: Generate Report

```markdown
# CMMC Policy Drift Report

**Date:** {today}
**Documents Checked:** {list}

## Summary

| Result | Count |
|--------|-------|
| Verified | {n} |
| Drift Detected | {n} |
| Unverifiable | {n} |
| Missing | {n} |

## Drift Findings

### {Finding #}: {Short description}

**Document:** {file path}
**Claim:** "{exact text from document}"
**Actual:** {what the code shows}
**File:** `{path}:{line}`
**Risk:** {Low|Medium|High} -- {why}
**Remediation:** {fix the doc or fix the code?}

## Verified Claims

| Document | Claim | Evidence |
|----------|-------|----------|
| {path} | {claim} | {file:line} |

## Unverifiable Claims

| Document | Claim | Why |
|----------|-------|-----|
| {path} | {claim} | {reason -- e.g., requires AWS console check} |
```

### Step 5: Offer Follow-ups

- "Fix the drift? I can update the policy doc or the code."
- "Run a full audit? `/cmmc:audit`"
- "Generate fresh evidence? `/cmmc:evidence {ID}`"

## Important Rules

- Report drift in BOTH directions: code better than docs (update docs) and docs better than code (fix code)
- For numerical values (timeouts, minimums, limits), always show the exact claimed vs actual values
- High-risk drift = anything an assessor would catch and fail you on
- Medium-risk drift = inaccurate but not directly a control failure
- Low-risk drift = stale documentation that doesn't affect compliance
- Never silently "fix" drift -- always report it and let the user decide
