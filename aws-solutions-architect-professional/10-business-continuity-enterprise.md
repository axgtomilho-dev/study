# 10. Business Continuity Enterprise

> **Base SAA:** `../aws-solutions-architect/04-alta-disponibilidade-e-dr.md` — RPO/RTO, estratégias básicas de DR.
> Aqui: DR enterprise multi-região complexo, chaos engineering, runbooks automatizados, operational readiness, RPO/RTO avançado.

---

## DR Enterprise — Complexidade Real

### Múltiplas camadas de DR

```mermaid
graph TD
    subgraph "Tier 1 — Mission Critical (RPO: 0, RTO: min)"
        T1["Banco de dados transacional<br/>Sistemas de pagamento"]
        T1_SOL["Aurora Global Database<br/>DynamoDB Global Tables<br/>Multi-Region Active-Active"]
    end
    
    subgraph "Tier 2 — Business Critical (RPO: min, RTO: 1h)"
        T2["Portal do cliente<br/>APIs internas"]
        T2_SOL["Warm Standby<br/>Aurora cross-region RR<br/>ASG pré-configurado"]
    end
    
    subgraph "Tier 3 — Important (RPO: horas, RTO: 4h)"
        T3["Relatórios, BI<br/>Ambientes internos"]
        T3_SOL["Pilot Light<br/>S3 CRR + AMIs<br/>CloudFormation ready"]
    end
    
    subgraph "Tier 4 — Non-Critical (RPO: dias, RTO: 24h)"
        T4["Dev/Test<br/>Documentação"]
        T4_SOL["Backup & Restore<br/>S3 + Snapshots"]
    end
    
    T1 -.-> T1_SOL
    T2 -.-> T2_SOL
    T3 -.-> T3_SOL
    T4 -.-> T4_SOL
```

**Cenário SAP:** a prova espera que você escolha a estratégia DR correta **por tier** — não tudo active-active (custo) nem tudo backup (risco).

---

## Elastic Disaster Recovery (AWS DRS)

Serviço gerenciado de DR que replica **continuamente** servidores para AWS.

```mermaid
graph LR
    subgraph "Origem (on-prem ou outra Region)"
        SRC_SRV["🖥️ Servidores Source"]
    end
    
    subgraph "AWS DR Region"
        AGT["📡 Replication Agent"]
        STAGING["💾 Staging Area<br/>(EBS volumes, low-cost)"]
        DRILL["🧪 Drill Instance<br/>(teste de DR)"]
        RECOVERY["🖥️ Recovery Instance<br/>(cutover real)"]
    end
    
    SRC_SRV -->|"Replicação contínua<br/>(bloco a bloco)"| AGT --> STAGING
    STAGING -->|"DR Drill"| DRILL
    STAGING -->|"Failover"| RECOVERY
    RECOVERY -->|"Failback"| SRC_SRV
```

**Diferença DRS vs MGN:**
- **MGN** = migração (one-way, permanente)
- **DRS** = disaster recovery (contínuo, failover/failback)

**Cenário SAP:**
> "DR para servidores on-premises com RPO em segundos e RTO em minutos" → **AWS Elastic Disaster Recovery (DRS)**

---

## Chaos Engineering

### AWS Fault Injection Service (FIS)

Injeta **falhas controladas** para testar a resiliência.

**Experimentos disponíveis:**

| Target | Ação | Propósito |
|---|---|---|
| **EC2** | Terminate instances, CPU stress | Testar Auto Scaling |
| **ECS/EKS** | Kill tasks/pods | Testar auto-recovery |
| **RDS** | Failover forçado | Testar failover Multi-AZ |
| **Network** | Packet loss, latency | Testar tolerância de rede |
| **AZ** | Simular falha de AZ inteira | Testar multi-AZ resilience |

```mermaid
graph LR
    FIS["🔥 FIS<br/>Fault Injection"] -->|"Experimento"| TARGET["🎯 Target<br/>(EC2, RDS, AZ)"]
    TARGET --> OBSERVE["📊 CloudWatch<br/>Observar impacto"]
    OBSERVE --> IMPROVE["🔧 Melhorar<br/>Arquitetura"]
    IMPROVE -->|"Repetir"| FIS
    
    GUARD["🛡️ Stop Conditions<br/>Alarm que para<br/>o experimento"]
    GUARD -.-> FIS
```

