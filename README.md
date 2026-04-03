# 🔐 Data Breach Incident Response Playbook
### Box Manufacturing × Cat (MSSP)

A data breach doesn't just expose data, it disrupts production schedules, 
triggers regulatory obligations, and erodes customer trust. This playbook 
gives Box Manufacturing a structured, repeatable framework for detecting, 
containing, and recovering from data breaches, with clear communication 
protocols between the internal team, production management, and external 
security consultant.

---

## Scenario Context

Box Manufacturing is a small cardboard manufacturing company without in-house 
security capabilities. Cat, a consultant at an external MSSP, oversees all 
security needs and serves as the primary point of contact for all technical 
incidents. Percy (CEO) is notified only when an incident is escalated, urgent, 
or unresolved after 48 hours.

---

## The Threat

A bulk export of customer and supplier records is flagged outside business 
hours. The activity traces back to a compromised internal account. Without 
a structured response, the containment window closes fast — and the 
regulatory clock starts immediately.

This playbook addresses three breach scenarios:

- **External attacks** — unauthorized access through compromised credentials, 
  brute force, or exploited vulnerabilities
- **Insider activity** — employees misusing access or sudden privilege escalations
- **Third-party exposure** — vendor notifications or supply chain compromises

---

## When to Activate This Playbook

| Trigger | Example |
|---|---|
| Unusual database activity | Large exports, unauthorized queries, off-hours access |
| Network anomalies | Data transfers to unknown servers, lateral movement |
| Insider activity | Privilege escalation, policy violations |
| Compliance triggers | Breach involving customer PII requiring regulatory notification |
| External alerts | Vendor-reported vulnerabilities or confirmed third-party exposure |

---

## Response Workflow

1. **Detect** — Identify the source IP (internal or external), affected 
   system, and data involved; cross-reference against known threat indicators
2. **Contain** — Isolate the affected database, block unauthorized IPs, 
   disable compromised accounts
3. **Investigate** — Analyze logs for brute force patterns, unauthorized 
   access, or data exfiltration; collect IoCs for Cat's forensic review
4. **Escalate** — Notify stakeholders based on severity, time of day, 
   and regulatory risk
5. **Eradicate & Recover** — Restore from secure backups, patch 
   vulnerabilities, enforce MFA and stricter access controls
6. **Review** — Conduct lessons learned; update detection rules and policies

---

## Escalation Framework

| Tier | Contact | Responsibility | Timeframe |
|---|---|---|---|
| Tier 1 | SOC Team | Detect, triage, initial containment | Immediate |
| Tier 2 | Cat, Dusty, Ned | Forensic investigation and containment | Within 2 hours |
| Tier 3 | Percy (CEO) | Executive decisions, regulatory reporting | Within 24 hours / After 48hrs unresolved |

> 🕐 **After-hours escalation:** Contact Cat via cell (902-4321). 
> Misha is available 9AM–5PM AST weekdays. Minka covers all after-hours 
> and weekend operational notifications.

---

## Stakeholders & Roles

| Stakeholder | Role | Trigger |
|---|---|---|
| SOC Team | Detect, contain, and assess the breach | Suspicious activity flagged |
| Cat (MSSP Consultant) | Receives all technical details; leads forensic analysis and remediation | All confirmed incidents |
| Dusty (Database Specialist) | Database investigation and restoration | Unauthorized queries or unusual exports |
| Ned (Network Administrator) | Network isolation and traffic analysis | External IP or lateral movement detected |
| Lucky (IT Support) | Endpoint management and support | Device or account compromise |
| Misha / Minka | Operational impact and production continuity | Production schedules affected |
| Percy (CEO) | Executive oversight and regulatory decisions | Escalated, urgent, or unresolved after 48 hours |

---

## Communication Protocol

**To Cat (Technical — Full Report)**
All incident details, IoCs, logs, forensic findings, and actionable 
remediation steps are sent directly to Cat for review and distribution.

**To Percy (Non-Technical — Executive Summary Only)**
A plain-language summary covering what happened, business impact, and 
current status. No technical detail. Triggered only on escalation or 
after 48 hours unresolved.

**To Misha / Minka (Operational Impact)**
Notification of any disruption to production systems or schedules, 
with expected resolution timeline.

---

## Compliance Alignment

| Framework | Application |
|---|---|
| NIST SP 800-61 | Incident response lifecycle structure |
| CCPA / PIPEDA | Customer data breach notification obligations |
| MITRE ATT&CK | Attack technique mapping and threat correlation |
| CISA Guidelines | Containment, remediation, and reporting standards |

> ⚠️ Breaches involving customer PII require regulatory notification. 
> Cat must be engaged immediately to assess reporting obligations.

---

## Artifacts & Outputs

- Data breach incident response workflow
- Escalation protocol with contact directory
- Technical incident report template (SOC → Cat)
- Executive summary template (SOC → Percy)
- Indicators of compromise (IoC) log for forensic handoff

> 📌 *Workflow diagram and communication templates coming soon.*
