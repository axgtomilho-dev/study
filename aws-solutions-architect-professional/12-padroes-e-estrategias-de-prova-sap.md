# 12. Padrões e Estratégias de Prova SAP

> Este arquivo consolida **padrões recorrentes**, **anti-patterns enterprise**, **trade-off frameworks** e **estratégias de eliminação** específicos para o SAP-C02.

---

## Framework de Decisão SAP

Quando ler um cenário SAP, extraia estas dimensões:

```mermaid
graph TD
    QUESTION["📝 Questão SAP<br/>(3-4 parágrafos)"] --> REQ["1. REQUISITO<br/>O que precisa funcionar?"]
    QUESTION --> CONST["2. RESTRIÇÕES<br/>Custo? Compliance?<br/>Latência? Downtime?"]
    QUESTION --> SCALE["3. ESCALA<br/>Quantas contas?<br/>Quantas Regiões?"]
    QUESTION --> EXIST["4. EXISTENTE<br/>O que já existe?<br/>(on-prem, AD, VMware)"]
    
    REQ --> ELIM["Eliminar 2 respostas<br/>claramente erradas"]
    CONST --> ELIM
    SCALE --> ELIM
    EXIST --> ELIM
    ELIM --> COMPARE["Comparar 2 restantes<br/>Qual atende MELHOR<br/>todas as restrições?"]
```

---

## Palavras-chave SAP → Serviço/Padrão

### Organizacional

| Palavra-chave | Solução |
|---|---|
| "multi-account governance" | Control Tower + Organizations |
| "prevent actions across accounts" | SCPs |
| "centralized logging, immutable" | Organization Trail + S3 Object Lock |
| "delegate security management" | Delegated Administrator |
| "provision accounts with baseline" | Control Tower Account Factory + StackSets |
| "restrict AWS Regions" | SCP with aws:RequestedRegion |
| "chargeback by business unit" | Tags + CUR + Athena + QuickSight |

### Networking

| Palavra-chave | Solução |
|---|---|
| "connect hundreds of VPCs" | Transit Gateway |
| "inspect all inter-VPC traffic" | TGW + Inspection VPC + Network Firewall |
| "private dedicated connection, resilient" | DX dual-location + VPN backup |
| "on-premises DNS resolution" | Route 53 Resolver (Inbound/Outbound) |
| "share subnets across accounts" | VPC Sharing via RAM |
| "expose service to other VPCs privately" | PrivateLink |
| "manage IP addresses across organization" | VPC IPAM |

### Identity

| Palavra-chave | Solução |
|---|---|
| "SSO for hundreds of accounts" | IAM Identity Center |
| "corporate Active Directory" | AD Connector (SSO) ou Managed AD (domain join) |
| "developers create roles safely" | Permission Boundaries |
| "mobile app users access AWS" | Cognito Identity Pool |
| "temporary access for third party" | Cross-account role + External ID |
| "FIPS 140-2 Level 3" | CloudHSM |

### Data & Storage

| Palavra-chave | Solução |
|---|---|
| "data lake with governance" | Lake Formation |
| "cross-account data sharing, zero-copy" | Redshift Data Sharing |
| "column/row level security on data lake" | Lake Formation |
| "streaming with Kafka ecosystem" | Amazon MSK |
| "analytics on transactional data, no ETL" | Aurora zero-ETL → Redshift |
| "event sourcing, replay events" | Kinesis/MSK + S3 archive |

### DR & Resilience

| Palavra-chave | Solução |
|---|---|
| "RPO zero, RTO zero" | Active-Active Multi-Region |
| "DR for on-premises servers" | Elastic Disaster Recovery (DRS) |
| "validate resilience to AZ failure" | Fault Injection Service (FIS) |
| "immutable backups, compliance" | AWS Backup + Vault Lock |
| "assess RPO/RTO gaps" | Resilience Hub |

### Hybrid & Edge

| Palavra-chave | Solução |
|---|---|
| "AWS in own data center" | Outposts |
| "low latency to specific city" | Local Zones |
| "5G ultra-low latency" | Wavelength |
| "compute with no internet" | Snow Family Edge |
| "migrate VMware without conversion" | VMware Cloud on AWS |

---

## Anti-Patterns Enterprise (SAP pega esses)

