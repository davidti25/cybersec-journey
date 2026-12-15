# 📖 Playbook Operacional — [Título do Cenário]

> **Exemplo de uso:** Triagem de Força Bruta SSH em Host Linux / Triagem de Execução Suspeita ou Phishing em Estação Windows 10/11.

## 1. Gatilho (Quando acionar)
- **Origem do alerta:** [Ex.: Wazuh Rule ID / Alerta nível >= 10 / Microsoft Defender XDR / Chamado aberto no GLPI]
- **Escopo:** [Ex.: Servidores Linux / Estações Windows 10/11]

## 2. Coleta Inicial (5 minutos)
- [ ] Identificar hostname, IP, usuário envolvido e horário exato do evento.
- [ ] Correlacionar disponibilidade/saúde do host no monitoramento (Zabbix/Grafana) com eventos de segurança (Wazuh/Logs).
- [ ] Verificar se houve **autenticação bem-sucedida** ou execução subsequente após as falhas:
  - **Windows:** Event IDs `4625` → `4624`, `4688`, `4720`, `7045`.
  - **Linux:** `/var/log/auth.log`, `journalctl -u ssh`, `last` / `lastb`.
- [ ] Validar se o IP/processo de origem é interno legítimo (script, backup, manutenção) ou suspeito.

## 3. Classificação (Triagem)
- **Falso Positivo / Benigno:** documentar evidência, ajustar exceção/credencial se aplicável e encerrar registro.
- **Verdadeiro Positivo:** avançar imediatamente para **Contenção**.

## 4. Contenção, Registro e Escalonamento
- [ ] Conter a origem (bloquear IP no firewall, isolar endpoint ou desabilitar conta afetada).
- [ ] Preservar evidências (trechos de log bruto, JSON do alerta, hashes e capturas de tela).
- [ ] Registrar/atualizar o **Incidente de Segurança** na ferramenta de ITSM (**GLPI**) contendo severidade, ativo afetado, linha do tempo e ações aplicadas.

## 5. Pós-Incidente (Prevenção)
- [ ] Validar normalidade do serviço no monitoramento (Zabbix/Grafana).
- [ ] Revisar regra de detecção no SIEM (Wazuh) e itens de hardening (SCA / políticas de acesso) para evitar recorrência.
