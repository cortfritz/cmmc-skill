---
title: CMMC Model v2.0 Reference
version: "2.0"
type: reference
sources:
  - https://dodcio.defense.gov/cmmc/about/
  - https://www.acq.osd.mil/cmmc/model.html
  - https://www.federalregister.gov/documents/2024/10/15/2024-22905/cybersecurity-maturity-model-certification-cmmc-program
  - https://www.ecfr.gov/current/title-32/subtitle-A/chapter-I/subchapter-M/part-170
  - https://www.nist.gov/publications/protecting-controlled-unclassified-information-nonfederal-systems-and-organizations (SP 800-171 r2)
  - https://www.nist.gov/publications/enhanced-security-requirements-protecting-controlled-unclassified-information (SP 800-172)
last_updated: 2026-04-14
status: final-rule-published
---

# CMMC Model v2.0 -- Cybersecurity Maturity Model Certification

## Overview

CMMC (Cybersecurity Maturity Model Certification) is a DoD program that verifies defense contractors implement required cybersecurity practices to protect Federal Contract Information (FCI) and Controlled Unclassified Information (CUI). The program adds a verification component to existing DFARS cybersecurity requirements that previously relied on self-attestation alone.

CMMC v2.0 replaced v1.0 in November 2021. The final rule was published in the Federal Register on October 15, 2024, codified at 32 CFR Part 170, with an effective date of December 16, 2024.

## What Changed from CMMC v1.0 to v2.0

| Aspect | v1.0 | v2.0 |
|--------|------|------|
| Levels | 5 levels | 3 levels |
| Practices | 171 practices (included DoD-unique) | Aligned directly to NIST standards |
| Processes/maturity | Required process maturity | Eliminated process maturity requirements |
| Assessment | All third-party | Self-assessment allowed for Level 1 and some Level 2 |
| POAMs | Not permitted | Permitted under specific conditions (Levels 2-3) |
| Cost | Higher compliance burden | Reduced cost, especially for small businesses |
| Unique practices | 20 DoD-unique practices | Zero -- purely NIST-aligned |

Key simplification: v2.0 eliminated the 20 DoD-unique practices and 5 process maturity requirements from v1.0, aligning each level directly to existing federal standards.

## The Three Levels

### Level 1 -- Foundational

| Attribute | Detail |
|-----------|--------|
| Objective | Protect Federal Contract Information (FCI) |
| Standard | FAR 52.204-21 (Basic Safeguarding of Covered Contractor Information Systems) |
| Practices | 17 practices across 6 domains |
| Assessment | Annual self-assessment |
| Assessor | Organization Seeking Certification (OSC) |
| SPRS submission | Required -- affirmation posted to SPRS |
| POAMs | NOT permitted -- all 17 practices must be met |
| Applies to | All contractors handling FCI |

#### Level 1 Domains and Practice Count

| Domain | Practices |
|--------|-----------|
| Access Control (AC) | 4 |
| Identification and Authentication (IA) | 2 |
| Media Protection (MP) | 1 |
| Physical Protection (PE) | 4 |
| System and Communications Protection (SC) | 2 |
| System and Information Integrity (SI) | 4 |
| **Total** | **17** |

#### Level 1 Practices (FAR 52.204-21)

These 17 practices represent basic cyber hygiene:

1. **AC.L1-b.1.i** -- Limit system access to authorized users, processes acting on behalf of authorized users, and devices
2. **AC.L1-b.1.ii** -- Limit system access to the types of transactions and functions that authorized users are permitted to execute
3. **AC.L1-b.1.iii** -- Verify and control/limit connections to and use of external information systems
4. **AC.L1-b.1.iv** -- Control information posted or processed on publicly accessible information systems
5. **IA.L1-b.1.v** -- Identify information system users, processes acting on behalf of users, or devices
6. **IA.L1-b.1.vi** -- Authenticate (or verify) the identities of users, processes, or devices as a prerequisite to allowing access
7. **MP.L1-b.1.vii** -- Sanitize or destroy information system media containing FCI before disposal or release for reuse
8. **PE.L1-b.1.viii** -- Limit physical access to organizational information systems, equipment, and the respective operating environments to authorized individuals
9. **PE.L1-b.1.ix** -- Escort visitors and monitor visitor activity
10. **PE.L1-b.1.x** -- Maintain audit logs of physical access
11. **PE.L1-b.1.xi** -- Control and manage physical access devices
12. **SC.L1-b.1.xii** -- Monitor, control, and protect communications at the external boundaries and key internal boundaries of information systems
13. **SC.L1-b.1.xiii** -- Implement subnetworks for publicly accessible system components that are physically or logically separated from internal networks
14. **SI.L1-b.1.xiv** -- Identify, report, and correct information and information system flaws in a timely manner
15. **SI.L1-b.1.xv** -- Provide protection from malicious code at appropriate locations within organizational information systems
16. **SI.L1-b.1.xvi** -- Update malicious code protection mechanisms when new releases are available
17. **SI.L1-b.1.xvii** -- Perform periodic scans of the information system and real-time scans of files from external sources as files are downloaded, opened, or executed

