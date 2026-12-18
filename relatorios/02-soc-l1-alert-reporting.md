# 🛡️ Relatório de Registro e Escalação de Alertas SOC N1
## LAB-2026-002 · SOC L1 Alert Reporting

![TryHackMe](https://img.shields.io/badge/TryHackMe-SOC%20Analyst%20Level%201-red?style=for-the-badge)
![Status](https://img.shields.io/badge/sala-conclu%C3%ADda-brightgreen?style=for-the-badge)
![Blue Team](https://img.shields.io/badge/Blue%20Team-registro%20e%20escala%C3%A7%C3%A3o-blue?style=for-the-badge)
![MITRE](https://img.shields.io/badge/MITRE%20ATT%26CK-T1567%20%7C%20T1566.001%20%7C%20T1087%20%7C%20T1190-purple?style=for-the-badge)

| Campo | Detalhe |
|---|---|
| **ID do caso** | LAB-2026-002 |
| **Analista** | Layse Sampaio — SOC N1 em formação |
| **Trilha / módulo** | TryHackMe SOC Analyst Level 1 · Módulo 2 — SOC Team Internals |
| **Sala** | [SOC L1 Alert Reporting](https://tryhackme.com/room/socl1alertreporting) (Easy, ~60 min) |
| **Data da investigação** | 18/12/2026 |
| **Fonte dos alertas** | Dashboard SIEM da sala (ambiente simulado) |
| **Alertas reportados** | 5 — 4 verdadeiros positivos, 1 falso positivo |
| **Tempo de fila** | Registro completo na mesma sessão, sem alertas pendentes |
| **Status final** | 4 casos escalados ao L2 com evidências; 1 fechado com justificativa |

> **Nota de escopo:** ambiente de laboratório simulado, para portfólio profissional. Nenhum dado real de empresa ou pessoa. Todos os nomes, hosts e indicadores pertencem ao cenário da sala.

### Sumário
1. [Resumo executivo](#1-resumo-executivo)
2. [Competências demonstradas](#2-competências-demonstradas)
3. [Metodologia de registro](#3-metodologia-de-registro)
4. [A fila recebida](#4-a-fila-recebida)
5. [Análise detalhada dos alertas](#5-análise-detalhada-dos-alertas)
6. [Matriz de risco e priorização](#6-matriz-de-risco-e-priorização)
7. [Indicadores de comprometimento](#7-indicadores-de-comprometimento-iocs)
8. [Plano de ação recomendado](#8-plano-de-ação-recomendado)
9. [Melhoria de detecção](#9-melhoria-de-detecção-detection-engineering)
10. [Métricas do registro](#10-métricas-do-registro)
11. [Lições aprendidas](#11-lições-aprendidas)
12. [Apêndice — glossário EN/PT](#12-apêndice--glossário-enpt)

---

## 1. Resumo executivo

Se o Lab 01 foi sobre **decidir** o veredito, este lab é sobre **registrar** a decisão de um jeito que outra pessoa consiga agir sem refazer o meu trabalho. Recebi uma fila de 5 alertas no SIEM e reportei os cinco usando os **5 Ws** — *Who, What, When, Where, Why* (quem, o quê, quando, onde e por que importa) — com linha do tempo, evidências e a próxima pergunta aberta para quem recebe a escalação.

Quatro alertas eram **verdadeiros positivos** e foram escalados ao L2: um documento de RH compartilhado para e-mail externo após bloqueio de DLP, um phishing entregue ao gerente de TI com anexo compactado, comandos de descoberta de domínio a partir de uma shell reversa num servidor Exchange e uma varredura web de quase 900 mil requisições contra recursos corporativos. O quinto alerta, justamente o de maior severidade (**High**), era **falso positivo**: o sistema operacional verificando a própria conectividade.

**Resultado:** 4 incidentes reais escalados com evidências · 1 ruído fechado com justificativa · 0 alertas pendentes · 100% dos casos registrados com os 5 Ws.

## 2. Competências demonstradas

| Competência SOC N1 | Como foi aplicada neste lab |
|---|---|
| Registro estruturado (5 Ws) | Quem, o quê, quando, onde e por que importa em todos os casos |
| Linha do tempo | Fatos ordenados para revelar intenção provável (ex.: bloqueio de DLP → compartilhamento) |
| Correlação de alertas | Mesmo host Exchange ligado entre os Casos 3 e 4 da fila |
| Classificação de veredito | Verdadeiro/falso positivo justificado com evidência, nunca por severidade isolada |
| Escalação acionável | Cada escalação termina com a pergunta aberta que o L2 deve responder |
| Documentação de fechamento | Falso positivo fechado com justificativa completa, para não reabrir amanhã |
| MITRE ATT&CK | Técnicas mapeadas nos casos verdadeiros positivos |
| Melhoria de detecção | Sugestões de ajuste de regra para reduzir ruído (seção 9) |

## 3. Metodologia de registro

Fluxo aplicado a cada alerta, alinhado à prática de SOC N1:

1. **Priorizar** — ordenar a fila por severidade; em empate, o alerta mais antigo primeiro.
2. **Verificar** — confirmar o fato e o contexto: usuário, host, processo, destino e rede.
3. **Registrar os 5 Ws** — quem fez, o quê, quando, onde e por que importa, com horários e identificadores exatos.
4. **Ordenar a linha do tempo** — a sequência dos fatos vale mais que qualquer adjetivo ("suspeito" não é evidência).
5. **Decidir e escalar** — fechar falso positivo com justificativa ou escalar verdadeiro positivo ao L2 com IOCs, recomendações e a pergunta aberta que falta responder.

## 4. A fila recebida

| Hora | Alerta | Severidade | Status |
|---|---|---|---|
| 19:56 | Spike of Domain Discovery Commands | Medium | In Progress — True Positive (L2) |
| 19:23 | Email Marked as Phishing after Delivery | Medium | In Progress — True Positive (L2) |
| 19:10 | Web Scanning of Corporate Resources | Low | In Progress — True Positive (L2) |
| 18:30 | Sensitive Document Share to External | Medium | In Progress — True Positive (L2) |
| 18:02 | Fast Beaconing to Untrusted Domain | High | Closed — False Positive (L1) |

![Fila de alertas do SIEM](evidencias/02-alert-reporting/fila-siem.png)
*Figura 1 — Fila completa do SIEM: cinco alertas, quatro True Positive escalados e um False Positive fechado.*

## 5. Análise detalhada dos alertas

### 5.1 Sensitive Document Share to External — Medium → **True Positive (escalado ao L2/Compliance)**

| Campo | Valor |
|---|---|
| Usuário | Martin Boslan (`m.boslan@tryhackme.thm`) — líder de RH (HR Department) |
| Arquivo | `Employee Records (Updated)` — planilha, pasta HR Internal (Google Drive) |
| Destinatário | `shadow18362@protonmail.thm` (ProtonMail externo, não identificado) |
| Dispositivo | `LPT-HR-0888` (confiável) |
| Horário | 27/03/2025, 18:30 UTC |

**Os 5 Ws:** **quem** — o líder de RH; **o quê** — compartilhou a planilha de registros de funcionários para fora da organização; **quando** — 18:30 UTC, um minuto depois de tentar baixar a pasta inteira do RH e ser **bloqueado pela solução de DLP**; **onde** — Google Workspace corporativo, a partir de dispositivo confiável; **por que importa** — registros de funcionários são dados pessoais sensíveis, e a sequência *tentativa de download em massa bloqueada → compartilhamento externo* é o padrão que separa um clique isolado de uma possível exfiltração intencional.

**Análise:** a descrição do alerta registra violação de política corporativa com reporte ao departamento de **Compliance**. Não houve eventos seguintes observados, mas a ausência de eventos posteriores não reduz a gravidade: o dado já saiu do perímetro.

**MITRE ATT&CK:**
- **T1567** — Exfiltration Over Web Service

**Decisão:** verdadeiro positivo, **escalado ao L2/Compliance** com identidade, arquivo, destinatário, horário, dispositivo e o fato anterior do bloqueio de DLP. **Pergunta aberta para o L2:** o compartilhamento foi acessado/baixado pelo destinatário externo, e há outros compartilhamentos do mesmo usuário?

![Detalhes do alerta de documento sensível](evidencias/02-alert-reporting/caso1-documento.png)
*Figura 2 — Detalhes do Caso 1: usuário, arquivo, destinatário externo e o comentário com a linha do tempo.*

### 5.2 Email Marked as Phishing after Delivery — Medium → **True Positive (escalado ao L2)**

| Campo | Valor |
|---|---|
| Remetente | "Microsoft Support" `<support@microsoft.com>` (forjado) |
| Destinatário | Eddie Huffman (`e.huffman@tryhackme.thm`) — gerente de TI |
| Assunto | Important Update: Microsoft Teams Pricing Increase |
| Anexo | `REPORT.rar` · sem URLs |
| Autenticação | **SPF: Fail · DKIM: Fail** |
| Horário | 27/03/2025, 19:23 |

**Os 5 Ws:** **quem** — remetente forjado como suporte da Microsoft, mirando o gerente de TI; **o quê** — e-mail com isca de urgência financeira ("600% price increase; urgent notice; download the report") e anexo compactado; **quando** — entregue antes de ser classificado como phishing pela análise automatizada; **onde** — caixa de entrada corporativa do destinatário; **por que importa** — SPF e DKIM falhando provam que o remetente não é quem diz ser, o alvo é quem tem acesso e autoridade para agir, e a detecção **após a entrega** abre uma janela em que o anexo pode ter sido aberto.

**Análise:** indicadores convergentes — spoofing com autenticação falhando, urgência como isca, `.rar` como vetor, alvo de alto valor e entrega confirmada antes da detecção.

**MITRE ATT&CK:**
- **T1566.001** — Phishing: Spearphishing Attachment

**Decisão:** verdadeiro positivo, **escalado ao L2** com remetente, destinatário, assunto, anexo, resultado SPF/DKIM e horários de entrega versus classificação. **Pergunta aberta para o L2:** o anexo foi aberto ou executado no endpoint do destinatário, e houve outros destinatários da mesma campanha?

![Detalhes do alerta de phishing](evidencias/02-alert-reporting/caso2-phishing.png)
*Figura 3 — Detalhes do Caso 2: remetente forjado, anexo REPORT.rar e SPF/DKIM falhando.*

### 5.3 Spike of Domain Discovery Commands — Medium → **True Positive (escalado ao L2, contenção)**

| Campo | Valor |
|---|---|
| Host | `DMZ-MSEXCHANGE-2013` — Windows Server 2012 R2 |
| Usuário de execução | `NT AUTHORITY\SYSTEM` |
| Comandos | `dir` · `hostname` · `whoami /priv` · `net group "Domain Admins" /domain` · `nltest /dclist:tryhackme.thm` |
| Cadeia de processos | `w3wp.exe` (IIS) → `C:\Users\Public\revshell.exe` → `cmd.exe` |
| Horário | 27/03/2025, 19:56 |

**Os 5 Ws:** **quem** — processo executando como SYSTEM no servidor de e-mail, não um usuário comum; **o quê** — sequência clássica de reconhecimento de Active Directory, incluindo enumerar os Domain Admins e localizar os controladores de domínio; **quando** — 19:56; **onde** — servidor Exchange na DMZ; **por que importa** — a **cadeia de processos** conta a história: o processo web (IIS) gerou um `revshell.exe` numa pasta pública, que abriu o `cmd.exe` que rodou a descoberta. Isso não é manutenção de TI: é um atacante já dentro, mapeando o domínio a partir de um servidor exposto e antigo.

**Análise:** comando isolado pode ser inocente; processo pai é que denuncia. A descrição do alerta é direta: salvo confirmação de atividade legítima, o dispositivo provavelmente está comprometido e requer **contenção imediata**.

**MITRE ATT&CK:**
- **T1087** — Account Discovery
- **T1069** — Permission Groups Discovery

**Decisão:** verdadeiro positivo, **escalado ao L2 com urgência** com host, sistema operacional, usuário de execução, comandos exatos e a árvore de processos — é ela que prova o comprometimento e orienta a contenção. **Pergunta aberta para o L2:** qual foi o vetor de entrada no Exchange (webshell?) e há movimento lateral a partir dele?

![Detalhes do alerta de descoberta de domínio](evidencias/02-alert-reporting/caso3-discovery.png)
*Figura 4 — Detalhes do Caso 3: comandos de descoberta e a cadeia de processos no Exchange.*

### 5.4 Web Scanning of Corporate Resources — Low → **True Positive (escalado ao L2)**

| Campo | Valor |
|---|---|
| IP de origem | `5.178.87.180` |
| Alvos | `DMZ-WEBFRONT-PRD` · `DMZ-WEBAPI-PRD` · `DMZ-MSEXCHANGE-2013` |
| Volume | **893.700 requisições** · 112.568 URLs únicas |
| Amostra | `https://www.tryhackme.thm/products?id=1' OR '1'='1` (SQL injection) |
| Horário | Início 18:30 UTC, continuando às 19:10 |

**Os 5 Ws:** **quem** — ator externo no IP `5.178.87.180`; **o quê** — varredura agressiva com padrão de ataque (XSS, SQLi, CVEs recentes); **quando** — desde as 18:30 UTC e ainda em andamento no momento do alerta; **onde** — site corporativo, API e servidor Exchange; **por que importa** — scan de botnet comum é ruído de fundo, mas quase 900 mil requisições direcionadas são reconhecimento ativo de ataque dirigido — e um dos alvos é o mesmo Exchange comprometido do Caso 3.

**Análise:** severidade Low não significa ignorar. Volume + alvo + contexto mudam o peso do alerta, e conectar alertas da mesma fila no registro é trabalho do L1, não só do L2.

**MITRE ATT&CK:**
- **T1190** — Exploit Public-Facing Application (reconhecimento/exploração de aplicação exposta)

**Decisão:** verdadeiro positivo, **escalado ao L2** com IP, alvos, volume, janela de tempo e amostra de payload. **Pergunta aberta para o L2:** houve requisição com resposta de sucesso indicando exploração bem-sucedida, especialmente no Exchange sem patch?

![Detalhes do alerta de varredura web](evidencias/02-alert-reporting/caso4-webscan.png)
*Figura 5 — Detalhes do Caso 4: IP de origem, alvos, volume de requisições e amostra de payload.*

### 5.5 Fast Beaconing to Untrusted Domain — High → **False Positive (fechado pelo L1)**

| Campo | Valor |
|---|---|
| Host | `prd-nginx-gc-8010` — servidor Nginx, Ubuntu 20.04 |
| Processo | `/usr/bin/NetworkManager` |
| Destino | `connectivity-check.ubuntu.com:443` |
| Padrão | 30 conexões · período estático de 60,5 segundos |
| Horário | 27/03/2025, 18:02 |

**Os 5 Ws:** **quem** — o NetworkManager do próprio sistema operacional; **o quê** — conexões periódicas no padrão que a regra associa a beaconing de C2; **quando** — 18:02; **onde** — servidor Nginx de produção, saída para domínio oficial da Ubuntu; **por que não é incidente** — o destino é o domínio oficial de verificação de conectividade da Ubuntu e o processo de origem é confiável: é o comportamento esperado do sistema, não um canal de comando e controle.

**Análise:** destino legítimo + processo de origem confiável + padrão explicado pelo funcionamento normal do Ubuntu. O alerta de maior severidade da fila foi o único benigno — severidade indica potencial; contexto decide o veredito.

**Decisão:** falso positivo, **fechado pelo L1** com justificativa completa registrada — domínio, processo, período e por que é esperado — para que o próximo analista não reabra o mesmo alerta amanhã.

![Detalhes do alerta de beaconing](evidencias/02-alert-reporting/caso5-beaconing.png)
*Figura 6 — Detalhes do Caso 5: domínio oficial da Ubuntu e processo NetworkManager, justificando o fechamento.*

## 6. Matriz de risco e priorização

| Ordem | Alerta | Severidade da regra | Risco real após análise | Veredito | Ação |
|---|---|---|---|---|---|
| 1º | Spike of Domain Discovery Commands | Medium | **Alto — shell reversa ativa no Exchange** | True Positive | Escalado ao L2 (contenção) |
| 2º | Sensitive Document Share to External | Medium | **Alto — dado sensível fora do perímetro** | True Positive | Escalado ao L2/Compliance |
| 3º | Email Marked as Phishing after Delivery | Medium | Alto — anexo entregue ao gerente de TI | True Positive | Escalado ao L2 |
| 4º | Web Scanning of Corporate Resources | Low | Médio — reconhecimento dirigido em andamento | True Positive | Escalado ao L2 |
| 5º | Fast Beaconing to Untrusted Domain | High | Baixo — comportamento esperado do SO | False Positive | Fechado (L1) |

**Leitura da matriz:** a ordem de risco real inverte a ordem das etiquetas — o High era ruído, um Low era ataque em andamento e os três Medium escondiam os incidentes mais graves. Priorizar pela severidade organiza a fila; registrar com contexto é o que protege a empresa.

## 7. Indicadores de comprometimento (IOCs)

| Tipo | Valor | Observação |
|---|---|---|
| E-mail externo | `shadow18362@protonmail.thm` | Destinatário do documento de RH — investigar acessos |
| Arquivo | `Employee Records (Updated)` | Planilha de registros de funcionários exfiltrada |
| Usuário | `m.boslan@tryhackme.thm` | Compartilhou após bloqueio de DLP — Compliance |
| Remetente forjado | `support@microsoft.com` (SPF/DKIM fail) | Campanha de phishing — buscar outros destinatários |
| Anexo | `REPORT.rar` | Vetor do phishing — verificar abertura/execução |
| Host | `DMZ-MSEXCHANGE-2013` | Shell reversa + descoberta de AD — conter e investigar |
| Arquivo | `C:\Users\Public\revshell.exe` | Processo pai da descoberta — quarentenar e hunt |
| IP | `5.178.87.180` | Origem da varredura web — bloquear e revisar logs |

## 8. Plano de ação recomendado

| # | Ação | Responsável | Prioridade |
|---|---|---|---|
| 1 | Conter/isolado o Exchange `DMZ-MSEXCHANGE-2013`; quarentenar `revshell.exe` | SOC L2 | Imediata |
| 2 | Revogar o compartilhamento externo e auditar acessos do usuário de RH | SOC L2 / Compliance | Imediata |
| 3 | Verificar abertura do `REPORT.rar` e buscar a campanha em todas as caixas | SOC L2 | Imediata |
| 4 | Bloquear `5.178.87.180` e revisar respostas de sucesso da varredura | SOC / Redes | Mesmo dia |
| 5 | Hunt de `revshell.exe` e dos comandos de descoberta em outros hosts | SOC L1/L2 | Mesmo dia |
| 6 | Ajustar regras ruidosas (seção 9) | Engenharia SOC | Backlog |

## 9. Melhoria de detecção (detection engineering)

Registro bom também alimenta a melhoria das regras. Sugestões a partir deste lab:

- **Beaconing:** allowlist para domínios oficiais de verificação de conectividade (`connectivity-check.ubuntu.com` e equivalentes) quando o processo de origem for o gerenciador de rede do SO. Padrão periódico sozinho gera ruído previsível em frota Linux.
- **Varredura web:** elevar a severidade quando o volume passar de um limiar (ex.: >100 mil requisições) ou quando o alvo incluir ativo crítico sem patch — um Low com 893.700 requisições não deveria esperar atrás de alertas menores.
- **Compartilhamento externo:** correlacionar com eventos de DLP do mesmo usuário na mesma janela; bloqueio seguido de compartilhamento deveria nascer com severidade maior.
- **Phishing pós-entrega:** o registro deveria nascer já com a lista de todos os destinatários da campanha, não só do primeiro detectado.

## 10. Métricas do registro

| Métrica | Valor |
|---|---|
| Alertas na fila | 5 |
| Alertas reportados e concluídos | 5 (100%) |
| Verdadeiros positivos | 4 (80%) |
| Falsos positivos | 1 (20%) |
| Casos escalados ao L2 | 4, com IOCs, recomendações e pergunta aberta |
| Casos com registro nos 5 Ws | 5 (100%) |
| Alertas pendentes ao final | 0 |

## 11. Lições aprendidas

- **Triagem decide; relatório convence:** o veredito só vira valor quando quem recebe consegue agir sem reabrir o SIEM.
- **Os 5 Ws são o esqueleto** de qualquer registro: quem, o quê, quando, onde e por que importa — com horários e identificadores exatos.
- **Linha do tempo vale mais que adjetivo:** "tentou baixar a pasta, foi bloqueado, compartilhou um minuto depois" diz mais que "comportamento suspeito".
- **Incerteza se registra, não se esconde:** "não sabemos se o anexo foi aberto" é informação operacional, e toda escalação deve terminar com a próxima pergunta certa.
- **Alertas da mesma fila se conectam:** o Exchange do Caso 3 é alvo do Caso 4 — correlacionar é trabalho do L1.
- **Fechar também é reportar:** falso positivo bem justificado economiza o tempo da equipe inteira; e o High da fila era justamente o benigno.

## 12. Apêndice — glossário EN/PT

| Termo (EN) | Significado |
|---|---|
| Alert reporting | Registro/relato de alertas: documentar fato, contexto e decisão para a equipe agir |
| 5 Ws | Who, What, When, Where, Why — quem, o quê, quando, onde e por que importa |
| True positive | Verdadeiro positivo: alerta que corresponde a atividade maliciosa real |
| False positive | Falso positivo: alerta disparado por atividade legítima |
| Escalation | Escalação: passar o caso ao próximo nível (L2) com evidências |
| DLP | Data Loss Prevention: solução que bloqueia saída de dados sensíveis |
| SPF / DKIM | Verificações de autenticação de e-mail; falha indica remetente forjado |
| Beaconing | Conexões periódicas de um implante com seu servidor de comando (C2) |
| Reverse shell | Shell reversa: acesso remoto em que a máquina vítima conecta de volta ao atacante |
| IOC | Indicador de comprometimento (IP, domínio, arquivo, e-mail) |

## Ferramentas e referências

- TryHackMe — sala SOC L1 Alert Reporting (dashboard SIEM da sala)
- MITRE ATT&CK — T1567 (Exfiltration Over Web Service), T1566.001 (Spearphishing Attachment), T1087 (Account Discovery), T1069 (Permission Groups Discovery), T1190 (Exploit Public-Facing Application)

---

### Sobre a analista

**Layse Sampaio** — tecnóloga em ADS, pós-graduanda em Cibersegurança, em transição para SOC N1. Este é o segundo relatório da série de labs da trilha TryHackMe SOC Analyst Level 1, na sequência do [Lab 01 — SOC L1 Alert Triage](01-soc-l1-alert-triage.md). Próximo: **SOC Simulator (phishing)** — triagem e registro na mesma fila.

*Relatório de laboratório — parte do portfólio [soc-labs](https://github.com/Layse-SOC/soc-labs).*
