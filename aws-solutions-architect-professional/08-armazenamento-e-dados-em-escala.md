# 08. Armazenamento e Dados em Escala

> **Base SAA:** `../aws-solutions-architect/11-armazenamento-decisoes-de-arquitetura.md` e `../aws-solutions-architect/07-bancos-de-dados-escolha-arquitetural.md`.
> Aqui: data mesh, cross-account data sharing, lake house architecture, streaming avançado, data governance at scale.

---

## Lake House Architecture

Combina data lake (S3) + data warehouse (Redshift) + propósito-específico (DynamoDB, OpenSearch, etc.).

```mermaid
graph TD
    subgraph "Ingestão"
        BATCH["🔄 Batch<br/>Glue ETL, DMS"] 
        STREAM["📡 Streaming<br/>Kinesis, MSK"]
        API2["🔀 API<br/>API Gateway"]
    end

    subgraph "Armazenamento"
        S3_RAW["📦 S3 Raw Zone"]
        S3_CLEAN["📦 S3 Clean Zone"]
        S3_CURATED["📦 S3 Curated Zone"]
        RS["📊 Redshift<br/>Warehouse"]
    end

    subgraph "Consumo"
        ATH3["🔍 Athena<br/>Ad-hoc SQL"]
        RS_SPEC["📊 Redshift Spectrum<br/>SQL em S3"]
        EMR2["⚙️ EMR<br/>Spark / ML"]
        QS2["📊 QuickSight<br/>Dashboards"]
        SM2["🧪 SageMaker<br/>ML Training"]
    end

    subgraph "Governança"
        LF3["🏗️ Lake Formation<br/>Permissões, catálogo"]
        GLUE_CAT["📚 Glue Catalog"]
    end

    BATCH --> S3_RAW
    STREAM --> S3_RAW
    S3_RAW -->|"Glue ETL"| S3_CLEAN -->|"Glue ETL"| S3_CURATED
    S3_CURATED --> RS
    
    S3_CURATED --> ATH3
    S3_CURATED --> RS_SPEC
    S3_CURATED --> EMR2
    RS --> QS2
    ATH3 --> QS2
    S3_CURATED --> SM2
    
    LF3 -.-> S3_RAW
    LF3 -.-> S3_CLEAN
    LF3 -.-> S3_CURATED
    GLUE_CAT -.-> ATH3
    GLUE_CAT -.-> RS_SPEC
```

### Zonas de Dados

| Zona | Conteúdo | Formato |
|---|---|---|
| **Raw** | Dados brutos, como chegaram | JSON, CSV, logs |
| **Clean** | Dados validados, deduplicados | Parquet (colunar) |
| **Curated** | Dados agregados, prontos para consumo | Parquet particionado |

---

## Cross-Account Data Sharing

### Lake Formation Cross-Account

```mermaid
graph LR
    subgraph "Conta Produtora"
        LF_PROD["🏗️ Lake Formation"]
        S3_DATA["📦 S3 Data"]
        CAT_PROD["📚 Glue Catalog"]
    end
    
    subgraph "Conta Consumidora"
        ATH_CONS["🔍 Athena"]
        RS_CONS["📊 Redshift Spectrum"]
    end
    
    LF_PROD -->|"Grant permission<br/>via RAM ou LF"| ATH_CONS
    LF_PROD -->|"Column/Row<br/>level security"| RS_CONS
    
    ATH_CONS -.->|"Lê dados do S3<br/>via catalog compartilhado"| S3_DATA
```

**Mecanismos de compartilhamento:**

| Mecanismo | Quando usar |
|---|---|
| **Lake Formation Grants** | Data lake com permissões granulares (coluna, row) |
| **S3 Bucket Policy** | Compartilhamento simples de objetos S3 |
| **Redshift Data Sharing** | Compartilhar dados Redshift entre clusters (zero-copy) |
| **RAM** | Compartilhar recursos (Glue catalog, subnets) |
| **S3 Access Points** | Múltiplos acessos a um bucket com policies diferentes |

### Redshift Data Sharing

- Compartilha dados entre clusters Redshift **sem copiar** (zero-ETL)
- Funciona **cross-account** e **cross-region**
- Producer cluster define datashares → Consumer cluster acessa

**Cenário SAP:**
> "Equipe de analytics em outra conta precisa acessar dados Redshift sem duplicar" → **Redshift Data Sharing**

