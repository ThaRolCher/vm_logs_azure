# Monitoramento de Máquinas Virtuais no Azure com Azure Monitor e Log Analytics

Este repositório foi criado como parte do desafio da DIO sobre **Monitoramento de Recursos no Microsoft Azure**, com foco em **máquinas virtuais (VMs)**.  
Aqui eu documento os conceitos, passos e dicas para configurar monitoramento, logs e alertas — incluindo como detectar eventos críticos como a **exclusão de uma VM**.

---

#Objetivos do Desafio

- Aplicar, na prática, os conceitos vistos nas aulas sobre:
  - Azure Monitor
  - Log Analytics
  - Activity Log
  - Alertas e Grupos de Ação
- Demonstrar como manter **visibilidade e controle** sobre VMs no Azure.
- Criar um material de apoio para **revisão e estudos futuros**, usando GitHub como repositório de documentação técnica.

---

# Conceitos Principais

### Azure Monitor

Serviço central de monitoramento no Azure.  
Ele coleta dois tipos fundamentais de dados:

- **Métricas**: valores numéricos ao longo do tempo (CPU, memória, disco, etc.).
- **Logs (registros)**: eventos detalhados, mensagens de sistema, auditoria, segurança, etc.

### Log Analytics

- É o mecanismo de **consulta e análise de logs** do Azure Monitor.
- Usa a linguagem **KQL (Kusto Query Language)**.
- Recebe dados de:
  - Máquinas Virtuais (Windows e Linux)
  - Recursos do Azure (Activity Log, Azure Diagnostics, etc.)
  - Fontes personalizadas

### Activity Log (Registro de Atividade)

- Registra **quem fez o quê** no nível de controle (management plane).
- Exemplo: criação, alteração ou **exclusão de uma VM ou NSG**.
- Categoria mais importante para esse tipo de auditoria: **Administrativo**.

### Alertas e Grupos de Ação

- Uma **Regra de Alerta** normalmente é composta por:
  - **Recurso** monitorado
  - **Condição** (métrica, log, ou evento no Activity Log)
  - **Ações / Grupo de ação**
  - **Detalhes do alerta** (nome, severidade, descrição)

- **Grupo de ação**:
  - Define **quem** será notificado (e-mail, SMS, Teams, webhook, etc.)
  - Define **o que** será executado (função, Logic App, ITSM, etc.) ao disparar o alerta.

---

##Passo a Passo – Monitorando uma VM no Azure

### 1. Criar ou selecionar uma VM

- Criar uma VM Linux ou Windows no portal do Azure.
- Verificar se ela está em execução e acessível.

*(Opcional: adicionar print em `images/vm-criada.png` e referenciar aqui.)*

```markdown
![VM criada no Azure](./images/vm-criada.png)
```

---

### 2. Habilitar coleta de logs para o Log Analytics

1. No portal do Azure, acesse:  
   **Monitor > Logs** ou direto **Log Analytics workspaces**.
2. Crie ou selecione um **Workspace do Log Analytics**.
3. Vá até a VM > **Configurações de Monitoramento** > **Logs** (ou Diagnósticos) e:
   - Conecte a VM ao workspace.
   - Habilite as categorias de logs e métricas que deseja enviar.

*(Print sugerido: `images/vm-log-analytics-config.png`)*

---

### 3. Executar consultas no Log Analytics

Depois da conexão, os dados começam a aparecer no workspace. Alguns exemplos úteis:

#### 3.1. Logs de eventos de Windows

```kusto
Event
| where TimeGenerated >= ago(1h)
| where Level == "Error"
```

#### 3.2. Logs de Syslog (Linux)

```kusto
Syslog
| where TimeGenerated >= ago(1h)
| where SeverityLevel == "err"
```

#### 3.3. Verificando heartbeat (se as VMs estão respondendo)

```kusto
Heartbeat
| summarize max(TimeGenerated) by Computer
| order by max_TimeGenerated desc
```

