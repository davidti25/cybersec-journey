# 🧠 Fundamentos Técnicos na Prática (Linux, Redes, Windows & Wazuh)

Guia vivo de consulta e treino diário focado em **autonomia técnica real** — entender o porquê de cada comando, log e porta sem depender de copiar e colar respostas prontas.

---

## 🐧 1. Linux Essencial para Defesa e Troubleshooting

- [ ] **Serviços e logs do sistema:** `systemctl status <servico>`, `journalctl -u <servico> -n 50 --no-pager`
- [ ] **Portas abertas e processos:** `ss -tulnp` *(saber explicar `-t`, `-u`, `-l`, `-n`, `-p`)*
- [ ] **Análise de logs de autenticação:** `grep`, `tail -f`, `awk`, `sort`, `uniq -c` em `/var/log/auth.log` ou `journalctl -u ssh`
- [ ] **Permissões:** diferença prática entre `chmod 600`, `chmod 644` e `chmod 755`
- [ ] **Saúde do host:** `df -h`, `du -sh`, `free -h`, `top` / `htop`
- [ ] **Firewall e testes de porta:** `ufw status verbose`, `nc -zv <IP> <PORTA>`, `curl -I`

---

## 🌐 2. Redes e Portas Críticas

Fluxo padrão de troubleshooting quando um agente não conecta ao servidor:
> **IP (`ip a`) → Rota (`ip r`) → DNS (`dig`/`nslookup`) → Porta/Firewall (`nc -zv`) → Serviço escutando (`ss -tulnp`) → Log do serviço**

| Porta / Protocolo | Serviço | Relevância em Blue Team / Infra |
|---|---|---|
| `22/TCP` | SSH | Alvo constante de brute force em hosts Linux |
| `53/UDP+TCP` | DNS | Resolução de nomes e possível túnel/exfiltração |
| `80/443 TCP` | HTTP/HTTPS | Interfaces web (GLPI, Zabbix, Wazuh Dashboard) |
| `445/TCP` | SMB | Compartilhamento Windows; alvo clássico de movimentação lateral |
| `3000/TCP` | Grafana | Dashboards de observabilidade (porta padrão) |
| `3389/TCP` | RDP | Acesso remoto Windows; alvo frequente de brute force |
| `1514/TCP` | Wazuh Agent → Manager | Envio de eventos e logs para o SIEM |
| `1515/TCP` | Wazuh Enrollment | Registro inicial de novos agentes |
| `55000/TCP` | Wazuh API | Integrações e gerenciamento via API |
| `10050/10051 TCP` | Zabbix Agent / Server | Coleta de métricas de disponibilidade e saúde |

---

## 🪟 3. Windows Security Event IDs Essenciais

| Event ID | Log | Significado | Atenção em SOC |
|---|---|---|---|
| `4624` | Security | Logon bem-sucedido | Observar `Logon Type` (`2` local, `3` rede, `10` RDP) |
| `4625` | Security | Falha de logon | Pico repentino indica brute force / password spraying |
| `4672` | Security | Privilégios especiais atribuídos | Acesso com privilégio administrativo |
| `4688` | Security | Novo processo criado | Base para detectar PowerShell/execuções suspeitas |
| `4720` | Security | Nova conta de usuário criada | Possível criação de conta de persistência |
| `7045` | System | Novo serviço instalado | Técnica clássica de persistência em endpoints Windows |

---

## 📡 4. Arquitetura e Arquivos-Chave do Wazuh

Fluxo completo de um evento até virar alerta:
> **Endpoint (Windows/Linux) → Wazuh Agent → Wazuh Manager (`1514/TCP`) → Decoder (extrai campos) → Rule (nível 0–15 + MITRE ATT&CK) → Wazuh Indexer → Wazuh Dashboard**

| Caminho no Manager | Função |
|---|---|
| `/var/ossec/etc/ossec.conf` | Arquivo principal de configuração |
| `/var/ossec/logs/ossec.log` | Logs internos do próprio Wazuh (primeiro lugar para debug) |
| `/var/ossec/logs/alerts/alerts.json` | Alertas gerados em formato estruturado JSON |
| `/var/ossec/etc/rules/local_rules.xml` | Regras de detecção customizadas |
| `/var/ossec/bin/wazuh-logtest` | Ferramenta interativa para testar decoders e regras manualmente |
