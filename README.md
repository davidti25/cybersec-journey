# 🛡️ CyberSec Journey — Blue Team & SOC

Repositório dedicado à minha jornada prática de evolução em **Cibersegurança Defensiva (Blue Team / SOC)**, documentando laboratórios controlados, monitoramento de segurança, análise de logs em ambientes híbridos (**Linux** e **Windows**), playbooks operacionais e relatórios de investigação de incidentes.

> ⚠️ **Aviso Ético (Disclaimer):** Todas as simulações, comandos e testes documentados neste repositório são executados exclusivamente em ambientes de laboratório próprios e isolados, com finalidade educacional e defensiva.

---

## 🎯 Áreas de Foco & Stack

| Pilar | Tecnologias e Conceitos |
|---|---|
| **SIEM / XDR & Defesa** | Wazuh (Manager, Indexer, Dashboard, FIM, SCA, Rules & Decoders), Microsoft Defender XDR |
| **Monitoramento & ITSM** | Zabbix, Grafana, GLPI (fluxo de triagem e registro de incidentes) |
| **Sistemas & Logs** | Linux (`systemd`/`journalctl`, `/var/log/auth.log`, `ufw`), Windows 10/11 (Security Event Logs) |
| **Redes & Fundamentos** | TCP/IP, portas e protocolos, análise de tráfego, controle de acesso, MITRE ATT&CK |

---

## 🎓 Trilhas, Cursos e Credenciais

| Plataforma | Trilha / Credencial | Status | Evidência / Notas |
|---|---|---|---|
| **Cisco Networking Academy** | Fundamentos de Segurança Cibernética (*Cybersecurity Essentials* — 27 módulos) | 🔄 Em andamento (`0/27`) | [Anotações](./study-notes/cisco-cybersecurity-essentials/README.md) |
| **Fortinet Training Institute** | Fortinet NSE 1 — Fundamentos de Cibersegurança | ⏳ Planejado | — |
| **Microsoft Learn** | Applied Skills: Defend against cyberthreats with Microsoft Defender XDR | ⏳ Planejado | — |
| **DIO (Digital Innovation One)** | Desafios Práticos de Cibersegurança | 🔄 Em andamento | [Lab Medusa](./labs/medusa-brute-force/README.md) |

---

## 📂 Estrutura do Repositório

```text
cybersec-journey/
├── labs/                     # Laboratórios práticos e simulações controladas
│   └── medusa-brute-force/   # Auditoria de credenciais (FTP/SMB) e mitigações defensivas
├── wazuh/                    # Home lab Wazuh SIEM/XDR (Docker, agentes, FIM, SCA, logtest)
├── playbooks/                # Playbooks operacionais de triagem e resposta a incidentes
├── incident-reports/         # Relatórios estruturados de investigação (Timeline, IoCs, MITRE)
└── study-notes/              # Resumos próprios e guia de fundamentos (Linux, Redes, Logs)
```

---

## 🧪 Laboratórios & Documentos em Destaque

- [🛡️ Simulação de Ataques de Força Bruta e Mitigações com Medusa e Kali Linux](./labs/medusa-brute-force/README.md)
- [📡 Home Lab Wazuh SIEM/XDR (Arquitetura, Agentes e Detecções)](./wazuh/README.md)
- [📚 Anotações — Cisco Fundamentos de Segurança Cibernética (27 módulos)](./study-notes/cisco-cybersecurity-essentials/README.md)
- [🧠 Fundamentos Técnicos na Prática (Linux, Redes, Event IDs e Wazuh)](./study-notes/fundamentos-sem-muleta.md)
- [📖 Template de Playbook de Triagem SOC](./playbooks/TEMPLATE-playbook.md)
- [🚨 Template de Relatório de Investigação de Incidente](./incident-reports/TEMPLATE-incident-report.md)
