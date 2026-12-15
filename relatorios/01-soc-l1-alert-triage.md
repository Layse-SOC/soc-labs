# 🛡️ Relatório de Triagem de Alertas SOC N1
## LAB-2026-001 · SOC L1 Alert Triage

![TryHackMe](https://img.shields.io/badge/TryHackMe-SOC%20Analyst%20Level%201-red?style=for-the-badge)
![Status](https://img.shields.io/badge/sala-conclu%C3%ADda%20100%25-brightgreen?style=for-the-badge)
![Blue Team](https://img.shields.io/badge/Blue%20Team-triagem%20de%20alertas-blue?style=for-the-badge)
![MITRE](https://img.shields.io/badge/MITRE%20ATT%26CK-T1204.002%20%7C%20T1036.007-purple?style=for-the-badge)

| Campo | Detalhe |
|---|---|
| **ID do caso** | LAB-2026-001 |
| **Analista** | Layse Sampaio — SOC N1 em formação |
| **Trilha / módulo** | TryHackMe SOC Analyst Level 1 · Módulo 2 — SOC Team Internals |
| **Sala** | [SOC L1 Alert Triage](https://tryhackme.com/room/socl1alerttriage) (Easy, ~60 min) |
| **Data da investigação** | 15/12/2026 |
| **Fonte dos alertas** | Dashboard SIEM da sala (ambiente simulado) |
| **Alertas triados** | 3 — 1 verdadeiro positivo, 2 falsos positivos |
| **Tempo de fila** | Triagem completa na mesma sessão, sem alertas pendentes |
| **Status final** | Fila zerada; incidente real escalado ao L2 com evidências |

> **Nota de escopo:** ambiente de laboratório simulado, para portfólio profissional. Nenhum dado real de empresa ou pessoa. Todos os nomes, hosts e indicadores pertencem ao cenário da sala.

### Sumário
1. [Resumo executivo](#1-resumo-executivo)
2. [Competências demonstradas](#2-competências-demonstradas)
3. [Metodologia de triagem](#3-metodologia-de-triagem)
4. [A fila recebida](#4-a-fila-recebida)
5. [Análise detalhada dos alertas](#5-análise-detalhada-dos-alertas)
6. [Matriz de risco e priorização](#6-matriz-de-risco-e-priorização)
7. [Indicadores de comprometimento](#7-indicadores-de-comprometimento-iocs)
8. [Plano de ação recomendado](#8-plano-de-ação-recomendado)
9. [Melhoria de detecção](#9-melhoria-de-detecção-detection-engineering)
10. [Métricas da triagem](#10-métricas-da-triagem)
11. [Lições aprendidas](#11-lições-aprendidas)
12. [Apêndice — glossário EN/PT](#12-apêndice--glossário-enpt)

---

## 1. Resumo executivo

Recebi uma fila de 5 alertas no SIEM, sendo 3 aguardando ação. Priorizei por severidade e validei cada alerta com o contexto — destino, origem, usuário e rede — antes de concluir qualquer veredito.

O alerta **Critical** (suposta exfiltração de dados) era tráfego legítimo de videoconferência: **falso positivo**. O alerta **High** era um executável disfarçado de vídeo, baixado de domínio não confiável para o notebook de uma usuária de RH: **verdadeiro positivo**, escalado ao L2 com hash, host e recomendações de contenção. O alerta **Low** era o download legítimo de uma biblioteca oficial por um desenvolvedor: **falso positivo**.

**Resultado:** 1 incidente real identificado e escalado · 2 ruídos descartados com evidência · 0 alertas pendentes · 100% dos casos comentados antes do fechamento.

## 2. Competências demonstradas

| Competência SOC N1 | Como foi aplicada neste lab |
|---|---|
| Priorização de fila | Ordenação por severidade, com validação de contexto antes do veredito |
| Análise de contexto | Destino, origem, usuário, host e rede cruzados em cada alerta |
| Classificação de veredito | Verdadeiro/falso positivo justificado com evidência, nunca por severidade isolada |
| Documentação | Comentário detalhado de análise registrado em 100% dos casos |
| Escalação | Caso de malware escalado ao L2 com IOCs e ações recomendadas |
| MITRE ATT&CK | Técnicas mapeadas no caso verdadeiro positivo |
| Melhoria de detecção | Sugestões de ajuste de regra para reduzir ruído (seção 9) |

## 3. Metodologia de triagem

Fluxo aplicado a cada alerta, alinhado à prática de SOC N1:

1. **Priorizar** — ordenar a fila por severidade (Critical → High → Medium → Low); em empate, o alerta mais antigo primeiro.
2. **Assumir** — atribuir o alerta a mim e mover para *In Progress*, para a fila refletir quem está trabalhando em quê.
3. **Verificar** — responder às perguntas de triagem: o evento aconteceu de fato? Era comportamento esperado para aquele usuário/host/rede? Há sinal de comprometimento?
4. **Registrar** — comentário detalhado com evidências observadas e raciocínio do veredito, antes de qualquer fechamento.
5. **Decidir** — fechar falso positivo com justificativa ou escalar verdadeiro positivo ao L2 com IOCs e recomendações.

## 4. A fila recebida

| Hora | Alerta | Severidade | Status inicial |
|---|---|---|---|
| 13:58 | Double-Extension File Creation | High | Aguardando ação |
| 13:30 | Potential Data Exfiltration | Critical | Aguardando ação |
| 13:02 | Download from GitHub Repository | Low | Aguardando ação |
| 12:40 | Unusual VPN Login Location | Medium | Fechado — False Positive (exemplo) |
| 11:53 | Bruteforce Attack from External | Medium | Fechado — True Positive (exemplo) |

![Fila inicial de alertas](evidencias/01-alert-triage/01-fila-inicial.png)
*Figura 1 — Fila inicial do SIEM: 3 alertas aguardando ação e 2 exemplos já fechados.*

## 5. Análise detalhada dos alertas

### 5.1 Potential Data Exfiltration — Critical → **False Positive**

| Campo | Valor |
|---|---|
| Regra | 5 GB ou mais enviados de um dispositivo a um único destino no dia |
| Destino | `*.zoom.us` |
| Origem | `UK04/MEETINGROOM` (sala de reunião) · IP 192.168.45.66 |
| Volume | 5,8 GB enviados · 5,2 GB recebidos |
| Razão envio/recebimento | ≈ 1,1 (tráfego equilibrado) |

**Análise:** a regra detecta apenas volume, sem contexto. Os campos do alerta contam outra história: destino é a plataforma de videoconferência, a origem é uma sala de reunião e o tráfego é **bidirecional quase equilibrado** — assinatura clássica de reunião longa com vídeo. Exfiltração real apresenta envio alto **sem** recebimento correspondente, tipicamente para destino desconhecido, recém-criado ou fora do padrão da empresa.

**Decisão:** falso positivo, fechado por mim (L1) com justificativa registrada. Sem ação sobre o host; recomendação de ajuste de regra na seção 9.

![Alerta de exfiltração aberto](evidencias/01-alert-triage/02-alerta-exfiltracao.png)
*Figura 2 — Detalhes do alerta de exfiltração: destino Zoom, sala de reunião, tráfego nos dois sentidos.*

![Exfiltração fechada como falso positivo](evidencias/01-alert-triage/03-exfiltracao-falso-positivo.png)
*Figura 3 — Alerta fechado como False Positive, com justificativa registrada em comentário.*

### 5.2 Double-Extension File Creation — High → **True Positive (escalado ao L2)**

| Campo | Valor |
|---|---|
| Arquivo | `cats2025.mp4.exe` |
| Caminho | `C:\Users\S.Conway\Downloads\cats2025.mp4.exe` |
| Host / usuário | LPT-HR-009 (RH) · S. Conway |
| Processo | chrome.exe |
| Origem (MotW) | `https://freecatvideoshd.monster/cats2025.mp4.exe` |
| MD5 | `14d8486f3f63875ef93cfd240c5dc10b` |

**Análise:** três sinais independentes convergem para malícia. Primeiro, a **extensão dupla** disfarça um executável de vídeo — técnica de engenharia social para induzir a usuária a executar o arquivo acreditando abrir mídia. Segundo, a **origem** é um domínio não confiável, sem relação com fornecedores ou serviços corporativos. Terceiro, o **alvo** é o notebook de uma usuária de RH, área com acesso a dados pessoais sensíveis e alvo frequente de campanhas de phishing.

**MITRE ATT&CK:**
- **T1204.002** — User Execution: Malicious File
- **T1036.007** — Masquerading: Double File Extension

**Decisão:** verdadeiro positivo. Comentário detalhado registrado e caso **escalado ao L2** com IOCs e recomendações de contenção (seção 8). Verdadeiro positivo de possível malware não se encerra no N1: o papel do N1 é detectar, documentar e escalar rápido e bem.

![Alerta de extensão dupla aberto](evidencias/01-alert-triage/04-extensao-dupla.png)
*Figura 4 — Executável disfarçado de vídeo: arquivo, origem e hash registrados para investigação.*

### 5.3 Download from GitHub Repository — Low → **False Positive**

| Campo | Valor |
|---|---|
| URL | `github.com/facebook/react` |
| Usuário / host | G. Chandler · LPT-IT-063 |
| Rede | VPN/DEVELOPERS |

**Análise:** a regra dispara para qualquer download do GitHub, pois a plataforma também hospeda scripts e exploits. O contexto, porém, é integralmente legítimo: desenvolvedor identificado, na rede de desenvolvedores, baixando o repositório oficial do React, mantido pela Meta. Nenhum sinal de desvio de comportamento.

**Decisão:** falso positivo, fechado por mim (L1) com justificativa registrada.

![Alerta de download do GitHub aberto](evidencias/01-alert-triage/05-download-github.png)
*Figura 5 — Download do repositório oficial do React por desenvolvedor na rede de devs.*

## 6. Matriz de risco e priorização

| Ordem | Alerta | Severidade da regra | Risco real após triagem | Veredito | Ação |
|---|---|---|---|---|---|
| 1º | Potential Data Exfiltration | Critical | Baixo — uso legítimo | False Positive | Fechado (L1) |
| 2º | Double-Extension File Creation | High | **Alto — possível malware em host de RH** | True Positive | Escalado ao L2 |
| 3º | Download from GitHub Repository | Low | Baixo — uso legítimo | False Positive | Fechado (L1) |

**Leitura da matriz:** a severidade da regra ordena a fila, mas não decide o caso. O maior risco real estava no alerta High, não no Critical — é exatamente essa validação de contexto que separa triagem de simples leitura de etiquetas.

![Fila final triada](evidencias/01-alert-triage/06-fila-triada.png)
*Figura 6 — Fila zerada: os 3 alertas triados, comentados e com veredito registrado.*

## 7. Indicadores de comprometimento (IOCs)

| Tipo | Valor | Observação |
|---|---|---|
| Domínio | `freecatvideoshd.monster` | Origem do executável disfarçado — bloquear e buscar em logs |
| URL | `https://freecatvideoshd.monster/cats2025.mp4.exe` | Download via Chrome |
| Arquivo | `cats2025.mp4.exe` | Extensão dupla |
| Hash MD5 | `14d8486f3f63875ef93cfd240c5dc10b` | Buscar em todos os hosts (hunt) |
| Host | LPT-HR-009 | Isolar e investigar |
| Usuária | S. Conway (RH) | Orientar e verificar execução |

## 8. Plano de ação recomendado

| # | Ação | Responsável | Prioridade |
|---|---|---|---|
| 1 | Isolar o host LPT-HR-009 da rede e quarentenar `cats2025.mp4.exe` | SOC L2 | Imediata |
| 2 | Verificar se o arquivo foi executado; buscar persistência e conexões de saída | SOC L2 | Imediata |
| 3 | Hunt do hash e do domínio em todos os hosts e logs de proxy/DNS | SOC L1/L2 | Mesmo dia |
| 4 | Bloquear `freecatvideoshd.monster` no proxy/firewall | SOC / Redes | Mesmo dia |
| 5 | Orientar a usuária S. Conway sobre downloads e extensão dupla | SOC / Conscientização | Mesmo dia |
| 6 | Ajustar regras ruidosas (seção 9) | Engenharia SOC | Backlog |

## 9. Melhoria de detecção (detection engineering)

Triagem boa também alimenta a melhoria das regras. Sugestões a partir deste lab:

- **Exfiltração:** excluir destinos corporativos de videoconferência (`*.zoom.us`, Teams, Meet) ou exigir **assimetria** de tráfego (ex.: envio ≥ 5 GB **e** razão envio/recebimento > 4) para disparar. Volume isolado gera ruído previsível em salas de reunião.
- **GitHub:** restringir o alerta a usuários fora de grupos de desenvolvimento, ou a repositórios fora de uma allowlist de projetos oficiais. Download de biblioteca conhecida por dev na rede de devs não deveria ocupar fila.
- **Extensão dupla:** manter como está — regra precisa, com baixo ruído e alto valor. Considerar elevar para Critical quando o host for de área sensível (RH, Financeiro, Diretoria).

## 10. Métricas da triagem

| Métrica | Valor |
|---|---|
| Alertas aguardando ação recebidos | 3 |
| Alertas triados e concluídos | 3 (100%) |
| Verdadeiros positivos | 1 (33%) |
| Falsos positivos | 2 (67%) |
| Casos escalados ao L2 | 1, com IOCs e recomendações |
| Casos com comentário detalhado | 3 (100%) |
| Alertas pendentes ao final | 0 |

## 11. Lições aprendidas

- **Severidade da regra não é veredito:** o alerta Critical era benigno e o High era o incidente real. Contexto — destino, origem, usuário, rede — decide.
- **Tráfego bidirecional equilibrado** aponta uso legítimo; exfiltração tende a ser envio alto sem retorno.
- **Extensão dupla** (.mp4.exe) é sinal forte de malware disfarçado: registrar hash, host e usuário antes de escalar.
- **Falso positivo** se fecha com comentário justificando; **verdadeiro positivo** de malware se escala ao L2 com evidências, sem encerrar por conta própria.
- **Priorizar por severidade**, mas validar cada alerta com evidência antes de concluir.
- **Comentário detalhado faz parte da triagem:** sem registro da análise, o próximo analista não sabe o que foi verificado — e o caso não se sustenta em auditoria nem em entrevista.

## 12. Apêndice — glossário EN/PT

| Termo (EN) | Significado |
|---|---|
| Alert triage | Triagem de alertas: avaliar, classificar e decidir o destino de cada alerta |
| True positive | Verdadeiro positivo: alerta que corresponde a atividade maliciosa real |
| False positive | Falso positivo: alerta disparado por atividade legítima |
| Severity | Severidade atribuída pela regra de detecção |
| Verdict | Veredito do analista após a análise |
| Assignee | Analista responsável pelo alerta |
| Escalation | Escalação: passar o caso ao próximo nível (L2) |
| IOC | Indicador de comprometimento (hash, domínio, IP, arquivo) |
| MotW (Mark of the Web) | Marca de origem de arquivo baixado da internet |
| Hunt | Busca proativa por indicadores em hosts e logs |

## Ferramentas e referências

- TryHackMe — sala SOC L1 Alert Triage (dashboard SIEM da sala)
- MITRE ATT&CK — T1204.002 (User Execution: Malicious File), T1036.007 (Masquerading: Double File Extension)

![Sala concluída 100%](evidencias/01-alert-triage/07-sala-100.png)
*Figura 7 — Sala SOC L1 Alert Triage concluída: 6 tarefas, 100%.*

---

### Sobre a analista

**Layse Sampaio** — tecnóloga em ADS, pós-graduanda em Cibersegurança, em transição para SOC N1. Este é o primeiro relatório da série de labs da trilha TryHackMe SOC Analyst Level 1. Próximo: **Lab 02 — SOC L1 Alert Reporting** (relato, 5 Ws e escalação).

*Relatório de laboratório — parte do portfólio [soc-labs](https://github.com/Layse-SOC/soc-labs).*