### Level 2 -- Advanced

| Attribute | Detail |
|-----------|--------|
| Objective | Protect Controlled Unclassified Information (CUI) |
| Standard | NIST SP 800-171 Rev 2 (110 security requirements) |
| Practices | 110 practices across 14 domains |
| Assessment | Triennial C3PAO assessment OR annual self-assessment (depends on contract) |
| Assessor | C3PAO (certified third-party) or OSC (self) |
| SPRS submission | Required -- score and affirmation posted to SPRS |
| POAMs | Permitted with conditions (see POAM Rules below) |
| Applies to | Contractors handling CUI |

#### Level 2 Assessment Types

The DoD determines which type applies per contract:

- **Level 2 (C3PAO)**: Triennial assessment by an accredited C3PAO. Required for contracts involving CUI critical to national security. This is the more common path.
- **Level 2 (Self)**: Annual self-assessment by the OSC. Permitted for contracts involving CUI not critical to national security. Less common.

#### Level 2 Domains (NIST 800-171 r2 Families)

| Domain | Abbr | Practices |
|--------|------|-----------|
| Access Control | AC | 22 |
| Awareness and Training | AT | 3 |
| Audit and Accountability | AU | 9 |
| Configuration Management | CM | 9 |
| Identification and Authentication | IA | 11 |
| Incident Response | IR | 3 |
| Maintenance | MA | 6 |
| Media Protection | MP | 9 |
| Personnel Security | PS | 2 |
| Physical Protection | PE | 6 |
| Risk Assessment | RA | 3 |
| Security Assessment | CA | 4 |
| System and Communications Protection | SC | 16 |
| System and Information Integrity | SI | 7 |
| **Total** | | **110** |

### Level 3 -- Expert

| Attribute | Detail |
|-----------|--------|
| Objective | Enhanced protection of CUI against advanced persistent threats (APTs) |
| Standard | NIST SP 800-172 (selected requirements beyond 800-171) |
| Practices | 24 selected practices from NIST 800-172, in addition to all 110 Level 2 practices (134 total) |
| Assessment | Triennial government-led assessment |
| Assessor | DIBCAC (Defense Industrial Base Cybersecurity Assessment Center) |
| SPRS submission | Required |
| POAMs | Permitted with conditions (see POAM Rules below) |
| Prerequisite | Must first achieve Level 2 (C3PAO) certification |
| Applies to | Highest-priority CUI programs with APT risk |

#### Level 3 Additional Requirements (from NIST 800-172)

The 24 selected 800-172 requirements span these domains:

- Access Control (AC)
- Audit and Accountability (AU)
- Configuration Management (CM)
- Identification and Authentication (IA)
- Incident Response (IR)
- Personnel Security (PS)
- Risk Assessment (RA)
- Security Assessment (CA)
- System and Communications Protection (SC)
- System and Information Integrity (SI)

These emphasize: dual authorization, security operations center (SOC), threat hunting, system resilience, and advanced monitoring.

## Assessment Framework

### Assessment Types Summary

| Level | Assessment Type | Frequency | Assessor | Validity |
|-------|----------------|-----------|----------|----------|
| Level 1 | Self-assessment | Annual | OSC | 1 year |
| Level 2 (Self) | Self-assessment | Annual | OSC | 1 year |
| Level 2 (C3PAO) | Third-party assessment | Triennial | C3PAO | 3 years |
| Level 3 | Government-led assessment | Triennial | DIBCAC | 3 years |