*(Print sugerido: `images/log-analytics-consulta.png`)*

---

##Monitorando eventos críticos – Exclusão de uma VM

Um ponto de foco deste laboratório é **detectar quando uma VM é excluída**.

### 4. Verificar quem excluiu uma VM usando o Activity Log

1. No portal do Azure, vá em **Monitor > Activity Log (Registro de Atividade)**.
2. Use filtros como:
   - **Categoria**: Administrativo
   - **Recurso**: a VM ou grupo de recursos correspondente
   - **Operação**: Delete (Microsoft.Compute/virtualMachines/delete)
3. Na entrada correspondente, você verá:
   - Quem executou a exclusão
   - Quando ocorreu
   - Em qual assinatura/grupo de recursos.

*(Print sugerido: `images/activity-log-exclusao-vm.png`)*

---

### 5. Criar uma Regra de Alerta para exclusão de VM

Para ser notificado sempre que uma VM for excluída:

1. Acesse **Monitor > Alertas > + Criar > Regra de alerta**.
2. **Recurso**: escolha a assinatura ou grupo de recursos que quer monitorar.
3. **Condição**:
   - Tipo de sinal: **Registro de atividade**
   - Operação: **Delete** para VMs (por exemplo, `Microsoft.Compute/virtualMachines/delete`).
4. **Ações**:
   - Crie ou selecione um **Grupo de ação**.
   - Adicione e-mails dos administradores responsáveis (ex.: `admin1@empresa.com`, `admin2@empresa.com`).
5. **Detalhes do alerta**:
   - Nome: `Alerta-Exclusao-VM`
   - Severidade: por exemplo, **Sev 2 ou Sev 1** (crítico/alta).

*(Print sugerido: `images/alerta-exclusao-vm.png`)*

---

##Dicas que consolidei durante o laboratório

- **Service Health x Resource Health**  
  - *Service Health* → saúde dos serviços da Microsoft/Azure como um todo.  
  - *Resource Health* → saúde de um recurso específico (sua VM, banco, etc.).

- **Syslog x Event**  
  - `Syslog` → logs de sistemas **Linux**.  
  - `Event` → logs de evento do **Windows**.

- **Estados de alertas**  
  - *Ativo* → condição foi atendida; problema detectado.  
  - *Reconhecido* → alguém viu e marcou que está tratando.  
  - *Fechado* → problema resolvido ou alerta encerrado.

- **Activity Log – categoria certa para auditoria**  
  - Use a categoria **Administrativo** para encontrar operações como criação, alteração e exclusão de recursos.

---

##O que eu aprendi com esse desafio

- Como conectar VMs a um **Log Analytics Workspace** e ver logs em tempo quase real.
- Como escrever consultas KQL simples para filtrar **erros, eventos e heartbeat**.
- Como usar o **Activity Log** para auditar operações críticas, como a exclusão de recursos.
- Como configurar **regras de alerta + grupos de ação** para ser notificado de problemas ou eventos importantes.
- Como organizar esse conhecimento em um repositório GitHub para servir como **base de estudo e referência futura**.

---

##Estrutura deste repositório

```text
.
├─ MonVM-Logs.md          # Documentação principal do laboratório
├─ anotacoes/             # (Opcional) Anotações mais detalhadas
│  ├─ monitor-azure.md
│  ├─ log-analytics-kql.md
│  └─ alertas-azure-monitor.md
└─ images/                # (Opcional) Capturas de tela usadas no README
   ├─ vm-monitor-metricas.png
   ├─ log-analytics-consulta.png
   ├─ alerta-exclusao-vm.png
   └─ activity-log-exclusao-vm.png
```

---

##Referências

- Documentação oficial Microsoft Learn – Monitoramento de VMs com Azure Monitor e Log Analytics  
- Documentação do GitHub – uso de **Markdown** e boas práticas de README  
- Materiais da DIO utilizados no laboratório e nas aulas do módulo