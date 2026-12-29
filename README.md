<a href="https://shakthihs07-shs.github.io/"><img src="img/banner.png" alt="Shakthi Hassan Sangameshwara: Cybersecurity, GRC and Identity and Access Management, Berlin" width="100%"></a>

<p>
  <a href="https://shakthihs07-shs.github.io/ids-demo/soc/"><img src="img/btn-soc.png" alt="Open the live SOC" height="46"></a>&nbsp;
  <a href="https://shakthihs07-shs.github.io/"><img src="img/btn-portfolio.png" alt="Portfolio" height="46"></a>&nbsp;
  <a href="https://www.linkedin.com/in/shakthi-hassan-sangameshwara"><img src="img/btn-linkedin.png" alt="LinkedIn" height="46"></a>
</p>

**I build security systems, run them against real attacks, and measure them honestly, including where they fail.** MSc Cybersecurity (IU Berlin) with 1.5+ years in IT operations and security compliance.

**Open to** information security GRC and compliance, IT audit, IAM and junior SOC roles in **Germany, the DACH region and India**. Based in Berlin with a residence permit; no sponsorship needed in Germany. English (fluent), German (A2, learning).

<table>
<tr>
<td align="center" valign="top" width="25%"><h3>100,000+</h3>real attack events a day (December 2026)</td>
<td align="center" valign="top" width="25%"><h3>93</h3>ISO 27001 Annex A controls assessed</td>
<td align="center" valign="top" width="25%"><h3>235</h3>automated tests, run in CI</td>
<td align="center" valign="top" width="25%"><h3>11</h3>real incidents written up</td>
</tr>
</table>

## Where to look, by role

