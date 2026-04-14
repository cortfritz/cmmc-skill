# CMMC Compliance Skills for Claude Code

A Claude Code plugin that helps organizations achieve CMMC (Cybersecurity Maturity Model Certification) compliance. Supports both Level 1 (17 controls, FAR 52.204-21) and Level 2 (110 controls, NIST SP 800-171 Rev 2).

## Skills

| Skill | Description |
|-------|-------------|
| `/cmmc:plan` | Bootstrap a compliance plan for any project. Detects your stack, scans for existing controls, and generates a structured checklist. |
| `/cmmc:audit` | Scan codebase against CMMC controls and report compliance status. Works per-level, per-domain, or per-control. |
| `/cmmc:evidence` | Generate assessor-ready evidence artifacts for a specific control. Produces standalone documents with code excerpts and analysis. |
| `/cmmc:drift` | Detect drift between policy documents and actual code/configuration. Catches when docs claim something the code doesn't implement. |
| `/cmmc:scope` | Map the system authorization boundary -- all connections, services, data stores, and data flows. Generates PPSM lists. |
| `/cmmc:hardening` | Scan for CMMC-relevant security weaknesses with prioritized remediation mapped to control IDs. |
| `/cmmc:l1-ready` | Binary GO/NO-GO readiness check for Level 1 self-assessment. All 17 controls must pass. |
| `/cmmc:l2-prep` | Level 2 C3PAO assessment preparation. POAM management, organizational controls, artifact packaging. |

## Level 1 vs Level 2

| | Level 1 | Level 2 |
|---|---|---|
| Controls | 17 (FAR 52.204-21) | 110 (NIST SP 800-171 Rev 2) |
| Protects | Federal Contract Information (FCI) | Controlled Unclassified Information (CUI) |
| Assessment | Annual self-assessment | C3PAO third-party audit |
| POAMs | Not allowed | Allowed (180-day closeout) |
| Focus | Technical controls | Technical + organizational |

## Installation

Install as a Claude Code plugin:

```bash
claude plugin add cortfritz/cmmc-skill
```

Or clone locally and add as a project plugin:

```bash
git clone https://github.com/cortfritz/cmmc-skill.git
# Add to .claude/plugins/ in your project
```

## Quick Start

```
# Start with a compliance plan
/cmmc:plan --level 1

# Check current status
/cmmc:audit --level 1

# Generate evidence for a specific control
/cmmc:evidence AC.L1-3.1.1

# Final readiness check
/cmmc:l1-ready
```

## Reference Materials

The `references/` directory contains markdown versions of:

- **FAR 52.204-21** -- Basic Safeguarding of Covered Contractor Information Systems (Level 1 basis)
- **NIST SP 800-171 Rev 2** -- Protecting CUI in Nonfederal Systems (Level 2 basis)
- **CMMC Model v2.0** -- Model overview, assessment types, terminology

These are loaded on demand by skills when control text is needed.

## Framework Support

The skills are framework-agnostic at the control level (CMMC requirements are the same regardless of tech stack). Detection patterns are included for:

- Elixir/Phoenix
- Ruby on Rails
- Python/Django
- Node.js/Express
- Java/Spring Boot
- Go
- .NET

## What This Plugin Does NOT Do

- Replace a qualified security professional or C3PAO assessor
- Submit SPRS scores or interact with government systems
- Assess physical security, personnel procedures, or training (flags these for human action)
- Guarantee compliance -- it finds evidence and gaps, humans make the compliance determination

## License

MIT
