<div align="center">

# 🕹️ SOC LABS — SELECT YOUR MISSION

### Fases práticas de SOC N1 · Layse Sampaio · Blue Team em formação

![TryHackMe](https://img.shields.io/badge/TryHackMe-SOC%20Analyst%20Level%201-red?style=for-the-badge)

![Blue Team](https://img.shields.io/badge/BLUE%20TEAM-triagem%20%2B%20reporte-00e5ff?style=for-the-badge)

![Status](https://img.shields.io/badge/FASES%20CLEAR-2-39ff14?style=for-the-badge)

> 🐺 **Lobinho (companion):** *"Auuu! Cada fase aqui é um relatório de verdade: fila do SIEM, evidências, veredito e escalação. A player é a Layse — eu só uivo na torcida e ajudo a registrar."*

```text
SIEM → contexto → veredito TP/FP
→ MITRE → IOCs → 5 Ws → L2
```

</div>

---

## 🏆 PROVA PRIMEIRO

- 🧪 **Lab 01 — Alert Triage:** 3 alertas, 1 TP escalado / 2 FP fechados · [relatório](relatorios/01-soc-l1-alert-triage.md)
- 📋 **Lab 02 — Alert Reporting:** 5 alertas com 5 Ws, 4 TP escalados / 1 FP justificado · [relatório](relatorios/02-soc-l1-alert-reporting.md)
- 🏅 **Credencial IBM** *Cybersecurity Fundamentals* · [verificar na Credly](https://www.credly.com/badges/8408ec17-2292-4f2d-9d30-c00e65abc4eb/public_url)

---

## 🗺️ MAPA DE FASES

| Fase | Status | Relatório |
|---|---|---|
| 🕹️ **01 · SOC L1 Alert Triage**<br>decidir o veredito | ✅ CLEAR<br>15/12/2026 | [Completo](relatorios/01-soc-l1-alert-triage.md)<br>[PT](relatorios/01-soc-l1-alert-triage-compacto.md) · [EN](relatorios/01-soc-l1-alert-triage-compact-en.md) |
| 🕹️ **02 · SOC L1 Alert Reporting**<br>registrar e escalar | ✅ CLEAR<br>18/12/2026 | [Completo](relatorios/02-soc-l1-alert-reporting.md)<br>[PT](relatorios/02-soc-l1-alert-reporting-compacto.md) · [EN](relatorios/02-soc-l1-alert-reporting-compact-en.md) |
| 🎣 **03 · Phishing**<br>SOC Simulator | 🔜 Em breve | — |
| 🪟 **04 · Windows Monitoring**<br>eventos e logs | 🔜 Em breve | — |

---

## 🕹️ FASE 01 — SOC L1 Alert Triage ✅ `CLEAR!`

**Objetivo da fase:** zerar a fila do SIEM decidindo, com evidência, o que é incidente real e o que é ruído.

- 🚨 3 alertas triados — **1 verdadeiro positivo, 2 falsos positivos**
- 🎭 O alerta *Critical* (suposta exfiltração) era videoconferência legítima
- 🦠 O alerta *High* era executável disfarçado de vídeo (`cats2025.mp4.exe`) — escalado ao L2 com hash e IOCs
- 🧬 MITRE ATT&CK: T1204.002 · T1036.007

> 🐺 **Lobinho:** *"Severidade indica potencial; contexto decide o veredito. Essa é a lição que fica da fase 1."*

📄 [Relatório completo](relatorios/01-soc-l1-alert-triage.md) · [Versão compacta PT](relatorios/01-soc-l1-alert-triage-compacto.md) · [Compact EN](relatorios/01-soc-l1-alert-triage-compact-en.md)

---

## 🕹️ FASE 02 — SOC L1 Alert Reporting ✅ `CLEAR!`

**Objetivo da fase:** registrar cada caso com os **5 Ws** para outra pessoa agir sem refazer o trabalho.

- 📋 5 alertas reportados — **4 verdadeiros positivos escalados, 1 falso positivo fechado**
- 📤 Documento de RH compartilhado para fora após bloqueio de DLP
- 🎣 Phishing entregue ao gerente de TI com SPF/DKIM falhando
- 🐚 Shell reversa em servidor Exchange + varredura web de ~900 mil requisições
- 🧬 MITRE ATT&CK: T1567 · T1566.001 · T1087 · T1190

> 🐺 **Lobinho:** *"Escalação boa termina com a pergunta aberta que o L2 precisa responder. Auuu!"*

📄 [Relatório completo](relatorios/02-soc-l1-alert-reporting.md) · [Versão compacta PT](relatorios/02-soc-l1-alert-reporting-compacto.md) · [Compact EN](relatorios/02-soc-l1-alert-reporting-compact-en.md)

---

## 👾 PRÓXIMOS CHEFÕES

- 🎣 **Phishing** — análise de e-mail, cabeçalhos, SPF/DKIM/DMARC e simulação no SOC Simulator
- 🪟 **Windows Monitoring** — eventos, logs e detecção no endpoint
- 🎯 **IBSEC Analista SOC Essencial** — certificação em preparação (fora do laboratório, na vida real)

---

## ⚙️ REGRAS DO JOGO

- 🧪 Ambiente **simulado** (TryHackMe): nenhum dado real de empresa ou pessoa
- 🖼️ Prints recortados só no conteúdo do SIEM, sem distrações
- ⚖️ Veredito sempre justificado com evidência — nunca por severidade isolada
- 📄 Cada fase tem relatório completo + versões compactas PT/EN

## 🎮 SOBRE A PLAYER

**Layse Sampaio** — Tecnólogo em ADS (2023), pós-graduanda em Cibersegurança, TryHackMe SOC Level 1 em formação (19 salas a 100% em 18/12/2026), credencial IBM SkillsBuild *Cybersecurity Fundamentals* verificável na [Credly](https://www.credly.com/badges/8408ec17-2292-4f2d-9d30-c00e65abc4eb/public_url). Buscando a primeira oportunidade SOC N1 / suporte júnior em Fortaleza, Maracanaú ou remoto Brasil.

- 💼 LinkedIn: [linkedin.com/in/layse-sampaio-soc](https://www.linkedin.com/in/layse-sampaio-soc)
- 🕹️ Perfil arcade: [github.com/Layse-SOC](https://github.com/Layse-SOC)

<div align="center">

### `INSERT COIN` 🐺 próxima fase em breve — auuu!

</div>
