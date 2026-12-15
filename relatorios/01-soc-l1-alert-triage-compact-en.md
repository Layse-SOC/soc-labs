# 🛡️ SOC L1 — Alert Triage | LAB-2026-001

![TryHackMe](https://img.shields.io/badge/TryHackMe-SOC%20Level%201-red?style=for-the-badge) ![Status](https://img.shields.io/badge/completed-100%25-brightgreen?style=for-the-badge) ![MITRE](https://img.shields.io/badge/MITRE-T1204.002%20%7C%20T1036.007-purple?style=for-the-badge)

**Analyst:** Layse Sampaio · SOC L1 in training · **Date:** Dec 15, 2026 · **Room:** [SOC L1 Alert Triage](https://tryhackme.com/room/socl1alerttriage) · **Environment:** simulated SIEM (lab, no real data)

> **Verdict in one line:** 3 alerts triaged → **1 real incident escalated to L2** · 2 false positives closed with evidence · queue cleared.
>
> **Case thesis:** *severity indicates potential; context decides the verdict.* The Critical alert was benign. The High one was the attack.

## Queue and verdicts

| # | Alert | Severity | Decisive evidence | Verdict | Action |
|---|---|---|---|---|---|
| 1 | Potential Data Exfiltration | 🔴 Critical | Destination `*.zoom.us`, meeting-room source, 5.8 GB sent × 5.2 GB received (balanced traffic = video conferencing) | ✅ False Positive | Closed (L1) |
| 2 | Double-Extension File Creation | 🟠 High | `cats2025.mp4.exe` downloaded from `freecatvideoshd.monster` to an HR user's laptop | 🚨 **True Positive** | **Escalated to L2** |
| 3 | Download from GitHub Repository | 🟢 Low | Identified developer, VPN/DEVELOPERS network, official `facebook/react` repository | ✅ False Positive | Closed (L1) |

## The incident (alert 2)

An executable disguised as a video — three converging signals: **double extension** (.mp4.exe), **untrusted domain**, and a **sensitive target** (HR, personal data).

- **File:** `C:\Users\S.Conway\Downloads\cats2025.mp4.exe` · via chrome.exe
- **Host/user:** LPT-HR-009 · S. Conway
- **Source:** `https://freecatvideoshd.monster/cats2025.mp4.exe`
- **MD5:** `14d8486f3f63875ef93cfd240c5dc10b`
- **MITRE ATT&CK:** T1204.002 (User Execution: Malicious File) · T1036.007 (Masquerading: Double File Extension)

**Recommended to L2:** isolate the host and quarantine the file → check execution/persistence → hunt the hash and domain across all hosts → block the domain at the proxy → brief the user.

## Method applied

**Prioritize** (severity) → **take ownership** of the alert → **verify context** (who, where, destination, network) → **document** the analysis → **decide** (close with justification or escalate with IOCs). Detailed comments on 100% of cases.

## Detection improvement

- **Exfiltration:** exclude video-conferencing destinations or require asymmetry (sent ≥ 5 GB **and** sent/received ratio > 4).
- **GitHub:** alert only outside developer groups or outside an official-repository allowlist.
- **Double extension:** keep as is — precise, high-value rule; raise to Critical on sensitive-area hosts.

## Metrics

| Triaged | True Positive | False Positive | Escalated | Commented | Pending |
|---|---|---|---|---|---|
| 3/3 (100%) | 1 | 2 | 1 | 3/3 (100%) | 0 |

## Evidence

![Exfiltration alert](evidencias/01-alert-triage/02-alerta-exfiltracao.png)
*Alert 1 (Critical → False Positive): Zoom destination, meeting room, balanced two-way traffic.*

![Double extension](evidencias/01-alert-triage/04-extensao-dupla.png)
*Alert 2 (High → True Positive): executable disguised as a video, source and hash recorded.*

![GitHub download](evidencias/01-alert-triage/05-download-github.png)
*Alert 3 (Low → False Positive): official React repository, developer on the dev network.*

![Triaged queue](evidencias/01-alert-triage/06-fila-triada.png)
*Final queue: 3 alerts triaged, commented, and with verdicts recorded.*

![Room completed](evidencias/01-alert-triage/07-sala-100.png)
*SOC L1 Alert Triage room completed: 6 tasks, 100%.*

---

**Layse Sampaio** — Systems Analysis & Development degree · postgraduate in Cybersecurity (in progress) · TryHackMe SOC Level 1 · Fortaleza, Brazil · [github.com/Layse-SOC](https://github.com/Layse-SOC)
*Compact version of the [full report](01-soc-l1-alert-triage.md) · Lab 01 of the soc-labs series · Next: Lab 02 — SOC L1 Alert Reporting.*
