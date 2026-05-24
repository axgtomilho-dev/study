# 07. Bancos de Dados — Escolha Arquitetural

> **Base no Practitioner:** `../aws-practitioner/07-bancos-de-dados.md`
> Aqui: como **escolher** o banco certo para cada cenário, Read Replicas vs Multi-AZ, Aurora Global, arquiteturas multi-region.

---

## Decision Tree — Qual banco usar?

```
Preciso de banco de dados →
├── Relacional (SQL, transações ACID)?
│   ├── Precisa de compatibilidade MySQL/PostgreSQL com alta performance? → Aurora
│   ├── Precisa de outro engine (Oracle, SQL Server)? → RDS
│   ├── Precisa escalar automaticamente (serverless)? → Aurora Serverless
│   └── Precisa de controle total do banco? → EC2 self-managed
│
├── Chave-Valor / Documento (NoSQL)?
│   ├── Serverless, escala massiva, milissegundos? → DynamoDB
│   ├── Compatibilidade com MongoDB? → DocumentDB
│   └── Cache in-memory? → ElastiCache / DAX
│
├── Grafos (relacionamentos complexos)? → Neptune
│
├── Time-Series? → Amazon Timestream
│
├── Ledger (imutável, auditável)? → Amazon QLDB
│
├── Wide-Column? → Amazon Keyspaces (Cassandra)
│
└── Data Warehouse (OLAP, analytics)? → Redshift
```

---

## Read Replicas vs Multi-AZ (RDS)

**Dois conceitos completamente diferentes — a prova testa se você confunde.**

### Read Replicas

**Propósito:** melhorar **performance de leitura**.

- Réplica **assíncrona** (eventual consistency)
- Até **15 réplicas** (Aurora) ou **5** (outros RDS)
- Podem estar na mesma AZ, outra AZ, ou **outra Região** (cross-region)
- Aplicação lê da réplica — reduz carga no primário
- Podem ser **promovidas** a banco standalone (processo manual, irreversível)
- Tráfego de replicação **dentro da Região** é gratuito; **cross-Region** é cobrado

### Multi-AZ

**Propósito:** garantir **alta disponibilidade**.

- Réplica **síncrona** em standby em outra AZ
- Standby **não aceita leitura** (apenas failover)
- Failover automático em ~60-120 segundos (DNS switch)
- Mesmo endpoint DNS — aplicação não precisa mudar
- É transparente para a aplicação

```mermaid
graph TB
    subgraph "Multi-AZ (Alta Disponibilidade)"
        PRIM["🟢 RDS Primary<br/>Read + Write"] -->|"Replicação SÍNCRONA"| STBY["🔴 Standby<br/>Não aceita leitura"]
        STBY -->|"Failover automático<br/>~60-120s"| PRIM
    end

    subgraph "Read Replicas (Performance)"
        PRIM2["🟢 RDS Primary<br/>Read + Write"] -->|"Replicação ASSÍNCRONA"| RR1["📖 Read Replica 1"]
        PRIM2 -->|"Replicação ASSÍNCRONA"| RR2["📖 Read Replica 2"]
        PRIM2 -->|"Cross-Region"| RR3["📖 Read Replica<br/>Outra Região"]
        APP["🖥️ App"] -->|"Writes"| PRIM2
        APP -->|"Reads"| RR1
        APP -->|"Reads"| RR2
    end
```

### Comparação

| Aspecto | Read Replica | Multi-AZ |
|---|---|---|
| Propósito | Performance (leitura) | Disponibilidade |
| Replicação | Assíncrona | Síncrona |
| Aceita leitura? | Sim | Não (standby) |
| Failover automático? | Não (promoção manual) | Sim |
| Cross-Region? | Sim | Não (mesma Região) |
| Pode combinar? | Sim — Read Replica com Multi-AZ habilitado |

**Cenário SAA:**
> "Reduzir carga de leitura no banco" → **Read Replica**
> "Banco com failover automático" → **Multi-AZ**
> "Ambos: leitura + HA" → **Multi-AZ + Read Replicas**
> "DR em outra Região" → **Cross-Region Read Replica** (pode promover em caso de desastre)

---

## Aurora — Detalhes Arquiteturais

### Storage Architecture

- Armazenamento distribuído em **6 cópias em 3 AZs**
- Auto-healing: dados corrompidos são reparados automaticamente
- Storage auto-scaling: 10 GB → 128 TB

### Aurora Replicas

- Até **15 réplicas** com replicação em **milissegundos** (mesmo storage compartilhado)
- Failover automático com **prioridade configurável** (tiers 0-15)
- Endpoints:
  - **Cluster Endpoint** → primário (read-write)
  - **Reader Endpoint** → load balancing entre réplicas (read-only)
  - **Custom Endpoint** → subconjunto de réplicas para workloads específicos

### Aurora Serverless v2

- Escala automaticamente em **incrementos de 0.5 ACU** (Aurora Capacity Units)
- Escala em **segundos** (não minutos como v1)
- Suporta Read Replicas, Multi-AZ e Global Database
- Ideal para: cargas imprevisíveis, dev/test, aplicações intermitentes