### Assessment Process

1. **Preparation**: OSC conducts gap analysis, implements controls, documents in System Security Plan (SSP)
2. **Scoping**: Define CMMC Assessment Scope, identify CUI/FCI boundaries and assets
3. **Assessment**: Assessor reviews evidence, interviews personnel, tests controls
4. **Scoring**: Each practice scored as MET, NOT MET, or NOT APPLICABLE
5. **Reporting**: Results submitted to CMMC eMASS; SPRS score updated
6. **Certification**: Conditional or Final certification status issued

### SPRS Scoring (Level 2)

- NIST 800-171 uses a scoring methodology with a maximum score of 110
- Each unimplemented requirement reduces the score by 1, 3, or 5 points depending on severity
- Minimum score can be as low as -203
- Score must be posted to SPRS (Supplier Performance Risk System) before contract award
- Self-assessments use the Basic Assessment methodology
- C3PAO assessments produce a Medium or High Assessment confidence level

## POAM (Plan of Action and Milestones) Rules

### General POAM Rules

- A POAM documents unmet practices with a plan and timeline to achieve compliance
- POAMs are NOT a permanent workaround -- they represent a time-limited remediation plan
- Closeout assessments verify POAM items are resolved

### POAM Rules by Level

| Level | POAMs Allowed? | Closeout Deadline | Max Open Items | Restrictions |
|-------|---------------|-------------------|----------------|--------------|
| Level 1 | NO | N/A | 0 | All 17 practices must be fully implemented |
| Level 2 | YES | 180 days from conditional certification | Limited | Cannot POAM certain high-weight practices (see below) |
| Level 3 | YES | 180 days from conditional certification | Limited | Cannot POAM certain high-weight practices |

### Practices That Cannot Be on a POAM (Level 2)

Certain critical practices must be fully implemented at the time of assessment and cannot be deferred via POAM. These include practices related to:

- FIPS-validated cryptography
- Multifactor authentication
- Incident reporting
- System security plans
- Other practices designated by DoD as non-deferrable

A conditional certification (with POAM) allows the contractor to receive contract awards but requires full remediation within 180 days, verified by a closeout assessment.

## Key Terminology

| Term | Definition |
|------|-----------|
| **FCI** | Federal Contract Information -- information not intended for public release, provided by or generated for the government under contract. Does not include simple transactional data (e.g., invoices). Protected at Level 1. |
| **CUI** | Controlled Unclassified Information -- information the government creates or possesses that a law, regulation, or policy requires safeguarding. Marked per 32 CFR Part 2002. Protected at Levels 2-3. |
| **OSC** | Organization Seeking Certification -- the defense contractor undergoing CMMC assessment |
| **C3PAO** | CMMC Third-Party Assessment Organization -- accredited by the Cyber AB to conduct Level 2 assessments |
| **CCA** | Certified CMMC Assessor -- individual authorized to perform CMMC assessments as part of a C3PAO team |
| **CCP** | Certified CMMC Professional -- entry-level CMMC certification for individuals |
| **DIBCAC** | Defense Industrial Base Cybersecurity Assessment Center -- the DoD organization that conducts Level 3 (and oversight) assessments |
| **Cyber AB** | The Cyber AB (formerly CMMC Accreditation Body) -- the sole authorized accreditation body for the CMMC ecosystem. Accredits C3PAOs and certifies assessors. |
| **SPRS** | Supplier Performance Risk System -- DoD system where contractors post self-assessment scores and affirmations. Contracting officers check SPRS before award. |
| **SSP** | System Security Plan -- documents how each NIST 800-171 requirement is implemented within the contractor's environment |
| **POAM** | Plan of Action and Milestones -- documents unmet requirements with remediation timeline |
| **eMASS** | Enterprise Mission Assurance Support Service -- DoD system for managing assessment results |
| **DIB** | Defense Industrial Base -- the network of companies that provide products/services to DoD |
| **DFARS** | Defense Federal Acquisition Regulation Supplement -- DoD-specific acquisition regulations (DFARS 252.204-7012 is the primary CUI clause) |
| **FAR** | Federal Acquisition Regulation -- government-wide acquisition rules (FAR 52.204-21 covers basic FCI safeguarding) |
| **GFE** | Government Furnished Equipment -- equipment provided by the government (excluded from CMMC scope) |
| **CUI Registry** | The National Archives maintains the authoritative CUI category list at https://www.archives.gov/cui |
| **Enclave** | A defined boundary of assets that process, store, or transmit CUI/FCI -- the assessment scope |
| **ESP** | External Service Provider -- a third-party providing services (e.g., MSP, MSSP, cloud) that processes, stores, or transmits CUI on behalf of the OSC |
| **FedRAMP** | Federal Risk and Authorization Management Program -- cloud services processing CUI must meet FedRAMP Moderate (or equivalent) baseline |

