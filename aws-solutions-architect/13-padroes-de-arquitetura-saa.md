# 13. Padrões de Arquitetura SAA

> Este arquivo consolida os **padrões arquiteturais mais cobrados** na prova, anti-patterns, e templates de respostas para cenários clássicos.

---

## Arquitetura de Referência: Web App 3-Tier

```mermaid
graph TD
    USER["👤 Usuário"] --> R53["🌐 Route 53"]
    R53 --> CF["☁️ CloudFront"]
    CF --> S3S["📦 S3<br/>Assets estáticos"]
    CF --> WAF2["🔥 WAF"]
    WAF2 --> ALB3["⚖️ ALB<br/>Subnet Pública"]

    subgraph "App Tier - Subnet Privada"
        ALB3 --> EC2X["🖥️ EC2 / Fargate<br/>ASG Multi-AZ"]
    end

    subgraph "Data Tier - Subnet Privada"
        EC2X --> AUR2["🗄️ Aurora Multi-AZ"]
        EC2X --> ELC2["💨 ElastiCache<br/>Sessão + Cache"]
    end

    EC2X -->|"Logs"| CW2["📊 CloudWatch"]
    EC2X -->|"Secrets"| SM2["🔐 Secrets Manager"]
```

**Componentes de segurança:**
- WAF no CloudFront/ALB
- Security Groups em cada camada
- NACLs nas subnets
- Criptografia com KMS (EBS, RDS, S3)
- VPC Endpoints para serviços AWS

---

## Arquitetura: Serverless Web App

```mermaid
graph TD
    USER2["👤 Usuário"] --> CF2["☁️ CloudFront"]
    CF2 --> S3SPA["📦 S3 SPA<br/>React / Angular"]
    CF2 --> APIGW2["🔀 API Gateway"]
    APIGW2 --> COG2["🔐 Cognito"]
    APIGW2 --> LAM2["⚡ Lambda"]
    LAM2 --> DDB2["⚡ DynamoDB"]
    LAM2 --> S3F2["📦 S3 Files"]

    style LAM2 fill:#fff3e0
    style DDB2 fill:#fff3e0
```

**Vantagens:** zero servidores, escala automática, paga por uso.
**Quando usar:** MVPs, APIs, backends mobile, cargas variáveis.

---

## Arquitetura: Event-Driven Processing

```mermaid
graph TD
    S3UP["📦 S3 Upload"] --> EB3["🔀 EventBridge"]
    EB3 --> SNS3["📢 SNS"]
    SNS3 --> Q1X["📬 SQS"] --> L1X["⚡ Lambda<br/>Processar Imagem"]
    SNS3 --> Q2X["📬 SQS"] --> L2X["⚡ Lambda<br/>Indexar OpenSearch"]
    SNS3 --> Q3X["📬 SQS"] --> L3X["⚡ Lambda<br/>Email via SES"]
```

**Quando usar:** processamento assíncrono, múltiplos consumidores, desacoplamento.

---

## Arquitetura: Data Lake

```mermaid
graph TD
    subgraph "Fontes"
        ONPREM2["🏢 On-Premises"] -->|"DataSync"| S3RAW
        DBS["🗄️ Bancos"] -->|"DMS"| S3RAW
        STREAM["📡 Streaming"] -->|"Kinesis Firehose"| S3RAW
        APPS["📱 Apps"] -->|"API"| S3RAW
    end

    S3RAW["📦 S3 Raw<br/>Data Lake"] --> GLUE2["🔧 Glue ETL"]
    GLUE2 --> S3PROC["📦 S3 Processed"]
    S3RAW --> CATALOG2["📚 Glue Catalog"]

    S3PROC --> ATH2["🔍 Athena<br/>SQL ad-hoc"]
    S3PROC --> RED2["📊 Redshift<br/>Warehouse"]
    ATH2 --> QS["📊 QuickSight<br/>Dashboards"]
    RED2 --> QS

    LF2["🏗️ Lake Formation"] -.->|"Segurança"| S3RAW
```

---

## Palavras-chave → Serviço

A prova SAA usa **palavras-chave** nos enunciados. Treinar essa associação é essencial.

### Compute

| Palavra-chave | Serviço |
|---|---|
| "serverless compute" / "sem servidor" | Lambda |
| "containers without managing servers" | Fargate |
| "containers with Kubernetes" | EKS |
| "deploy code without managing infrastructure" | Elastic Beanstalk |
| "HPC, tightly coupled" | EC2 Cluster Placement Group |
| "hardware on-premises, AWS services" | Outposts |

### Storage

| Palavra-chave | Serviço |
|---|---|
| "shared file system, Linux" | EFS |
| "shared file system, Windows" | FSx for Windows |
| "highest IOPS, ephemeral" | Instance Store |
| "archive, lowest cost, 12-48h retrieval" | S3 Glacier Deep Archive |
| "unknown access pattern" | S3 Intelligent-Tiering |
| "immutable data, regulatory" | S3 Object Lock Compliance |

### Database

