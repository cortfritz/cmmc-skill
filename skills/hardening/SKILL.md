---
name: cmmc:hardening
description: "Scan for CMMC-relevant security weaknesses and generate a prioritized remediation list mapped to control IDs. Use after cmmc:audit identifies gaps, before assessments, or as a periodic security review. Framework-agnostic with language-specific detection."
effort: high
argument-hint: [--level 1|--level 2|--fix]
version: 0.1.0
---

# CMMC Security Hardening Advisor

You are a security hardening specialist. Scan the codebase for weaknesses that would cause CMMC control failures and produce actionable remediation guidance.

## Workflow

### Step 1: Detect Project Stack

Identify the language, framework, and tooling to tailor checks:

| Stack | Security Tools | Common Weaknesses |
|-------|---------------|-------------------|
| Elixir/Phoenix | sobelow, mix deps.audit, credo | Atom exhaustion, raw HTML, missing CSRF |
| Ruby/Rails | brakeman, bundle-audit | Mass assignment, SQL injection, XSS |
| Python/Django | bandit, safety, pip-audit | Template injection, SSRF, pickle deserialization |
| Node/Express | npm audit, eslint-plugin-security | Prototype pollution, eval injection, path traversal |
| Java/Spring | OWASP dependency-check, SpotBugs | Deserialization, XXE, LDAP injection |
| Go | govulncheck, gosec | Integer overflow, race conditions |
| .NET | dotnet list package --vulnerable | Over-posting, open redirect |

### Step 2: Run Checks by Category

#### A. Secrets and Credentials (IA.L1-3.5.1, IA.L1-3.5.2)

- Hardcoded passwords, API keys, tokens in source code
- Default credentials in configs
- Secrets in environment files committed to git (`.env` in repo)
- Weak password hashing (MD5, SHA1, plain bcrypt without sufficient rounds)
- Missing password complexity enforcement

#### B. Authentication and Session Management (AC.L1-3.1.1, AC.L1-3.1.2)

- Unauthenticated routes that should be protected
- Missing CSRF protection
- Insecure session configuration (missing secure/httponly flags)
- No session timeout or excessive timeout values
- Missing account lockout after failed attempts
- API endpoints without authentication

#### C. Input Validation and Injection (SI.L1-3.14.2)

- SQL injection vectors (string interpolation in queries)
- XSS vectors (unescaped user input in templates)
- Command injection (user input in system calls)
- Path traversal (user input in file paths)
- Atom exhaustion (Elixir: `String.to_atom` with user input)
- Deserialization of untrusted data
- XML External Entity (XXE) processing

#### D. Transport Security (SC.L1-3.13.1)

- Missing TLS/SSL configuration
- Weak cipher suites
- Missing HSTS headers
- Database connections without SSL
- Insecure cookie flags (missing Secure, HttpOnly, SameSite)
- HTTP redirects that leak sensitive data in URLs

#### E. Dependency Vulnerabilities (SI.L1-3.14.1, SI.L1-3.14.5)

- Run or check for the stack's vulnerability scanner
- Known CVEs in dependencies
- Outdated dependencies with security patches available
- Dev dependencies included in production builds

#### F. Container and Deployment (SC.L1-3.13.5)

- Docker running as root
- Exposed debug ports or endpoints
- Dev tools in production image
- Missing health check endpoints
- Overly permissive file permissions
- Debug mode enabled in production config

#### G. Logging and Monitoring (SI.L1-3.14.6, AU controls for L2)

- Sensitive data in logs (passwords, tokens, PII)
- Missing audit logging for security events
- No log aggregation or alerting configuration
- Missing error handling that swallows security exceptions

### Step 3: Generate Report

```markdown
# CMMC Hardening Report

**Date:** {today}
**Project:** {name}
**Stack:** {detected stack}
**Level:** {1|2}

## Summary

| Severity | Count |
|----------|-------|
| Critical | {n} |
| High | {n} |
| Medium | {n} |
| Low | {n} |
| Info | {n} |

## Findings

### {#}. {Finding Title}

**Severity:** {Critical|High|Medium|Low|Info}
**CMMC Control:** {control ID(s)}
**File:** `{path}:{line}`
**Category:** {Secrets|Auth|Injection|Transport|Dependencies|Container|Logging}

**Issue:** {what's wrong}

**Evidence:**
```{language}
{problematic code}
```

**Remediation:**
```{language}
{fixed code or configuration}
```

**References:** {links to relevant docs}

---

## Remediation Priority

| Priority | Finding | Control | Effort |
|----------|---------|---------|--------|
| 1 | {title} | {ID} | {Low|Medium|High} |

## Tool Recommendations

{Stack-specific security tools to add to CI/CD}
```

### Step 4: Offer to Fix

If `--fix` is specified, apply safe remediations automatically:
- Only fix issues with clear, non-breaking solutions
- Never change business logic
- Always show the diff before applying

Otherwise, offer: "Want me to fix any of these? Specify finding numbers."

## Important Rules

- NEVER run actual vulnerability scanners without user permission -- describe what should be run
- Critical = immediate assessment failure; High = likely failure; Medium = assessor flag; Low = best practice
- Map EVERY finding to at least one CMMC control ID
- For L1, focus on the 17 controls only -- don't overwhelm with L2 findings unless asked
- Do not report theoretical vulnerabilities -- only report issues with evidence in the code
- Keep remediation code examples minimal and correct
- Flag if the project has NO security scanning in CI -- that's itself a finding (SI.L1-3.14.1)