```mermaid
graph TD
    subgraph "❌ Anti-Patterns"
        AP1["Tudo na Management Account"]
        AP2["IAM users em vez de SSO<br/>para funcionários"]
        AP3["VPC Peering para 50+ VPCs"]
        AP4["NAT Gateway para acessar S3"]
        AP5["Active-Active para tudo<br/>(custo sem necessidade)"]
        AP6["Mutable infrastructure<br/>(patch manual em produção)"]
        AP7["Credenciais hardcoded<br/>ou compartilhadas"]
        AP8["Backups sem teste de restore"]
    end
    
    subgraph "✅ Correto"
        C1["Management Account mínima<br/>+ Delegated Admin"]
        C2["IAM Identity Center<br/>com IdP"]
        C3["Transit Gateway<br/>com route tables"]
        C4["VPC Gateway Endpoint<br/>(gratuito)"]
        C5["DR por tier<br/>(custo proporcional)"]
        C6["Immutable infra<br/>(AMI pipeline)"]
        C7["Secrets Manager +<br/>IAM Roles"]
        C8["Regular DR drills<br/>com FIS"]
    end
    
    AP1 --> C1
    AP2 --> C2
    AP3 --> C3
    AP4 --> C4
    AP5 --> C5
    AP6 --> C6
    AP7 --> C7
    AP8 --> C8
```

---

## Trade-Off Framework

Quando 2 opções parecem corretas, avalie:

### Custo vs Complexidade

| Mais barato | Mais caro |
|---|---|
| Backup & Restore | Active-Active |
| Gateway Endpoint | Interface Endpoint |
| SQS Standard | SQS FIFO |
| ECS | EKS |
| Lambda | Fargate |
| S3 Standard-IA | S3 Standard |
| Spot Instances | On-Demand |

### Operacional Overhead vs Controle

| Menos overhead | Mais controle |
|---|---|
| Aurora Serverless | Aurora Provisioned |
| Fargate | EC2 |
| Lambda | Containers |
| Managed AD | Self-managed AD on EC2 |
| RDS | DB on EC2 |
| Control Tower | Organizations manual |

### Segurança vs Conveniência

A prova **sempre** favorece a opção mais segura:
- VPC Endpoints > NAT Gateway
- IAM Roles > Access Keys
- SSM Session Manager > Bastion Host + SSH
- KMS CMK > SSE-S3
- Permission Boundaries > trust em IAM policies

---

## Template de Eliminação

### Eliminar respostas que:

1. **Usam serviços que não existem** ou funcionalidades inventadas
2. **Over-engineer** — Active-Active quando Warm Standby basta
3. **Não atendem uma restrição** explícita (custo, compliance, latência)
4. **Usam anti-patterns** (hardcoded credentials, mutable infra, Management Account para tudo)
5. **Criam single points of failure** (sem Multi-AZ, sem redundância)
6. **Ignoram serviços modernos** (usam SMS em vez de MGN, OAI em vez de OAC)

### Favorecer respostas que:

1. **Usam serviços gerenciados** em vez de self-managed
2. **Seguem menor privilégio** e defense in depth
3. **São mais simples** atendendo todos os requisitos
4. **Usam Organizations features** para governança em escala
5. **Separam concerns** (security account, network account, log account)
6. **Automatizam** (StackSets, Control Tower, Config Rules)

---

## Cenários "Enganosos" do SAP

| Cenário | Pegadinha | Resposta correta |
|---|---|---|
| "Real-time analytics on RDS data" | Parece DMS + Redshift | Aurora zero-ETL → Redshift (mais simples) |
| "Prevent users from disabling CloudTrail" | Parece IAM Policy | SCP no nível da OU |
| "Access S3 from on-prem via Direct Connect" | Parece Gateway Endpoint | Interface Endpoint (Gateway não funciona via DX) |
| "Hundreds of VPCs, full connectivity" | Parece VPC Peering | Transit Gateway (Peering não escala) |
| "Share VPC network with other accounts" | Parece VPC Peering | RAM VPC Sharing (subnets) |
| "Delegate GuardDuty management" | Parece cross-account role | Delegated Administrator feature |
| "DR for VMware workloads" | Parece MGN | VMware Cloud on AWS com SRM ou DRS |
| "Backup immutability for compliance" | Parece S3 Object Lock | AWS Backup Vault Lock (para multi-service) |