**Stop Conditions:** alarmes CloudWatch que **abortam** o experimento se o impacto for maior que o esperado.

**Cenário SAP:**
> "Validar que a aplicação sobrevive a falha de AZ" → **FIS: simular falha de AZ + observar no CloudWatch**

---

## Runbooks e Playbooks Automatizados

### SSM Automation Runbooks

Procedimentos automatizados para **resposta a incidentes** e **operações de DR**.

```mermaid
graph TD
    ALARM2["🔔 CloudWatch Alarm<br/>ou GuardDuty Finding"] --> EB2["🔀 EventBridge"]
    EB2 --> SSM_AUTO["🔧 SSM Automation<br/>Runbook"]
    
    SSM_AUTO --> STEP1["Step 1: Notificar<br/>SNS → PagerDuty"]
    STEP1 --> STEP2["Step 2: Diagnosticar<br/>Coletar logs, metrics"]
    STEP2 --> STEP3["Step 3: Remediar<br/>Restart, failover, scale"]
    STEP3 --> STEP4["Step 4: Validar<br/>Health check"]
    
    MANUAL["👤 Approval<br/>(para ações críticas)"]
    MANUAL -.-> STEP3
```

### AWS Resilience Hub

Avalia a **resiliência** da aplicação contra targets de RPO/RTO definidos.

- Define **Resiliency Policy** (RPO/RTO por aplicação)
- **Assessment** — analisa a arquitetura e identifica gaps
- **Recommendations** — sugere melhorias (ex.: adicionar Multi-AZ, Read Replicas)
- **Testing** — integra com FIS para validar

---

## Backup Centralizado

### AWS Backup — Organization Level

```mermaid
graph TD
    subgraph "AWS Backup (centralizado)"
        POLICY["📋 Backup Policy<br/>(Organizations)"]
        VAULT["🏦 Backup Vault<br/>(Central account)"]
        VAULT_LOCK["🔒 Vault Lock<br/>(compliance mode)"]
    end
    
    subgraph "Contas Member"
        EC2_BK["🖥️ EC2 (EBS)"]
        RDS_BK["🗄️ RDS"]
        DDB_BK["⚡ DynamoDB"]
        EFS_BK["📂 EFS"]
        S3_BK["📦 S3"]
    end
    
    POLICY -->|"Backup automático<br/>cross-account"| EC2_BK
    POLICY --> RDS_BK
    POLICY --> DDB_BK
    POLICY --> EFS_BK
    
    EC2_BK -->|"Snapshots"| VAULT
    RDS_BK -->|"Snapshots"| VAULT
    DDB_BK -->|"Backup"| VAULT
    
    VAULT --> VAULT_LOCK
    VAULT -->|"Cross-region copy"| VAULT_DR["🏦 DR Vault<br/>(outra Região)"]
```

**AWS Backup features enterprise:**

- **Backup Policies** — definir via Organizations para todas as contas
- **Vault Lock** — backups imutáveis (compliance WORM)
- **Cross-account backup** — centralizar backups em conta de Log Archive
- **Cross-region copy** — cópia automática para DR Region
- **Audit Manager** — compliance de backup (PCI, HIPAA)

**Cenário SAP:**
> "Backups imutáveis de todas as contas em conta centralizada" → **AWS Backup + Organization Policies + Vault Lock**

---

## Cenários clássicos SAP — Business Continuity

| Cenário | Solução |
|---|---|
| DR por tier (diferentes RPO/RTO) | Active-Active para T1, Warm Standby para T2, Pilot Light para T3 |
| DR de servidores on-prem com failback | AWS Elastic Disaster Recovery (DRS) |
| Validar resiliência a falha de AZ | FIS (Fault Injection Service) |
| Avaliar resiliência da app vs RPO/RTO target | Resilience Hub |
| Auto-remediar incidentes | EventBridge → SSM Automation Runbook |
| Backups imutáveis cross-account | AWS Backup + Vault Lock + Organization Policies |
| DR multi-region para Aurora | Aurora Global Database (RPO < 1s) |
| Failover DNS automático | Route 53 Failover + Health Checks |
| Testar failover de RDS | FIS: rds:reboot-db-instance com failover |
