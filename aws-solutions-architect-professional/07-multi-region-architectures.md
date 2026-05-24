# 07. Multi-Region Architectures

> **Base SAA:** `../aws-solutions-architect/04-alta-disponibilidade-e-dr.md` — RPO/RTO, estratégias de DR.
> Aqui: active-active global, data consistency, conflict resolution, global routing avançado, multi-region deploy patterns.

---

## Active-Active Multi-Region

```mermaid
graph TB
    USER_US["👤 US User"] --> R53["🌐 Route 53<br/>Latency-based routing"]
    USER_EU["👤 EU User"] --> R53
    USER_AP["👤 AP User"] --> R53
    
    R53 -->|"Menor latência"| GA_US["🚀 Global Accelerator<br/>us-east-1"]
    R53 -->|"Menor latência"| GA_EU["🚀 Global Accelerator<br/>eu-west-1"]
    
    subgraph "us-east-1"
        ALB_US["⚖️ ALB"] --> ASG_US["📊 ASG"]
        ASG_US --> AUR_US["🗄️ Aurora Writer"]
    end
    
    subgraph "eu-west-1"
        ALB_EU["⚖️ ALB"] --> ASG_EU["📊 ASG"]
        ASG_EU --> AUR_EU["🗄️ Aurora Reader<br/>(promoted on failover)"]
    end
    
    GA_US --> ALB_US
    GA_EU --> ALB_EU
    
    AUR_US <-->|"Aurora Global DB<br/>Replicação < 1s"| AUR_EU
    
    DDB_US["⚡ DynamoDB<br/>Global Table"] <-->|"Active-Active<br/>eventual consistency"| DDB_EU["⚡ DynamoDB<br/>Global Table"]
```

### Data Consistency Challenges

| Modelo | Descrição | Trade-off |
|---|---|---|
| **Strong Consistency** | Leitura sempre retorna o dado mais recente | Maior latência, complexidade |
| **Eventual Consistency** | Dados convergem eventualmente (ms a s) | Menor latência, mais simples |
| **Read-after-write** | Leituras imediatas veem a própria escrita | Possível entre Regiões com lógica extra |

### Conflict Resolution em multi-region writes

**DynamoDB Global Tables:** usa **last writer wins** (timestamp-based).

**Aurora Global Database:** apenas **1 writer** (Região primária). Reads em todas. Failover promove outra Região.

**Custom conflict resolution:**
- Application-level merge logic
- Event-sourcing (armazenar eventos, não estado)
- CRDT (Conflict-free Replicated Data Types)

---

## Global Routing Avançado

### Route 53 — Políticas Multi-Region

| Política | Quando usar para multi-region |
|---|---|
| **Latency** | Direcionar para a Região mais rápida para o usuário |
| **Geolocation** | Direcionar baseado no país/continente (compliance) |
| **Geoproximity** | Como geolocation, com **bias** para atrair/repelir tráfego |
| **Failover** | Primário/secundário com health check |
| **Weighted** | Canary deploy multi-region (10% → Região nova) |
| **Multivalue Answer** | Múltiplos IPs saudáveis (client-side load balancing) |

### Geoproximity com Traffic Flow

Permite **expandir ou encolher** a área de catchment de cada Região usando **bias**.

```mermaid
graph LR
    subgraph "Sem bias"
        US1["us-east-1<br/>50% tráfego"] ~~~ EU1["eu-west-1<br/>50% tráfego"]
    end
    
    subgraph "Com bias +25 em us-east-1"
        US2["us-east-1<br/>~65% tráfego<br/>bias: +25"] ~~~ EU2["eu-west-1<br/>~35% tráfego<br/>bias: 0"]
    end
```

**Cenário SAP:**
> "Migrar tráfego gradualmente de us-east-1 para eu-west-1" → **Route 53 Geoproximity com bias incremental**

---

## Multi-Region Data Patterns

### Read Local, Write Global