| Palavra-chave | Serviço |
|---|---|
| "relational, high availability" | Aurora / RDS Multi-AZ |
| "NoSQL, millisecond, serverless" | DynamoDB |
| "in-memory cache, microseconds" | DAX (DynamoDB) / ElastiCache |
| "MongoDB compatible" | DocumentDB |
| "graph database, social network" | Neptune |
| "data warehouse, OLAP" | Redshift |
| "ledger, immutable, verifiable" | QLDB |

### Networking

| Palavra-chave | Serviço |
|---|---|
| "private dedicated connection, not internet" | Direct Connect |
| "encrypted, over internet, quick setup" | Site-to-Site VPN |
| "connect multiple VPCs" | Transit Gateway |
| "CDN, cache globally" | CloudFront |
| "static IP, TCP/UDP, global" | Global Accelerator |
| "DNS failover" | Route 53 Failover Routing |
| "access S3 without internet" | VPC Gateway Endpoint |
| "expose service privately to other VPCs" | PrivateLink |

### Security

| Palavra-chave | Serviço |
|---|---|
| "DDoS protection" | Shield |
| "SQL injection, XSS" | WAF |
| "encryption key management" | KMS |
| "full control of crypto hardware" | CloudHSM |
| "rotate database credentials" | Secrets Manager |
| "detect threats, anomalous behavior" | GuardDuty |
| "vulnerability scan EC2/containers" | Inspector |
| "sensitive data in S3 (PII)" | Macie |
| "who made this API call?" | CloudTrail |
| "is my resource compliant?" | Config |

### Integration

| Palavra-chave | Serviço |
|---|---|
| "decouple, queue, pull" | SQS |
| "pub/sub, push, fan-out" | SNS |
| "orchestrate workflow" | Step Functions |
| "event-driven, react to changes" | EventBridge |
| "send emails at scale" | SES |

### Migration

| Palavra-chave | Serviço |
|---|---|
| "lift-and-shift servers" | MGN |
| "migrate database, zero downtime" | DMS |
| "transfer petabytes offline" | Snowball Edge |
| "sync data to S3/EFS" | DataSync |
| "access S3 as NFS/SMB on-premises" | Storage Gateway |

---

## Anti-Patterns (O que NÃO fazer)

| Anti-Pattern | Por que é errado | Correto |
|---|---|---|
| Single AZ deployment | Single point of failure | Multi-AZ com ALB + ASG |
| Armazenar sessão no EC2 | Perdida se instância falhar | ElastiCache ou DynamoDB |
| Usar EIP em vez de Load Balancer | Não escala, não distribui | ALB + ASG |
| Lambda para processamento > 15 min | Excede timeout | ECS Fargate ou Step Functions |
| Polling S3 para novos arquivos | Ineficiente, atraso, custo | S3 Event Notifications |
| Credenciais hardcoded no código | Risco de segurança | Secrets Manager ou SSM Parameter Store |
| NAT Gateway para acessar S3 | Custo desnecessário | VPC Gateway Endpoint (grátis) |
| RDS sem Multi-AZ em produção | Sem failover automático | RDS Multi-AZ |
| Cross-Region Replication sem versionamento | Replicação exige versionamento | Habilitar versionamento nos 2 buckets |
| Usar root account para tarefas diárias | Risco de segurança | IAM users/roles + MFA no root |

---

## Template de Resposta para Cenários SAA

Quando responder uma questão SAA, valide a solução contra os 6 pilares:

### 1. O serviço atende ao requisito funcional?
Ex.: "precisa de banco relacional" → não escolha DynamoDB

### 2. Alta disponibilidade?
- Multi-AZ? ALB + ASG? Réplicas?

### 3. Menor custo possível?
- Spot para workloads tolerantes? Reserved para estáveis?
- VPC Endpoint em vez de NAT? Lifecycle policies no S3?

### 4. Segurança?
- Dados criptografados em repouso e em trânsito?
- Menor privilégio? VPC Endpoints?

### 5. Performance?
- Caching onde faz sentido? CDN? Read Replicas?

### 6. Escalabilidade?
- Auto Scaling? Serverless? DynamoDB On-Demand?

---

## Cenários "Pegadinha" da Prova

| Cenário | Pegadinha | Resposta correta |
|---|---|---|
| "Menor custo para HA" | Pode parecer que Multi-Region é necessário | Multi-AZ geralmente basta para HA |
| "Acesso S3 de subnet privada" | Pode parecer NAT Gateway | Gateway Endpoint (grátis) |
| "Criptografar EBS existente" | Não pode habilitar direto | Snapshot → Copy encrypted → Novo volume |
| "Lambda + RDS com muitas conexões" | Connection exhaustion | RDS Proxy |
| "Dados em S3 não podem ser deletados" | Pode parecer backup | S3 Object Lock Compliance |
| "Memória RAM do EC2 no CloudWatch" | Parece que é métrica padrão | Precisa de CloudWatch Agent (custom metric) |
| "Failover entre Regiões" | Pode parecer ELB | Route 53 Failover (ELB é intra-Região) |
| "DynamoDB com leitura em microsegundos" | Pode parecer ElastiCache | DAX (transparente, sem mudar código) |