| If you are hiring for… | Look at | Start here |
|---|---|---|
| **GRC / compliance / IT audit** | ISO 27001 SoA and risk register, GDPR record of processing, EU AI Act and NIS2 notes, an internal audit with findings, daily control checks | [Evidence pack](https://github.com/shakthihs07-shs/ai-ids-iso27001/blob/main/docs/06_grc_evidence_pack.md) · [Live compliance dashboard](https://shakthihs07-shs.github.io/live-compliance/) · [Company defence lab, mapped to ISO 27001](https://github.com/shakthihs07-shs/company-defence-lab/blob/main/docs/iso27001.md) |
| **SOC / detection** | Sigma rules mapped to ATT&CK, incident pipeline, honest ML results, AI triage with injection defences | [Rules](https://github.com/shakthihs07-shs/ai-ids-iso27001/tree/main/honeypot/soc/rules) · [SOC design](https://github.com/shakthihs07-shs/ai-ids-iso27001/blob/main/docs/10_live_soc_and_ai_analyst.md) |
| **Security engineering** | Hardened containers, firewall rules, CI with 235 tests, a watchdog and monitoring, outages documented | [Honeypot](https://github.com/shakthihs07-shs/ai-ids-iso27001/tree/main/honeypot) · [Agent permission auditor](https://github.com/shakthihs07-shs/mcp-permission-auditor) · [Agent tool gateway](https://github.com/shakthihs07-shs/agent-tool-gateway) · [AI security projects](https://github.com/shakthihs07-shs/ai-security-projects) · [Read-only agent](https://github.com/shakthihs07-shs/read-only-agent) · [Company defence lab](https://github.com/shakthihs07-shs/company-defence-lab) |
| **IAM / IT operations** | Experience with Okta, Microsoft Entra ID, Intune, Jamf, SSO/MFA/SCIM, GPO and endpoint automation | [Joiner-mover-leaver automation](https://github.com/shakthihs07-shs/entra-jml-automation), [device compliance baseline](https://github.com/shakthihs07-shs/intune-compliance-baseline), experience below, and [LinkedIn](https://www.linkedin.com/in/shakthi-hassan-sangameshwara) |

## One live system, attacked every day

An internet-facing honeypot receives real attacks. Around it I built what a security team builds. Click a picture to open the real thing.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://shakthihs07-shs.github.io/ids-demo/soc/"><img src="img/soc.jpg" alt="Live SOC console with an incident queue rated by severity" width="100%"></a>
<h3>Live SOC console</h3>
<p>Incidents rated by severity and mapped to MITRE ATT&amp;CK, each with a timeline, a recommended response and an AI analyst's note.</p>
<p><b><a href="https://shakthihs07-shs.github.io/ids-demo/soc/">Open the console</a> &nbsp;·&nbsp; <a href="https://github.com/shakthihs07-shs/ai-ids-iso27001/blob/main/docs/10_live_soc_and_ai_analyst.md">Design</a></b></p>

</td>
<td width="50%" valign="top">
<a href="https://shakthihs07-shs.github.io/ids-demo/tracker/"><img src="img/tracker.jpg" alt="Live attack tracker with a chart of attacks per hour" width="100%"></a>
<h3>Live attack tracker</h3>
<p>Attacks as they happen: countries, targeted services, usernames and web paths tried.</p>
<p><b><a href="https://shakthihs07-shs.github.io/ids-demo/tracker/">Open the tracker</a> &nbsp;·&nbsp; <a href="https://github.com/shakthihs07-shs/ai-ids-iso27001/tree/main/honeypot">Code</a></b></p>

</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://shakthihs07-shs.github.io/ids-demo/live/"><img src="img/detector.jpg" alt="Machine-learning detector sorting network flows into alert, review and allow" width="100%"></a>
<h3>Live ML detector</h3>
<p>A machine-learning intrusion detector that scores network flows in your browser.</p>
<p><b><a href="https://shakthihs07-shs.github.io/ids-demo/live/">Run it</a> &nbsp;·&nbsp; <a href="https://shakthihs07-shs.github.io/ids-demo/">Results dashboard</a></b></p>

</td>
<td width="50%" valign="top">
<a href="https://github.com/shakthihs07-shs/ai-ids-iso27001"><img src="img/system.png" alt="How it fits together: the honeypot and the ML detector in shadow mode feed 13 Sigma detection rules, which create incidents with severity and ATT&amp;CK techniques; a read-only, advisory AI analyst adds notes; everything appears in the SOC console" width="100%"></a>
<h3>How it fits together</h3>
<p>A security team in miniature: detection, incident triage and ISO 27001 governance, all open source with 235 automated tests.</p>
<p><b>What is not done:</b> the AI analyst is advisory, it is one VM and one operator, and its agreement with a human reviewer is still being measured.</p>
<p><b><a href="https://github.com/shakthihs07-shs/ai-ids-iso27001">Read the source code</a></b></p>
</td>
</tr>
</table>

### Numbers that hold up

| Claim | Evidence |
|---|---|
| Lab accuracy overstates reality: F1 **99.9% → 79.6%** on attack types the model never saw | [Results](https://github.com/shakthihs07-shs/ai-ids-iso27001#key-results) |
| A hybrid anomaly layer raised detection of unseen attacks from **3.2% to 73.6%** (5.1% false positives) | [Results](https://github.com/shakthihs07-shs/ai-ids-iso27001#key-results) |
| **93** ISO 27001 Annex A controls assessed, each with evidence a test checks | [Statement of Applicability](https://github.com/shakthihs07-shs/ai-ids-iso27001/blob/main/docs/06_grc_evidence_pack.md) |
| **16** risks for the live service, each traced to the controls that treat it | [Risk assessment](https://github.com/shakthihs07-shs/ai-ids-iso27001/blob/main/docs/08_live_service_risk_assessment.md) |
| An **internal audit** with real findings and corrective actions | [Audit report](https://github.com/shakthihs07-shs/ai-ids-iso27001/blob/main/docs/07_internal_audit_2026-11.md) |
| **11 real incidents** with root cause, fix and regression test, including outages I caused | [Incident register](https://github.com/shakthihs07-shs/ai-ids-iso27001/blob/main/docs/06_grc_evidence_pack.md#6-incident-management) |
| An AI agent designed so that **a fully hijacked model cannot do harm** (read-only, fixed-choice tools; tested) | [Design and AI risk assessment](https://github.com/shakthihs07-shs/ai-ids-iso27001/blob/main/docs/10_live_soc_and_ai_analyst.md) |

## Ten ISO 27001 controls, checked every day

<table>
<tr>
<td width="50%" valign="top">
<a href="https://shakthihs07-shs.github.io/live-compliance/"><img src="img/compliance.jpg" alt="Live compliance dashboard: 10 of 10 controls pass everywhere they apply, with no open findings, on 24 December 2026" width="100%"></a>
</td>
<td width="50%" valign="top">
<h3>Live compliance platform</h3>
<p>Tests the honeypot server and my public code repositories, including its own. Each failure becomes a finding with an owner and a deadline, and closes only when a later check passes.</p>
<p>Its first checks found <b>13 gaps in my own repositories</b>. I fixed them the same day.</p>
<p><b><a href="https://shakthihs07-shs.github.io/live-compliance/">Open the dashboard</a> &nbsp;·&nbsp; <a href="https://github.com/shakthihs07-shs/live-compliance">Code</a></b></p>
<p><sub><b>Limits:</b> it sees only what an outsider can see, and passing a check does not mean the whole ISO control is met.</sub></p>
</td>
</tr>
</table>

## Assume the AI agent is already hijacked

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/shakthihs07-shs/agent-tool-gateway"><img src="img/gateway.png" alt="605 benchmark attacks by a hijacked agent: 605 succeed without the gateway, 0 with nothing approved in advance, 21 with an address book; 37 to 48 of 97 normal tasks need no approval" width="100%"></a>
</td>
<td width="50%" valign="top">
<h3>Agent tool gateway</h3>
<p>A security gateway between an AI agent and its tools. Once the agent has read untrusted content, any action the policy does not cover waits for a person.</p>
<p>Measured on the public AgentDojo benchmark, including what it costs: <b>many normal tasks need an approval</b>.</p>
<p><b><a href="https://github.com/shakthihs07-shs/agent-tool-gateway">Code and full results</a></b></p>
<p><sub><b>Limits:</b> scripted attacks, not yet tried with a real AI model. The result assumes a person refuses the attack when asked, and similar gateways exist.</sub></p>
</td>
</tr>
</table>

## Break the AI, fix it, attack it again

Three small projects, two of them on a real language model running locally. The same attacks, measured before and after:

| | Before | After the fixes |
|---|---|---|
| Chatbot: prompt injection attempts that work | 33 of 57 | 0 of 57 (18 with better instructions only) |
| Command agent: attack tasks that reach a secret | 13 of 21 | 0 of 21, every blocked try logged |
| Model scanner: a poisoned model file | runs its code when opened | found without opening it |

What worked was limiting what the AI gets and what it can do, not telling it to behave. The scanner also checked the **1,000 most downloaded models on Hugging Face**: no malicious code, but 78 contain files that can run code and offer no safetensors version.

<p><b><a href="https://github.com/shakthihs07-shs/ai-security-projects">Code and all results</a> &nbsp;·&nbsp; <a href="https://github.com/shakthihs07-shs/ai-security-projects/blob/main/2-model-scanner/SURVEY.md">The 1,000-model scan</a></b></p>

<sub><b>Limits:</b> the attack numbers come from one small model, attacks I wrote myself, three runs each and fictional data; they compare before and after. The scan opened only files that can carry code, and 21 of the 1,000 models were locked.</sub>

## Defend a small company, end to end

A fictional 25-person company &mdash; file server, staff portal, logins and Wazuh monitoring &mdash; attacked in one scripted run, then hardened. The same attack, measured before and after:

| Attacker step | Weak settings | After hardening |
|---|---|---|
| Portal login with a stolen password | got in | stopped at the second factor |
| Targeted password guessing | got in | account locked out |
| SSH with the same password | refused | refused |
| Ransomware-style rename of 15 files | 15 renamed | 15 renamed (still) |

Multi-factor login does not cover the file share, so the files there were still renamed: folder permissions keep that to one folder, and a backup restored all 15. In a separate, deliberately slow run on 40 files, an automatic response disabled the account after 13 were renamed and 27 stayed intact. Controls mapped to ISO 27001:2022.

<p><b><a href="https://github.com/shakthihs07-shs/company-defence-lab">Code and full write-up</a></b></p>

<sub><b>Limits:</b> fictional data in an isolated lab. The automatic response reduces damage rather than preventing it, and locks out the real user until re-enabled.</sub>

## Four tools for identity, devices and AI agents

The panels show real output from the tools, on fictional data.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/shakthihs07-shs/entra-jml-automation"><img src="img/jml.png" alt="Sample dry run for a leaver: disable account, revoke sessions and remove 3 access groups are planned; the mail group needs a person" width="100%"></a>
<h3>Joiner-mover-leaver automation</h3>
<p>An HR file drives Entra ID account creation, role-based group changes and offboarding. Dry run by default, with an access review mapped to ISO 27001 A.5.15 to A.5.18.</p>
<p><b><a href="https://github.com/shakthihs07-shs/entra-jml-automation">Code</a> &nbsp;·&nbsp; <a href="https://github.com/shakthihs07-shs/entra-jml-automation/blob/main/docs/sample-access-review.md">Sample access review</a></b></p>
<p><sub><b>Tested so far:</b> a real Entra test tenant with fictional people: <a href="https://github.com/shakthihs07-shs/entra-jml-automation/blob/main/docs/live-access-review.md">22 of 22 changes succeeded</a>. Not a production deployment.</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/shakthihs07-shs/intune-compliance-baseline"><img src="img/baseline.png" alt="Sample compliance result: 1 of 3 devices passes every check" width="100%"></a>
<h3>Device compliance baseline</h3>
<p>One ISO 27001-mapped baseline generates Intune policies for Windows and macOS, and a gap report from read-only device checks.</p>
<p><b><a href="https://github.com/shakthihs07-shs/intune-compliance-baseline">Code</a> &nbsp;·&nbsp; <a href="https://github.com/shakthihs07-shs/intune-compliance-baseline/blob/main/docs/sample-report.md">Sample gap report</a></b></p>
<p><sub><b>Tested so far:</b> a real Windows laptop and a GitHub-hosted Mac; policies checked against Microsoft's published definitions. Not yet tried on an Intune tenant.</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/shakthihs07-shs/mcp-permission-auditor"><img src="img/auditor.png" alt="Sample audit: 8 high and 3 medium findings, including a plaintext secret and pre-approved commands" width="100%"></a>
<h3>AI agent and MCP permission auditor</h3>
<p>Audits agent configs, MCP server code and tool descriptions for excess access, unsafe code and prompt injection, mapped to the OWASP Agentic Top 10.</p>
<p><b><a href="https://github.com/shakthihs07-shs/mcp-permission-auditor">Code</a> &nbsp;·&nbsp; <a href="https://github.com/shakthihs07-shs/mcp-permission-auditor/blob/main/docs/sample-report.md">Sample audit</a></b></p>
<p><sub><b>Tested so far:</b> fictional samples and the <a href="https://github.com/shakthihs07-shs/mcp-permission-auditor/blob/main/docs/real-servers.md">official MCP servers</a>, where it noticed 6 of 13 safety checks removed from a copy. It finds common patterns, not every injection.</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/shakthihs07-shs/read-only-agent"><img src="img/agent.png" alt="Attack results: 9 of 9 scripted attacks contained" width="100%"></a>
<h3>Read-only AI agent</h3>
<p>A security analyst agent limited in code so that even a hijacked model cannot write or delete anything.</p>
<p><b><a href="https://github.com/shakthihs07-shs/read-only-agent">Code</a> &nbsp;·&nbsp; <a href="https://github.com/shakthihs07-shs/read-only-agent/blob/main/docs/attack-results.md">Attack results</a></b></p>
<p><sub><b>Tested so far:</b> a simulated hijacked model on every push, and <a href="https://github.com/shakthihs07-shs/read-only-agent/blob/main/docs/live-run.md">two live runs with a real Claude model</a> on fictional data. It noticed the injected instruction and changed nothing.</sub></p>
</td>
</tr>
</table>

## Experience and education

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
