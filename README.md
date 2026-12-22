<div align="center">

# soc-labs

### Labs e relatórios de estudo em SOC N1 · Layse Sampaio

**Triagem de alertas, evidências e reporting — material de estudo, sem experiência profissional em SOC**

<img src="https://cdn.simpleicons.org/linux/ffffff" height="36" alt="Linux" />
<img src="https://cdn.simpleicons.org/python/ffffff" height="36" alt="Python" />
<img src="https://cdn.simpleicons.org/git/ffffff" height="36" alt="Git" />
<img src="https://cdn.simpleicons.org/github/ffffff" height="36" alt="GitHub" />

</div>

---

## Sobre

Este repositório reúne meus labs e relatórios de estudo em **SOC N1 / Blue Team**, feitos a partir da trilha **SOC Analyst Level 1** do TryHackMe. Aqui eu pratico e documento o básico bem feito: olhar um alerta no SIEM, buscar contexto, decidir se é verdadeiro ou falso positivo, registrar as evidências e escrever um reporte claro para o próximo nível.

> **Transparência:** sou estudante em formação, **sem experiência profissional em SOC** e sem certificações concluídas até aqui. Tudo neste repositório é material de estudo — os cenários são de laboratório, e os relatórios mostram o meu raciocínio de triagem, não casos reais de uma empresa.

## O que você encontra aqui

- **Lab 01 — Alert Triage:** 3 alertas analisados, 1 verdadeiro positivo escalado e 2 falsos positivos fechados · [relatório](relatorios/01-soc-alert-triage.md)
- **Lab 02 — SOC Analyst Intro:** introdução ao papel do analista SOC e ao fluxo de trabalho · [relatório](relatorios/02-soc-analyst-intro.md)
- **Análise de phishing:** em breve, seguindo a mesma estrutura dos labs anteriores
- **Templates e evidências:** modelos de reporte e registros usados nos relatórios · [templates](templates/) · [evidências](relatorios/evidencias/)

## Como eu trabalho um alerta

```text
SIEM → contexto → veredito TP/FP → MITRE → IOCs → 5 Ws → L2
```

1. **Contexto primeiro:** quem, o quê, quando e onde o alerta aconteceu, antes de qualquer veredito.
2. **Veredito com evidência:** verdadeiro positivo (TP) ou falso positivo (FP), sempre apontando o que sustenta a decisão.
3. **MITRE ATT&CK e IOCs:** mapear a técnica quando ela aparece e listar os indicadores observados.
4. **Reporte nos 5 Ws e escalação:** resumo claro do caso e, quando é TP, escalação para o L2 com o que já foi verificado.

O **Lab 01 é o template de estrutura** dos relatórios deste repositório: os próximos labs seguem o mesmo formato de contexto, evidências, veredito, MITRE, IOCs, 5 Ws e escalação.

## Labs e relatórios

| Lab | Tema | O que foi feito | Status |
|---|---|---|---|
| [01 — Alert Triage](relatorios/01-soc-alert-triage.md) | Triagem de alertas no SIEM | 3 alertas: 1 TP escalado, 2 FP fechados | Concluído |
| [02 — SOC Analyst Intro](relatorios/02-soc-analyst-intro.md) | Papel do analista SOC | Introdução ao fluxo de trabalho do SOC N1 | Concluído |
| Análise de phishing | Phishing | — | Em breve |

## Estrutura do repositório

```text
soc-labs/
├── relatorios/          # relatórios dos labs, com evidências
│   └── evidencias/
└── templates/           # modelos de reporte reutilizáveis
```

## Ferramentas e plataformas estudadas

| Área | O que estou estudando |
|---|---|
| Plataforma | TryHackMe — trilha SOC Analyst Level 1 |
| Triagem | Alertas de SIEM, veredito TP/FP e escalação para L2 |
| Framework | MITRE ATT&CK (mapeamento de técnicas) |
| Reporting | IOCs, 5 Ws e reporte de incidentes |
| Base | Linux, redes e Python |

## Contato

- GitHub: [@Layse-SOC](https://github.com/Layse-SOC)
- LinkedIn: [Layse Sampaio](https://www.linkedin.com/in/layse-sampaio/)
- TryHackMe: [layse.sampaio](https://tryhackme.com/p/layse.sampaio)

<sub>🐺 Nas horas vagas, um joguinho original de navegador: [Lobinho SOC Arcade](https://github.com/Layse-SOC/lobinho-soc-arcade).</sub>
