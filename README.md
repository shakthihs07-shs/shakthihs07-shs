<p align="center"><img src="banner.svg" alt="Shakthi Hassan Sangameshwara: cybersecurity, GRC and identity and access" width="100%"></p>

<p align="center">
  <a href="https://shakthihs07-shs.github.io/"><img alt="Portfolio" src="https://img.shields.io/badge/portfolio-website-0b6bcb"></a>
  <a href="https://www.linkedin.com/in/shakthi-hassan-sangameshwara"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-connect-0A66C2?logo=linkedin&logoColor=white"></a>
  <a href="https://shakthihs07-shs.github.io/ids-demo/soc/"><img alt="Live SOC console" src="https://img.shields.io/badge/live-SOC%20console-2ea44f"></a>
  <a href="https://shakthihs07-shs.github.io/ids-demo/tracker/"><img alt="Live attack tracker" src="https://img.shields.io/badge/live-attack%20tracker-2ea44f"></a>
  <img alt="Location" src="https://img.shields.io/badge/Berlin-Germany-555555">
</p>

## Hi, I'm Shakthi

MSc Cybersecurity (IU Berlin) with 1.5+ years in IT operations and security compliance: I supported SOC 2 and ISO 27001 audits with zero findings, managed identity and endpoints for 200+ users, and automated the repetitive parts.
Outside work I build security systems and **measure them honestly**, including where they fail.

**Open to:** Information security GRC and compliance · IT audit · IAM · junior SOC roles, in **Germany / DACH** (Berlin-based).
**Work authorisation:** residence permit (Germany), no sponsorship needed. **Languages:** English (fluent), German (A2, learning).

---

## Featured project: a live SOC, not a screenshot

An internet-facing honeypot receives real attacks (**over 100,000 events a day**). Around it I built what a security team builds: detection, incident triage with an AI analyst, and the ISO 27001 governance, all tested and open source.

