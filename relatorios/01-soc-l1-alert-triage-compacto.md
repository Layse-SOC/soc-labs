# 🛡️ SOC N1 — Triagem de Alertas | LAB-2026-001

![TryHackMe](https://img.shields.io/badge/TryHackMe-SOC%20Level%201-red?style=for-the-badge) ![Status](https://img.shields.io/badge/conclu%C3%ADdo-100%25-brightgreen?style=for-the-badge) ![MITRE](https://img.shields.io/badge/MITRE-T1204.002%20%7C%20T1036.007-purple?style=for-the-badge)

**Analista:** Layse Sampaio · SOC N1 em formação · **Data:** 15/12/2026 · **Sala:** [SOC L1 Alert Triage](https://tryhackme.com/room/socl1alerttriage) · **Ambiente:** SIEM simulado (lab, sem dados reais)

> **Veredito em uma linha:** 3 alertas triados → **1 incidente real escalado ao L2** · 2 falsos positivos fechados com evidência · fila zerada.
>
> **Tese do caso:** *severidade indica potencial; contexto decide o veredito.* O alerta Critical era benigno. O High era o ataque.

## A fila e os vereditos

| # | Alerta | Severidade | Evidência decisiva | Veredito | Ação |
|---|---|---|---|---|---|
| 1 | Potential Data Exfiltration | 🔴 Critical | Destino `*.zoom.us`, origem sala de reunião, 5,8 GB enviados × 5,2 GB recebidos (tráfego equilibrado = videoconferência) | ✅ False Positive | Fechado (L1) |
| 2 | Double-Extension File Creation | 🟠 High | `cats2025.mp4.exe` baixado de `freecatvideoshd.monster` para notebook de usuária de RH | 🚨 **True Positive** | **Escalado ao L2** |
| 3 | Download from GitHub Repository | 🟢 Low | Dev identificado, rede VPN/DEVELOPERS, repositório oficial `facebook/react` | ✅ False Positive | Fechado (L1) |

## O incidente (alerta 2)

Executável disfarçado de vídeo — três sinais convergentes: **extensão dupla** (.mp4.exe), **domínio não confiável** e **alvo sensível** (RH, dados pessoais).

- **Arquivo:** `C:\Users\S.Conway\Downloads\cats2025.mp4.exe` · via chrome.exe
- **Host/usuária:** LPT-HR-009 · S. Conway
- **Origem:** `https://freecatvideoshd.monster/cats2025.mp4.exe`
- **MD5:** `14d8486f3f63875ef93cfd240c5dc10b`
- **MITRE ATT&CK:** T1204.002 (User Execution: Malicious File) · T1036.007 (Masquerading: Double File Extension)

**Recomendado ao L2:** isolar o host e quarentenar o arquivo → verificar execução/persistência → hunt do hash e do domínio em todos os hosts → bloquear o domínio no proxy → orientar a usuária.

## Método aplicado

**Priorizar** (severidade) → **assumir** o alerta → **verificar contexto** (quem, onde, destino, rede) → **registrar** a análise → **decidir** (fechar com justificativa ou escalar com IOCs). Comentário detalhado em 100% dos casos.

## Melhoria de detecção

- **Exfiltração:** excluir destinos de videoconferência ou exigir assimetria (envio ≥ 5 GB **e** razão envio/recebimento > 4).
- **GitHub:** alertar só fora de grupos de dev ou fora de allowlist de repositórios oficiais.
- **Extensão dupla:** manter — regra precisa e de alto valor; elevar a Critical em hosts de áreas sensíveis.

## Métricas

| Triados | True Positive | False Positive | Escalados | Comentados | Pendentes |
|---|---|---|---|---|---|
| 3/3 (100%) | 1 | 2 | 1 | 3/3 (100%) | 0 |

## Evidências

![Alerta de exfiltração](evidencias/01-alert-triage/02-alerta-exfiltracao.png)
*Alerta 1 (Critical → False Positive): destino Zoom, sala de reunião, tráfego bidirecional equilibrado.*

![Extensão dupla](evidencias/01-alert-triage/04-extensao-dupla.png)
*Alerta 2 (High → True Positive): executável disfarçado de vídeo, origem e hash registrados.*

![Download do GitHub](evidencias/01-alert-triage/05-download-github.png)
*Alerta 3 (Low → False Positive): repositório oficial do React, dev na rede de devs.*

![Fila triada](evidencias/01-alert-triage/06-fila-triada.png)
*Fila final: 3 alertas triados, comentados e com veredito registrado.*

![Sala concluída](evidencias/01-alert-triage/07-sala-100.png)
*Sala SOC L1 Alert Triage concluída: 6 tarefas, 100%.*

---

**Layse Sampaio** — ADS · pós em Cibersegurança (em andamento) · TryHackMe SOC Level 1 · Fortaleza/CE · [github.com/Layse-SOC](https://github.com/Layse-SOC)
*Versão compacta do [relatório completo](01-soc-l1-alert-triage.md) · Lab 01 da série soc-labs · Próximo: Lab 02 — SOC L1 Alert Reporting.*
