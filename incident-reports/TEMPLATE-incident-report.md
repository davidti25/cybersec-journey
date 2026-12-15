# 🚨 Relatório de Investigação de Incidente — [ID / Título]

- **Data/Hora da Detecção:** `YYYY-MM-DD HH:MM (BRT)`
- **Analista:** David
- **Origem do Alerta:** [Ex.: Wazuh Rule ID / Microsoft Defender XDR / Lab]
- **Ativo Afetado:** [Hostname / IP de laboratório / SO]
- **Severidade:** `[Baixa | Média | Alta | Crítica]`
- **Veredito Final:** `[Verdadeiro Positivo | Falso Positivo | Benigno]`

---

## 1. Resumo Executivo
[Descreva em 3 a 4 linhas o que ocorreu, o impacto observado e a ação tomada.]

---

## 2. Linha do Tempo (Timeline)

| Horário | Evento Observado | Fonte do Log |
|---|---|---|
| `HH:MM:SS` | [Ex.: 20 falhas consecutivas de autenticação SSH] | `/var/log/auth.log` / Wazuh |
| `HH:MM:SS` | [Ex.: Disparo de alerta de força bruta] | Wazuh Dashboard |

---

## 3. Indicadores de Comprometimento (IoCs) e Mapeamento

- **IP(s) de Origem:** `...`
- **Usuário(s) Alvo:** `...`
- **Arquivo / Processo / Hash:** `...`
- **MITRE ATT&CK:** [Ex.: `T1110` — Brute Force]

---

## 4. Evidências Técnicas
```text
[Colar aqui trecho sanitizado do log bruto ou alerta JSON analisado]
```

---

## 5. Contenção, Remediação e Lições Aprendidas
1. **Contenção imediata:** [Ex.: bloqueio de IP / desabilitação de conta / isolamento do host]
2. **Remediação:** [Ex.: desativar login root via SSH, exigir chaves públicas, aplicar patch]
3. **Melhoria de detecção:** [Ex.: ajuste de regra em `local_rules.xml` ou checklist SCA]