```mermaid
graph LR
    subgraph "us-east-1 (Primary)"
        W_US["✏️ Writes"] --> DB_US["🗄️ Aurora Writer"]
    end
    
    subgraph "eu-west-1 (Secondary)"
        R_EU["📖 Reads"] --> DB_EU["🗄️ Aurora Reader"]
    end
    
    subgraph "ap-southeast-1 (Secondary)"
        R_AP["📖 Reads"] --> DB_AP["🗄️ Aurora Reader"]
    end
    
    DB_US -->|"Replicação < 1s"| DB_EU
    DB_US -->|"Replicação < 1s"| DB_AP
    
    W_EU["✏️ Writes de EU"] -->|"Cross-region call"| W_US
```

**Cenário SAP:**
> "Leituras locais de baixa latência + escritas centralizadas" → **Aurora Global Database (read local, write global)**

### Write Local, Read Local (Active-Active)

```mermaid
graph LR
    subgraph "us-east-1"
        WR_US["✏️📖 Read + Write"] --> DDB_US2["⚡ DynamoDB"]
    end
    
    subgraph "eu-west-1"
        WR_EU["✏️📖 Read + Write"] --> DDB_EU2["⚡ DynamoDB"]
    end
    
    DDB_US2 <-->|"Global Table<br/>Eventual Consistency<br/>Last Writer Wins"| DDB_EU2
```

**Cenário SAP:**
> "Read e write em qualquer Região com dados NoSQL" → **DynamoDB Global Tables**

---

## Multi-Region Deploy

### Padrão: Regional Deployment Pipeline

```mermaid
graph TD
    CODE["📁 CodeCommit"] --> BUILD["🔨 CodeBuild<br/>(build once)"]
    BUILD --> S3ART["📦 S3 Artifacts"]
    
    S3ART --> DEP_US["🚀 Deploy us-east-1<br/>(primary)"]
    DEP_US -->|"Validar"| GATE["🚦 Manual Approval<br/>ou Automatic Tests"]
    GATE --> DEP_EU["🚀 Deploy eu-west-1<br/>(secondary)"]
    DEP_EU -->|"Validar"| DEP_AP["🚀 Deploy ap-southeast-1"]
    
    CF_STACK["CloudFormation StackSets<br/>(infra multi-region)"]
    CF_STACK -.-> DEP_US
    CF_STACK -.-> DEP_EU
    CF_STACK -.-> DEP_AP
```

### Padrão: Canary Multi-Region

1. Deploy na Região canary (ex.: ap-southeast-1, menor tráfego)
2. Monitorar métricas (erros, latência) por X minutos
3. Se OK → deploy nas outras Regiões
4. Se falhar → rollback apenas a Região canary

---

## S3 Multi-Region Access Points

Endpoint **único** que roteia automaticamente para o bucket S3 mais próximo.

- Uma URL → múltiplos buckets em diferentes Regiões
- Roteamento baseado em latência
- **Replication automática** entre buckets (precisa configurar)
- Failover automático se bucket primário indisponível

**Cenário SAP:**
> "Upload e download de S3 com latência mínima globalmente, um único endpoint" → **S3 Multi-Region Access Points**

---

## Cenários clássicos SAP — Multi-Region

| Cenário | Solução |
|---|---|
| Active-active global com relational DB | Aurora Global Database (1 writer, read local) |
| Active-active global com NoSQL | DynamoDB Global Tables |
| Usuário sempre conecta à Região mais rápida | Route 53 Latency routing + Global Accelerator |
| Dados de EU devem ficar na EU | Route 53 Geolocation + S3/DB apenas em eu-* |
| Migrar tráfego gradualmente para nova Região | Route 53 Geoproximity com bias |
| Deploy multi-region com validação | Pipeline com approval gate entre Regiões |
| S3 com endpoint global único | S3 Multi-Region Access Points |
| Conflict resolution em writes multi-region | DynamoDB: last writer wins. Custom: event sourcing |
