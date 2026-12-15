# 📡 Home Lab — Wazuh SIEM & XDR

Documentação do meu laboratório prático de **Wazuh** (single-node em ambiente isolado), focado em monitoramento de segurança para endpoints **Linux** e **Windows 10/11**.

---

## 🏗️ Arquitetura do Lab

```mermaid
flowchart LR
    A1["Agente Linux (VM / Container)"] -->|"1514/1515 TCP"| M["Wazuh Manager"]
    A2["Agente Windows 10/11 (VM)"] -->|"1514/1515 TCP"| M
    M --> I["Wazuh Indexer"]
    I --> D["Wazuh Dashboard (443/TCP)"]
```

---

## 📋 Roteiro de Experimentos Planejados

- [ ] **01. Deploy Single-Node (Docker Compose):** subida dos containers (`manager`, `indexer`, `dashboard`), geração de certificados e verificação de saúde.
- [ ] **02. Conexão de Agentes (Linux e Windows):** registro via porta `1515/TCP`, validação de envio na `1514/TCP` e inspeção de `/var/ossec/logs/ossec.log`.
- [ ] **03. FIM (File Integrity Monitoring):** monitorar alterações em arquivos críticos e capturar o alerta com hash antes/depois.
- [ ] **04. SCA (Security Configuration Assessment):** analisar pontuação de hardening CIS em endpoints Linux e Windows.
- [ ] **05. Detecção de Força Bruta SSH + `wazuh-logtest`:** simular tentativas falhas em ambiente isolado e rastrear o fluxo `Log → Decoder → Rule → MITRE ATT&CK`.

---

## 🔗 Referências Oficiais

- [Wazuh Architecture](https://documentation.wazuh.com/current/getting-started/architecture.html)
- [Wazuh Deployment on Docker](https://documentation.wazuh.com/current/deployment-options/docker/wazuh-container.html)
- [Wazuh Proof of Concept Guide](https://documentation.wazuh.com/current/proof-of-concept-guide/index.html)
