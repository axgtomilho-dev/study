# 12. Monitoramento e Automação

> **Base no Practitioner:** `../aws-practitioner/10-devops-e-desenvolvimento.md`
> Aqui: CloudWatch avançado, EventBridge patterns, SSM automations, Config Rules, arquiteturas de observabilidade.

---

## CloudWatch — Avançado

### Métricas Customizadas

Métricas que a AWS **não coleta por padrão** — o cliente envia via API `PutMetricData`.

**Métricas que NÃO são padrão (cai na prova):**
- **Uso de memória RAM**
- **Uso de disco (filesystem)**
- **Número de processos**
- **Swap utilizado**

Exigem o **CloudWatch Agent** instalado na instância.

### CloudWatch Agent

- Instala na EC2 (ou on-premises) para coletar métricas e logs
- Coleta: métricas de memória, disco, processos, logs de aplicação
- Configuração via **SSM Parameter Store** (centralizada)
- **Unified CloudWatch Agent** — substitui os antigos CloudWatch Logs Agent e collectd

### CloudWatch Alarms — Detalhado

**Três estados:** OK → INSUFFICIENT_DATA → ALARM

**Ações possíveis por estado:**

| Estado ALARM → Ação |
|---|
| Auto Scaling (scale out/in) |
| SNS notification (e-mail, Lambda, SQS) |
| EC2 action (stop, terminate, reboot, recover) |

**Composite Alarms:**
- Combina múltiplos alarms com **AND/OR**
- Reduz alarm noise (evita falsos positivos)
- Ex.: alarme só dispara se CPU > 90% **E** Memory > 80%

### CloudWatch Logs

**Conceitos:**

| Conceito | Descrição |
|---|---|
| **Log Group** | Agrupamento lógico (ex.: `/app/frontend`) |
| **Log Stream** | Sequência de eventos de uma fonte (ex.: instância específica) |
| **Retention** | Configurável (1 dia a 10 anos, ou never expire) |
| **Metric Filters** | Extrair métricas de logs (ex.: contar erros por minuto) |
| **Subscription Filters** | Enviar logs em tempo real para Lambda, Kinesis, OpenSearch |
| **Insights** | Queries interativas nos logs (SQL-like) |

**Cross-Account Log Aggregation:**
```
Conta A ──▶ Subscription Filter ──▶ Kinesis ──▶ S3 (conta centralizada)
Conta B ──▶ Subscription Filter ──↗
Conta C ──▶ Subscription Filter ──↗
```

### CloudWatch Contributor Insights

Identifica os **top-N contributors** que mais impactam um sistema.

- Top IPs com mais erros
- Top URLs mais lentas
- Top clientes consumindo mais recursos

### CloudWatch Evidently

**Feature flags** e **A/B testing** gerenciados.

- Lançar funcionalidades para porcentagem dos usuários
- Medir impacto de mudanças em métricas

---

## EventBridge — Padrões Avançados

### Event Patterns (filtros)

Filtram eventos por qualquer campo do JSON:

```json
{
  "source": ["aws.ec2"],
  "detail-type": ["EC2 Instance State-change Notification"],
  "detail": {
    "state": ["stopped", "terminated"]
  }
}
```

### Padrões comuns no SAA

**1. Reagir a mudanças de estado EC2:**
```
EC2 state change → EventBridge Rule → SNS/Lambda
```
Ex.: notificar quando instância é terminada.

**2. Schedule (cron):**
```
EventBridge Schedule (cron/rate) → Lambda
```
Ex.: Lambda que limpa recursos toda noite.

**3. Reagir a chamadas de API (via CloudTrail):**
```
API Call (CloudTrail) → EventBridge Rule → SNS
```
Ex.: alertar quando alguém cria Security Group com porta 22 aberta.

**4. Cross-Account Events:**
```
Conta A → EventBridge Bus (Conta B) → Regras na Conta B
```

### Archive e Replay

- **Archive** — salva eventos para replay futuro
- **Replay** — reenvia eventos arquivados (para reprocessamento, debug, DR)

**Cenário SAA:**
> "Rodar Lambda todo dia às 3h" → **EventBridge Schedule (cron)**
> "Alertar quando alguém modifica um Security Group" → **CloudTrail → EventBridge → SNS**
> "Reprocessar eventos de ontem" → **EventBridge Replay**

---

## AWS Systems Manager — Automações

### Automation

Runbooks predefinidos ou customizados para **automatizar tarefas operacionais**.