| Open it | What you will see |
|---|---|
| **[Live SOC console](https://shakthihs07-shs.github.io/ids-demo/soc/)** | Incidents rated by severity, mapped to MITRE ATT&CK, each with a timeline, recommended response and an AI analyst's note |
| **[Live attack tracker](https://shakthihs07-shs.github.io/ids-demo/tracker/)** | Attacks as they happen: countries, targeted services, usernames and web paths tried |
| **[Live ML detector](https://shakthihs07-shs.github.io/ids-demo/live/)** | A machine-learning intrusion detector scoring network flows in your browser |
| **[Results dashboard](https://shakthihs07-shs.github.io/ids-demo/)** | Model comparison, ATT&CK coverage, risk register |
| **[Source code](https://github.com/shakthihs07-shs/ai-ids-iso27001)** | Everything, with 235 automated tests and CI |

```mermaid
flowchart LR
  H["Honeypot<br/>real attacks"] --> D["13 Sigma<br/>detection rules"]
  M["ML detector<br/>(shadow mode)"] --> D
  D --> I["Incidents<br/>severity + ATT&CK"]
  I --> A["AI analyst<br/>read-only, advisory"]
  I --> C["SOC console"]
  A --> C
  G["ISO 27001 pack<br/>risks, audit, GDPR"] -.governs.- D
```

**Numbers that hold up** (all from the repository, not from marketing):

| Claim | Evidence |
|---|---|
| Lab accuracy overstates reality: F1 **99.9% → 79.6%** on attack types the model never saw | [Results](https://github.com/shakthihs07-shs/ai-ids-iso27001#key-results) |
| A hybrid anomaly layer raised detection of unseen attacks from **3.2% to 73.6%** (5.1% false positives) | [Results](https://github.com/shakthihs07-shs/ai-ids-iso27001#key-results) |
| **93** ISO 27001 Annex A controls assessed, each with evidence a test checks | [Statement of Applicability](https://github.com/shakthihs07-shs/ai-ids-iso27001/blob/main/docs/06_grc_evidence_pack.md) |
| **16** risks for the live service, each traced to the controls that treat it | [Risk assessment](https://github.com/shakthihs07-shs/ai-ids-iso27001/blob/main/docs/08_live_service_risk_assessment.md) |
| An **internal audit** with real findings and corrective actions | [Audit report](https://github.com/shakthihs07-shs/ai-ids-iso27001/blob/main/docs/07_internal_audit_2026-11.md) |
| **11 real incidents** with root cause, fix and regression test, including outages I caused | [Incident register](https://github.com/shakthihs07-shs/ai-ids-iso27001/blob/main/docs/06_grc_evidence_pack.md#6-incident-management) |
| An AI agent designed so that **a fully hijacked model cannot do harm** (read-only, fixed-choice tools; tested) | [Design and AI risk assessment](https://github.com/shakthihs07-shs/ai-ids-iso27001/blob/main/docs/10_live_soc_and_ai_analyst.md) |

> I say what is not done: the AI analyst is advisory, one VM and one operator, and its agreement with a human reviewer is still being measured.

---

## More projects

| Project | What it does | Tested how |
|---|---|---|
| **[Joiner-mover-leaver automation](https://github.com/shakthihs07-shs/entra-jml-automation)** | An HR file drives Entra ID account creation, role-based group changes and offboarding, with a dry run by default and an [access review](https://github.com/shakthihs07-shs/entra-jml-automation/blob/main/docs/sample-access-review.md) mapped to ISO 27001 A.5.15 to A.5.18 | Mocked Microsoft Graph calls; not yet run on a live tenant |
| **[Device compliance baseline](https://github.com/shakthihs07-shs/intune-compliance-baseline)** | One ISO 27001-mapped baseline generates Intune policies for Windows and macOS and a [gap report](https://github.com/shakthihs07-shs/intune-compliance-baseline/blob/main/docs/sample-report.md) | Checks run on a real Windows laptop and a GitHub-hosted Mac; not yet tried on an Intune tenant |
| **[AI agent and MCP permission auditor](https://github.com/shakthihs07-shs/mcp-permission-auditor)** | Flags secrets, excessive access and unpinned packages in agent configs, mapped to the OWASP Agentic Top 10 ([sample report](https://github.com/shakthihs07-shs/mcp-permission-auditor/blob/main/docs/sample-report.md)) | Fictional configs; checks configuration only |
| **[Read-only AI agent](https://github.com/shakthihs07-shs/read-only-agent)** | A security analyst agent limited in code so that even a hijacked model cannot write or delete anything ([attack results](https://github.com/shakthihs07-shs/read-only-agent/blob/main/docs/attack-results.md)) | A simulated hijacked model on every push; not yet run with a real model |

---

## Where to look, by role

| If you are hiring for… | Look at | Start here |
|---|---|---|
| **GRC / compliance / IT audit** | ISO 27001 SoA and risk register, GDPR record of processing, EU AI Act and NIS2 notes, an internal audit with findings | [Evidence pack](https://github.com/shakthihs07-shs/ai-ids-iso27001/blob/main/docs/06_grc_evidence_pack.md) |
| **SOC / detection** | Sigma rules mapped to ATT&CK, incident pipeline, honest ML results, AI triage with injection defences | [Rules](https://github.com/shakthihs07-shs/ai-ids-iso27001/tree/main/honeypot/soc/rules) · [SOC design](https://github.com/shakthihs07-shs/ai-ids-iso27001/blob/main/docs/10_live_soc_and_ai_analyst.md) |
| **Security engineering** | Hardened containers, firewall rules, CI with 235 tests, a watchdog and monitoring, outages documented | [Honeypot](https://github.com/shakthihs07-shs/ai-ids-iso27001/tree/main/honeypot) · [Agent permission auditor](https://github.com/shakthihs07-shs/mcp-permission-auditor) · [Read-only agent](https://github.com/shakthihs07-shs/read-only-agent) |
| **IAM / IT operations** | Experience with Okta, Microsoft Entra ID, Intune, Jamf, SSO/MFA/SCIM, GPO and endpoint automation | [Joiner-mover-leaver automation](https://github.com/shakthihs07-shs/entra-jml-automation), [device compliance baseline](https://github.com/shakthihs07-shs/intune-compliance-baseline), experience below, and [LinkedIn](https://www.linkedin.com/in/shakthi-hassan-sangameshwara) |

---

## Experience

- **Junior IT Operations Engineer, Pi Square Technology** (Bengaluru, 2023): managed a corporate network and 200+ endpoints; identity with Okta and Microsoft Entra ID (SSO, MFA, SCIM, RBAC, Conditional Access); MDM with Intune and Jamf, **30% faster resolution**; Bash/PowerShell/GPO automation, **10 hours a week reclaimed**, 100% compliance; supported SOC 2 and ISO 27001 audits with **zero findings**.
- **Cybersecurity Development Intern, MTEM Associates** (2022): incident monitoring and escalation, secure onboarding with MFA, automotive protocols (CAN, UDS) and basic security testing.
- **MSc Cybersecurity**, IU International University of Applied Sciences, Berlin (2024 to 2026). **B.E. Computer Science**, Malnad College of Engineering (2019 to 2023).

**Certifications:** CompTIA Security+ · AWS Certified Cloud Practitioner · Google Cybersecurity Professional Certificate · ISO 27001 Foundation *(in progress)*

## Skills

| Area | |
|---|---|
| **GRC** | ISO 27001 / 27005, GDPR (DSGVO), NIS2, NIST CSF, risk assessment, audit preparation, BSI IT-Grundschutz *(learning)* |
| **Security engineering** | MITRE ATT&CK, Sigma, intrusion detection, OWASP Top 10, secure SDLC, container and system hardening |
| **Identity & endpoints** | Okta, Microsoft Entra ID, Intune, Jamf Pro, JumpCloud, Cloudflare Zero Trust |
| **Build** | Python (FastAPI), Bash, PowerShell, Docker, GitHub Actions, LLM API integration |

<sub>This page's source: [shakthihs07-shs/shakthihs07-shs](https://github.com/shakthihs07-shs/shakthihs07-shs).</sub>