### Aurora Global Database

- **1 Região primária** (read-write) + até **5 Regiões secundárias** (read-only)
- Replicação cross-region em **< 1 segundo**
- Promoção de Região secundária em **< 1 minuto** (RPO ~1s)
- Cada Região secundária pode ter **até 16 Read Replicas**

```mermaid
graph LR
    subgraph "us-east-1 (Primária)"
        AW["✏️ Aurora Writer"] --> AS1["📖 Reader 1"]
        AW --> AS2["📖 Reader 2"]
    end

    subgraph "eu-west-1 (Secundária)"
        AR1["📖 Reader 3"]
        AR2["📖 Reader 4"]
    end

    subgraph "ap-southeast-1 (Secundária)"
        AR3["📖 Reader 5"]
    end

    AW -->|"Replicação < 1s"| AR1
    AW -->|"Replicação < 1s"| AR3
    AR1 -.->|"Promoção < 1min<br/>em caso de DR"| AW
```

**Cenário SAA:**
> "Banco relacional com RPO < 1 segundo cross-region" → **Aurora Global Database**
> "Banco que escala sem gerenciamento" → **Aurora Serverless v2**

---

## DynamoDB — Detalhes Arquiteturais

### Capacidade

| Modo | Descrição | Quando usar |
|---|---|---|
| **Provisioned** | Define RCU/WCU antecipadamente (pode usar Auto Scaling) | Carga previsível |
| **On-Demand** | Paga por requisição, sem provisionar | Carga imprevisível, novos workloads |

**RCU (Read Capacity Unit):** 1 RCU = 1 leitura strongly consistent (4 KB) ou 2 leituras eventually consistent (4 KB)

**WCU (Write Capacity Unit):** 1 WCU = 1 gravação de até 1 KB

### Global Tables

- Replicação **active-active** entre Regiões
- Leitura e escrita em **qualquer Região**
- Replicação em **milissegundos**
- Requer DynamoDB Streams habilitado

### DAX (DynamoDB Accelerator)

- Cache in-memory **transparente** para DynamoDB
- Latência de **microsegundos** (vs milissegundos do DynamoDB)
- Compatível com API do DynamoDB (não precisa mudar código)
- Ideal para: leituras repetitivas intensas

**DAX vs ElastiCache para DynamoDB:**
- **DAX** — cache transparente, sem mudança de código, específico para DynamoDB
- **ElastiCache** — cache genérico, requer lógica de cache na aplicação, funciona com qualquer fonte

### TTL (Time to Live)

- Define expiração automática de itens
- Itens expirados são deletados automaticamente (sem custo de WCU)
- Ideal para: sessões, tokens temporários, dados efêmeros

---

## ElastiCache — Padrões de Caching

### Lazy Loading (Cache-Aside)

```
App → Cache hit? → Sim → Retorna dado do cache
                  → Não → Lê do banco → Grava no cache → Retorna
```

- **Vantagem:** cache contém apenas dados solicitados
- **Desvantagem:** cache miss = 3 chamadas (cache + banco + write cache), dados podem ficar stale

### Write-Through

```
App → Grava no banco → Grava no cache
```

- **Vantagem:** cache sempre atualizado
- **Desvantagem:** penalidade de escrita (2 writes), cache pode conter dados nunca lidos

### Combinação ideal: **Lazy Loading + TTL** — dados eventualmente atualizados, sem dados stale eternamente.

```mermaid
sequenceDiagram
    participant App as 🖥️ App
    participant Cache as 💨 ElastiCache
    participant DB as 🗄️ RDS

    Note over App,DB: Lazy Loading (Cache-Aside)
    App->>Cache: GET user:123
    alt Cache HIT ✅
        Cache-->>App: Dados do cache
    else Cache MISS ❌
        Cache-->>App: null
        App->>DB: SELECT * FROM users WHERE id=123
        DB-->>App: Dados do banco
        App->>Cache: SET user:123 (com TTL)
    end
```

---

## Cenários clássicos SAA — Bancos de Dados

| Cenário | Solução |
|---|---|
| Banco relacional de melhor performance AWS | Aurora |
| Banco relacional multi-region, RPO < 1s | Aurora Global Database |
| NoSQL serverless, escala massiva | DynamoDB On-Demand |
| NoSQL multi-region active-active | DynamoDB Global Tables |
| Reduzir latência de leitura DynamoDB | DAX |
| Reduzir latência de leitura RDS | ElastiCache (Lazy Loading) |
| Banco relacional com carga imprevisível | Aurora Serverless v2 |
| Compatibilidade MongoDB gerenciada | DocumentDB |
| Carga transacional pesada (OLTP) | Aurora ou RDS |
| Analytics pesadas (OLAP) | Redshift |
| Dados imutáveis/auditáveis (ledger) | QLDB |
| Grafos e relacionamentos | Neptune |
| Separar leitura e escrita no banco | Read Replicas |