---

## Streaming Avançado

### Kinesis vs MSK (Managed Streaming for Apache Kafka)

| Aspecto | Kinesis Data Streams | Amazon MSK |
|---|---|---|
| Protocolo | API proprietária AWS | Apache Kafka nativo |
| Retenção | 1-365 dias | Ilimitada (storage S3) |
| Quando usar | AWS-native, simples | Já usa Kafka, ecosistema Kafka |
| Consumer | Lambda, KCL, Firehose | Kafka consumers nativos |
| Gerenciamento | Totalmente gerenciado | Gerenciado (mas mais controle) |

### Padrão: Event Sourcing com Streaming

```mermaid
graph LR
    APP3["📱 App"] -->|"Evento"| KIN2["📡 Kinesis / MSK"]
    KIN2 --> FIREHOSE2["🔥 Firehose<br/>→ S3 (archive)"]
    KIN2 --> LAMBDA4["⚡ Lambda<br/>→ DynamoDB (view)"]
    KIN2 --> FLINK["📊 Flink<br/>→ Real-time analytics"]
    
    FIREHOSE2 --> S3_ARCHIVE["📦 S3<br/>Event Store"]
    S3_ARCHIVE -->|"Replay"| KIN2
```

**Event Sourcing:** armazena **eventos** (fatos imutáveis) em vez de estado atual. Permite reconstruir estado a partir de eventos.

---

## Zero-ETL Integrations

AWS está investindo em integrações **sem ETL** para reduzir complexidade:

| Integração | O que faz |
|---|---|
| **Aurora → Redshift (zero-ETL)** | Replica dados de Aurora para Redshift automaticamente |
| **DynamoDB → OpenSearch (zero-ETL)** | Replica dados de DynamoDB para OpenSearch |
| **DynamoDB → Redshift (zero-ETL)** | Replica dados de DynamoDB para Redshift |
| **Redshift → S3 (auto-copy)** | Ingesta automaticamente novos arquivos S3 |

**Cenário SAP:**
> "Analytics em tempo real sobre dados transacionais do Aurora sem pipeline ETL" → **Aurora zero-ETL → Redshift**

---

## Data Mesh Pattern

Descentralizar ownership de dados: cada **domínio** (equipe) é responsável pelos seus dados como produto.

```mermaid
graph TD
    subgraph "Domínio: Vendas"
        TEAM_S["👥 Time Vendas"]
        DATA_S["📦 Data Product:<br/>Pedidos, Clientes"]
        PIPE_S["🔧 Pipeline ETL próprio"]
    end
    
    subgraph "Domínio: Logística"
        TEAM_L["👥 Time Logística"]
        DATA_L["📦 Data Product:<br/>Entregas, Rotas"]
        PIPE_L["🔧 Pipeline ETL próprio"]
    end
    
    subgraph "Plataforma (central)"
        LF4["🏗️ Lake Formation<br/>Governança"]
        CAT2["📚 Glue Catalog<br/>Discovery"]
        SEC2["🔒 Segurança<br/>Permissões"]
    end
    
    DATA_S -->|"Publicar"| CAT2
    DATA_L -->|"Publicar"| CAT2
    TEAM_L -->|"Consumir"| DATA_S
    TEAM_S -->|"Consumir"| DATA_L
    LF4 -.->|"Controle de acesso"| DATA_S
    LF4 -.->|"Controle de acesso"| DATA_L
```

**Cenário SAP:**
> "Múltiplos times com ownership de dados diferentes, governança centralizada" → **Data Mesh com Lake Formation**

---

## Cenários clássicos SAP — Dados

| Cenário | Solução |
|---|---|
| Data lake com zonas (raw/clean/curated) | S3 + Glue ETL + Lake Formation |
| Compartilhar tabelas entre contas | Lake Formation cross-account grants |
| Compartilhar Redshift sem copiar dados | Redshift Data Sharing (zero-copy) |
| Streaming com ecosistema Kafka | Amazon MSK |
| Streaming AWS-native simples | Kinesis Data Streams |
| Analytics em dados transacionais sem ETL | Aurora zero-ETL → Redshift |
| Replay de eventos passados | Event Sourcing com S3 archive |
| Governança de dados centralizada | Lake Formation + Glue Catalog |
| Row/column level security em data lake | Lake Formation |
