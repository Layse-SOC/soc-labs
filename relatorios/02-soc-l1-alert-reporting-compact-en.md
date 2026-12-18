# 🛡️ SOC L1 — Alert Reporting & Escalation | LAB-2026-002

![TryHackMe](https://img.shields.io/badge/TryHackMe-SOC%20Level%201-red?style=for-the-badge) ![Status](https://img.shields.io/badge/completed-brightgreen?style=for-the-badge) ![MITRE](https://img.shields.io/badge/MITRE-T1567%20%7C%20T1566.001%20%7C%20T1087%20%7C%20T1190-purple?style=for-the-badge)

**Analyst:** Layse Sampaio · SOC L1 in training · **Date:** 2026-12-18 · **Room:** [SOC L1 Alert Reporting](https://tryhackme.com/room/socl1alertreporting) · **Environment:** simulated SIEM (lab, no real data)

> **Verdict in one line:** 5 alerts reported → **4 real incidents escalated to L2** · 1 false positive closed with justification · queue cleared.
>
> **Case thesis:** *triage decides; reporting convinces.* The real risk order inverted the severity labels: the High was noise, a Low was an ongoing attack, and the three Mediums hid the serious incidents.

## The queue and the verdicts

| # | Alert | Severity | Decisive evidence | Verdict | Action |
|---|---|---|---|---|---|
| 1 | Sensitive Document Share to External | 🟠 Medium | HR lead shared `Employee Records (Updated)` to an external ProtonMail, 1 minute after DLP blocked a full-folder download | 🚨 **True Positive** | **Escalated (L2/Compliance)** |
| 2 | Email Marked as Phishing after Delivery | 🟠 Medium | Spoofed sender (SPF/DKIM fail), `REPORT.rar` attachment, delivered to the IT manager before detection | 🚨 **True Positive** | **Escalated to L2** |
| 3 | Spike of Domain Discovery Commands | 🟠 Medium | IIS → `revshell.exe` → `cmd.exe` chain running AD discovery as SYSTEM on the Exchange server | 🚨 **True Positive** | **Escalated (containment)** |
| 4 | Web Scanning of Corporate Resources | 🟢 Low | 893,700 requests from `5.178.87.180` against the website, API and the same Exchange server | 🚨 **True Positive** | **Escalated to L2** |
| 5 | Fast Beaconing to Untrusted Domain | 🔴 High | NetworkManager talking to `connectivity-check.ubuntu.com` every 60.5 s = expected OS behaviour | ✅ False Positive | Closed (L1) |

## The incidents

**Case 1 — HR document exfiltration.** The timeline is the evidence: login → full HR-folder download blocked by DLP → external share one minute later. **MITRE:** T1567 (Exfiltration Over Web Service). Open question for L2: did the recipient access the file? Are there other shares by the same user?

**Case 2 — Delivered phishing.** Spoofing with failing authentication, financial-urgency lure and a high-value target (IT manager). Post-delivery detection means the attachment may have been opened. **MITRE:** T1566.001 (Spearphishing Attachment). Open question: was `REPORT.rar` opened? Were there other recipients?

**Case 3 — Reverse shell on Exchange.** A single command can be innocent; the parent process gives it away: `w3wp.exe` spawned `C:\Users\Public\revshell.exe`, which enumerated Domain Admins and domain controllers. **MITRE:** T1087 (Account Discovery) · T1069 (Permission Groups Discovery). Open question: what was the entry vector? Any lateral movement?

**Case 4 — Targeted web scanning.** Volume + target + context: nearly 900k requests probing XSS/SQLi/CVEs, including the compromised Exchange from Case 3 — correlating the queue is L1 work. **MITRE:** T1190 (Exploit Public-Facing Application). Open question: did any request succeed?

## Method applied

**Prioritise** (severity) → **verify context** → **record the 5 Ws** (who, what, when, where, why it matters) → **order the timeline** → **decide** (close with justification or escalate with IOCs, recommendations and the open question). Full reporting on 100% of cases.

## Detection improvement

- **Beaconing:** allowlist official connectivity-check domains when the source process is the OS network manager.
- **Web scanning:** raise severity by volume (>100k requests) or unpatched critical target.
- **External sharing:** correlate with DLP events from the same user in the same window.
- **Post-delivery phishing:** alerts should be born with the full recipient list of the campaign.

## Metrics

| Reported | True Positive | False Positive | Escalated | Reported (5 Ws) | Pending |
|---|---|---|---|---|---|
| 5/5 (100%) | 4 | 1 | 4 | 5/5 (100%) | 0 |

## Evidence

![SIEM queue](evidencias/02-alert-reporting/fila-siem.png)
*Full queue: five alerts, four True Positives escalated and one False Positive closed.*

![Sensitive document](evidencias/02-alert-reporting/caso1-documento.png)
*Case 1 (Medium → True Positive): user, file, external recipient and timeline.*

![Phishing](evidencias/02-alert-reporting/caso2-phishing.png)
*Case 2 (Medium → True Positive): spoofed sender, REPORT.rar attachment, SPF/DKIM failing.*

![Domain discovery](evidencias/02-alert-reporting/caso3-discovery.png)
*Case 3 (Medium → True Positive): discovery commands and process chain on Exchange.*

![Web scanning](evidencias/02-alert-reporting/caso4-webscan.png)
*Case 4 (Low → True Positive): source IP, targets, volume and payload sample.*

![Beaconing](evidencias/02-alert-reporting/caso5-beaconing.png)
*Case 5 (High → False Positive): official Ubuntu domain and NetworkManager process.*

---

**Layse Sampaio** — ADS degree · postgraduate in Cybersecurity (in progress) · TryHackMe SOC Level 1 · Fortaleza/CE, Brazil · [github.com/Layse-SOC](https://github.com/Layse-SOC)
*Compact version of the [full report](02-soc-l1-alert-reporting.md) (PT-BR) · Lab 02 of the soc-labs series · Previous: [Lab 01 — SOC L1 Alert Triage](01-soc-l1-alert-triage-compact-en.md) · Next: SOC Simulator.*
