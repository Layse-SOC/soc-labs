# 🛡️ SOC N1 — Registro e Escalação de Alertas | LAB-2026-002

![TryHackMe](https://img.shields.io/badge/TryHackMe-SOC%20Level%201-red?style=for-the-badge) ![Status](https://img.shields.io/badge/conclu%C3%ADdo-brightgreen?style=for-the-badge) ![MITRE](https://img.shields.io/badge/MITRE-T1567%20%7C%20T1566.001%20%7C%20T1087%20%7C%20T1190-purple?style=for-the-badge)

**Analista:** Layse Sampaio · SOC N1 em formação · **Data:** 18/12/2026 · **Sala:** [SOC L1 Alert Reporting](https://tryhackme.com/room/socl1alertreporting) · **Ambiente:** SIEM simulado (lab, sem dados reais)

> **Veredito em uma linha:** 5 alertas reportados → **4 incidentes reais escalados ao L2** · 1 falso positivo fechado com justificativa · fila zerada.
>
> **Tese do caso:** *triagem decide; relatório convence.* A ordem de risco real inverteu a ordem das etiquetas: o High era ruído, um Low era ataque em andamento e os três Medium escondiam os incidentes graves.

## A fila e os vereditos

| # | Alerta | Severidade | Evidência decisiva | Veredito | Ação |
|---|---|---|---|---|---|
| 1 | Sensitive Document Share to External | 🟠 Medium | Líder de RH compartilhou `Employee Records (Updated)` para ProtonMail externo, 1 min após o DLP bloquear o download da pasta inteira | 🚨 **True Positive** | **Escalado (L2/Compliance)** |
| 2 | Email Marked as Phishing after Delivery | 🟠 Medium | Remetente forjado (SPF/DKIM fail), anexo `REPORT.rar`, entregue ao gerente de TI antes da detecção | 🚨 **True Positive** | **Escalado ao L2** |
| 3 | Spike of Domain Discovery Commands | 🟠 Medium | Cadeia IIS → `revshell.exe` → `cmd.exe` rodando descoberta de AD como SYSTEM no Exchange | 🚨 **True Positive** | **Escalado (contenção)** |
| 4 | Web Scanning of Corporate Resources | 🟢 Low | 893.700 requisições de `5.178.87.180` contra site, API e o mesmo Exchange | 🚨 **True Positive** | **Escalado ao L2** |
| 5 | Fast Beaconing to Untrusted Domain | 🔴 High | NetworkManager falando com `connectivity-check.ubuntu.com` a cada 60,5 s = comportamento esperado do SO | ✅ False Positive | Fechado (L1) |

## Os incidentes

**Caso 1 — Exfiltração de documento de RH.** Linha do tempo é a evidência: login → tentativa de baixar a pasta HR Internal bloqueada pelo DLP → compartilhamento externo um minuto depois. **MITRE:** T1567 (Exfiltration Over Web Service). Pergunta aberta ao L2: o destinatário acessou o arquivo? Há outros compartilhamentos do mesmo usuário?

**Caso 2 — Phishing entregue.** Spoofing com autenticação falhando, isca de urgência financeira e alvo de alto valor (gerente de TI). Detecção pós-entrega = janela de abertura do anexo. **MITRE:** T1566.001 (Spearphishing Attachment). Pergunta aberta: o `REPORT.rar` foi aberto? Houve outros destinatários?

**Caso 3 — Shell reversa no Exchange.** Comando isolado pode ser inocente; processo pai denuncia: `w3wp.exe` gerou `C:\Users\Public\revshell.exe`, que enumerou Domain Admins e controladores de domínio. **MITRE:** T1087 (Account Discovery) · T1069 (Permission Groups Discovery). Pergunta aberta: qual foi o vetor de entrada? Há movimento lateral?

**Caso 4 — Varredura web dirigida.** Volume + alvo + contexto: quase 900 mil requisições testando XSS/SQLi/CVEs, incluindo o Exchange comprometido do Caso 3 — correlacionar a fila é trabalho do L1. **MITRE:** T1190 (Exploit Public-Facing Application). Pergunta aberta: alguma requisição teve sucesso?

## Método aplicado

**Priorizar** (severidade) → **verificar contexto** → **registrar os 5 Ws** (quem, o quê, quando, onde, por que importa) → **ordenar a linha do tempo** → **decidir** (fechar com justificativa ou escalar com IOCs, recomendações e a pergunta aberta). Registro completo em 100% dos casos.

## Melhoria de detecção

- **Beaconing:** allowlist de domínios oficiais de conectividade quando o processo for o gerenciador de rede do SO.
- **Varredura web:** elevar severidade por volume (>100 mil requisições) ou alvo crítico sem patch.
- **Compartilhamento externo:** correlacionar com eventos de DLP do mesmo usuário na mesma janela.
- **Phishing pós-entrega:** nascer com a lista de todos os destinatários da campanha.

## Métricas

| Reportados | True Positive | False Positive | Escalados | Registrados (5 Ws) | Pendentes |
|---|---|---|---|---|---|
| 5/5 (100%) | 4 | 1 | 4 | 5/5 (100%) | 0 |

## Evidências

![Fila do SIEM](evidencias/02-alert-reporting/fila-siem.png)
*Fila completa: cinco alertas, quatro True Positive escalados e um False Positive fechado.*

![Documento sensível](evidencias/02-alert-reporting/caso1-documento.png)
*Caso 1 (Medium → True Positive): usuário, arquivo, destinatário externo e linha do tempo.*

![Phishing](evidencias/02-alert-reporting/caso2-phishing.png)
*Caso 2 (Medium → True Positive): remetente forjado, anexo REPORT.rar, SPF/DKIM falhando.*

![Descoberta de domínio](evidencias/02-alert-reporting/caso3-discovery.png)
*Caso 3 (Medium → True Positive): comandos de descoberta e cadeia de processos no Exchange.*

![Varredura web](evidencias/02-alert-reporting/caso4-webscan.png)
*Caso 4 (Low → True Positive): IP de origem, alvos, volume e amostra de payload.*

![Beaconing](evidencias/02-alert-reporting/caso5-beaconing.png)
*Caso 5 (High → False Positive): domínio oficial da Ubuntu e processo NetworkManager.*

---

**Layse Sampaio** — ADS · pós em Cibersegurança (em andamento) · TryHackMe SOC Level 1 · Fortaleza/CE · [github.com/Layse-SOC](https://github.com/Layse-SOC)
*Versão compacta do [relatório completo](02-soc-l1-alert-reporting.md) · Lab 02 da série soc-labs · Anterior: [Lab 01 — SOC L1 Alert Triage](01-soc-l1-alert-triage-compacto.md) · Próximo: SOC Simulator.*