**Exemplos de automações:**
- Reiniciar instâncias com base em alarme
- Criar AMI automaticamente
- Aplicar patches em horários programados
- Remediation automática do AWS Config

### Maintenance Windows

Agendamento de tarefas operacionais em **janelas de manutenção**.

- Define horário, duração, targets
- Executa: Run Command, Automation, Lambda, Step Functions

### Inventory + Compliance

- **Inventory** — coleta dados sobre instâncias (SO, software, configurações)
- **Compliance** — verifica se instâncias estão em conformidade com patches e configurações

---

## AWS Config — Rules e Remediation

### Config Rules

Avaliam se recursos estão em **conformidade** com regras definidas.

**Tipos:**
- **AWS Managed Rules** — regras prontas (150+)
  - `s3-bucket-public-read-prohibited`
  - `ec2-instance-no-public-ip`
  - `rds-instance-public-access-check`
  - `encrypted-volumes`
- **Custom Rules** — Lambda function que avalia conformidade

### Auto Remediation

Config pode executar **ações automáticas** quando uma regra é violada.

```
Recurso não-conforme → Config Rule detecta → SSM Automation → Corrige
```

**Exemplos:**
- S3 bucket público detectado → remediation desativa acesso público automaticamente
- EBS volume sem criptografia → remediation cria snapshot e novo volume criptografado

**Cenário SAA:**
> "Garantir que nenhum S3 bucket fique público" → **Config Rule + Auto Remediation**
> "Histórico de todas as mudanças de Security Group" → **AWS Config** (timeline de configuração)

---

## AWS CloudTrail — Avançado

### Tipos de evento

| Tipo | O que registra | Exemplo |
|---|---|---|
| **Management Events** | Operações de gerenciamento | CreateBucket, RunInstances |
| **Data Events** | Operações em dados | GetObject, PutObject, InvokeFunction |
| **Insights Events** | Atividade anormal detectada | Pico incomum de API calls |

**Data Events** não são habilitados por padrão (custo adicional, volume alto).

### CloudTrail Lake

Data lake para **consultar eventos CloudTrail com SQL** (retenção de até 7 anos).

### Integridade de log

- **Log File Integrity Validation** — hash SHA-256 para detectar adulteração
- Importante para **compliance e auditoria**

---

## Arquitetura de Observabilidade Completa

```mermaid
graph TD
    subgraph "Fontes"
        EC2["🖥️ EC2 + Agent<br/>CPU, RAM, Disco, Logs"]
        LAMBDA["⚡ Lambda<br/>Logs automáticos"]
        API["🔀 API Gateway<br/>Metrics + Logs"]
    end

    subgraph "CloudWatch"
        MET["📈 Metrics"]
        LOGS["📝 Logs"]
        ALARMS["🔔 Alarms"]
        DASH["📺 Dashboards"]
        MET --> ALARMS
        LOGS -->|"Metric Filters"| MET
    end

    subgraph "Ações"
        ASG["📊 Auto Scaling"]
        SNS["📢 SNS Notification"]
        SSM["🔧 SSM Automation<br/>Auto-remediation"]
    end

    EC2 --> MET
    EC2 --> LOGS
    LAMBDA --> LOGS
    API --> MET

    ALARMS --> ASG
    ALARMS --> SNS
    ALARMS --> SSM

    subgraph "Tracing"
        XRAY["🔬 X-Ray"] --> SMAP["🗺️ Service Map"]
    end

    subgraph "Auditoria"
        CT["📝 CloudTrail<br/>API calls"] --> EB["🔀 EventBridge"]
        CFG["⚙️ Config<br/>Conformidade"] -->|"Non-compliant"| SSM
    end
```

---

## Cenários clássicos SAA — Monitoramento

| Cenário | Solução |
|---|---|
| Monitorar uso de memória EC2 | CloudWatch Agent + Custom Metric |
| Alarme quando CPU > 80% E Memória > 70% | Composite Alarm |
| Alertar quando alguém cria recurso sem tag | Config Rule + SNS |
| Auto-remediar S3 bucket público | Config Rule + SSM Automation |
| Rodar tarefa todo dia às 2h | EventBridge Schedule → Lambda |
| Alertar sobre API calls anormais | CloudTrail Insights |
| Centralizar logs de múltiplas contas | CloudWatch Subscription Filters → Kinesis → S3 |
| Histórico de mudanças de configuração | AWS Config |
| Rastrear requisição entre microsserviços | X-Ray |
| Patching automático de EC2 | SSM Patch Manager + Maintenance Window |