## Regulatory References

| Reference | Role in CMMC |
|-----------|-------------|
| **32 CFR Part 170** | The CMMC program rule -- defines levels, assessment requirements, and procedures |
| **48 CFR (DFARS)** | Contract clause rule -- adds CMMC requirements to DoD contracts via DFARS 252.204-7021 |
| **FAR 52.204-21** | Basic Safeguarding -- the 17 requirements that form Level 1 |
| **DFARS 252.204-7012** | Safeguarding Covered Defense Information -- the existing CUI clause (requires NIST 800-171) |
| **DFARS 252.204-7021** | CMMC Requirements -- the new DFARS clause that adds certification requirement to contracts |
| **NIST SP 800-171 r2** | The 110 security requirements for protecting CUI -- basis for Level 2 |
| **NIST SP 800-172** | Enhanced security requirements -- selected subset forms Level 3 additions |
| **NIST SP 800-171A** | Assessment procedures for 800-171 requirements -- used by C3PAOs |

## Effective Dates and Rollout Timeline

### Key Dates

| Date | Event |
|------|-------|
| January 2020 | CMMC v1.0 released |
| November 4, 2021 | CMMC v2.0 announced (streamlined from 5 to 3 levels) |
| December 26, 2023 | 32 CFR Part 170 proposed rule published |
| October 15, 2024 | 32 CFR Part 170 final rule published in Federal Register |
| December 16, 2024 | 32 CFR Part 170 effective date |
| 2025 | 48 CFR DFARS rule (contract clause) undergoing rulemaking |

### Phased Implementation (48 CFR / DFARS Clause)

CMMC requirements will appear in contracts in phases after the 48 CFR rule is finalized:

| Phase | Timing | Scope |
|-------|--------|-------|
| Phase 1 | Effective date of 48 CFR rule | Level 1 (self) and Level 2 (self) required in applicable contracts |
| Phase 2 | 1 year after Phase 1 | Level 2 (C3PAO) required in applicable contracts |
| Phase 3 | 2 years after Phase 1 | Level 3 (DIBCAC) required in applicable contracts |
| Phase 4 | 3 years after Phase 1 | Full implementation -- CMMC required in all applicable contracts including option periods |

The DoD retains discretion to include CMMC requirements in contracts before the phased schedule.

### Flow-Down to Subcontractors

- Prime contractors must flow down CMMC requirements to subcontractors who handle FCI or CUI
- Subcontractors must achieve the CMMC level appropriate to the information they handle
- Level 1 minimum for any subcontractor handling FCI
- Level 2 if subcontractor handles CUI

## Cloud and External Service Provider Requirements

- Cloud Service Providers (CSPs) storing/processing CUI must meet FedRAMP Moderate baseline (or equivalent per DFARS 252.204-7012)
- External Service Providers (ESPs) that process, store, or transmit CUI on behalf of the OSC are in scope for assessment
- The OSC is responsible for ensuring ESPs meet applicable requirements
- Managed Service Providers (MSPs) and Managed Security Service Providers (MSSPs) are common ESPs in the DIB

## Relationship Between Existing Requirements and CMMC

CMMC does not create new security requirements. It adds a verification mechanism:

```
Existing requirement          CMMC addition
--------------------          -------------
FAR 52.204-21        --->     Level 1 self-assessment + SPRS affirmation
DFARS 252.204-7012   --->     Level 2 assessment (self or C3PAO) + SPRS score
(APT programs)       --->     Level 3 DIBCAC assessment
```

Contractors already subject to DFARS 7012 should already be implementing NIST 800-171. CMMC adds the assessment and certification layer that was previously missing.
