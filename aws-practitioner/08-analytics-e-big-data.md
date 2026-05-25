# 8. Analytics e Big Data

## Serviços de Analytics

### Amazon EMR (Elastic MapReduce)

Plataforma gerenciada de **big data** que usa frameworks open-source como Apache Spark, Hadoop, Hive e Presto para processar grandes volumes de dados.

**Pontos-chave para a prova:**

- Processa petabytes de dados
- Usa clusters de instâncias EC2 (pode usar Spot para reduzir custos)
- Ideal para: ETL em larga escala, análise de logs, machine learning distribuído

**Na prova:** "processar big data com Hadoop/Spark" = EMR.

### AWS Glue

Serviço de **ETL (Extract, Transform, Load) serverless**. Prepara e transforma dados para analytics.

**Componentes importantes:**

- **Glue Data Catalog** — catálogo centralizado de metadados (descobre e registra automaticamente tabelas e schemas)
- **Glue Jobs** — executam transformações de dados (Python/Spark)
- **Glue Crawlers** — escaneiam fontes de dados (S3, RDS, DynamoDB) e populam o Data Catalog automaticamente

**Na prova:** "ETL serverless" ou "catálogo de metadados" = Glue.

### Amazon Athena

Serviço de **consulta SQL interativa** que analisa dados diretamente no **S3**, sem necessidade de carregar em um banco de dados.

**Pontos-chave para a prova:**

- **Serverless** — não há infraestrutura para gerenciar
- Paga apenas pelos **dados escaneados** pela query
- Suporta CSV, JSON, Parquet, ORC e mais
- Integra-se com o Glue Data Catalog para descobrir schemas
- Ideal para: análise ad-hoc, queries em logs, exploração de dados

**Na prova:** "consultar dados no S3 usando SQL sem servidor" = Athena.

### Amazon Kinesis

Plataforma para coletar, processar e analisar **dados em tempo real (streaming)**.

**Serviços da família Kinesis:**

| Serviço | Descrição |
|---|---|
| **Kinesis Data Streams** | Ingestão de dados em tempo real para processamento customizado |
| **Kinesis Data Firehose** | Entrega dados em tempo real para destinos como S3, Redshift, OpenSearch |
| **Kinesis Data Analytics** | Análise SQL/Apache Flink em streams de dados em tempo real |

**Na prova:** "processar dados em tempo real" ou "streaming de dados" = Kinesis.

### AWS Lake Formation

Facilita a criação de um **data lake seguro** no S3 em dias (em vez de meses).

**O que faz:**

- Centraliza dados de múltiplas fontes no S3
- Controle de acesso granular (row-level e column-level security)
- Integra-se com Glue para catalogação e ETL
- Gerenciamento centralizado de permissões de dados

**Na prova:** "criar data lake seguro" = Lake Formation.

### Amazon OpenSearch Service

Serviço gerenciado baseado em **OpenSearch** (fork do Elasticsearch). Para busca, análise de logs e visualização.

**Casos de uso:**

- Busca full-text em aplicações
- Análise de logs (integra com CloudWatch Logs, Kinesis)
- Dashboards operacionais (usa OpenSearch Dashboards, ex-Kibana)

**Na prova:** "busca e análise de logs" = OpenSearch Service.

### Amazon QuickSight

Serviço de **Business Intelligence (BI)** serverless para criar dashboards e visualizações interativas.

- Conecta-se a: S3, RDS, Redshift, Athena, DynamoDB e mais
- Usa SPICE (Super-fast, Parallel, In-memory Calculation Engine)
- Suporta ML insights (detecção de anomalias, previsão)
- **Pay-per-session** — modelo de pagamento diferenciado

**Na prova:** "dashboard de BI" ou "visualização de dados interativa" = QuickSight.

### Amazon MSK (Managed Streaming for Apache Kafka)

Serviço gerenciado para executar **Apache Kafka** na AWS. Alternativa ao Kinesis para quem já usa Kafka.

**Na prova:** "streaming com Apache Kafka" = MSK. "Streaming nativo AWS" = Kinesis.

### AWS Data Exchange

Marketplace para **encontrar, assinar e usar dados de terceiros** na nuvem. Útil para enriquecer dados próprios com dados externos (financeiros, climáticos, demográficos).

**Na prova:** "obter datasets de terceiros" = Data Exchange.

---

## Fluxo típico de dados (como os serviços se conectam)

```mermaid
graph TD
    subgraph "Fontes"
        DB["🗄️ Bancos de Dados"]
        APP["📱 Aplicações"]
        IOT["📡 IoT / Streaming"]
        ONPREM["🏢 On-Premises"]
    end

    subgraph "Ingestão"
        KIN["🔄 Kinesis<br/>Streaming (tempo real)"]
        GLUE["🔧 Glue ETL<br/>Batch"]
        DS["📤 DataSync"]
    end

    subgraph "Armazenamento"
        S3["📦 S3<br/>Data Lake"]
        CATALOG["📚 Glue Data Catalog<br/>Metadados"]
    end

    subgraph "Análise"
        ATH["🔍 Athena<br/>SQL ad-hoc no S3"]
        RED["📊 Redshift<br/>Data Warehouse"]
        EMR["⚙️ EMR<br/>Spark / Hadoop"]
        OS["🔎 OpenSearch<br/>Busca e logs"]
    end

    IOT --> KIN --> S3
    DB --> GLUE --> S3
    ONPREM --> DS --> S3
    APP --> KIN

    S3 --> CATALOG
    CATALOG --> ATH
    S3 --> RED
    S3 --> EMR
    S3 --> OS

    LF["🏗️ Lake Formation<br/>Segurança do Data Lake"] -.-> S3
```

---

## Comparação dos serviços

| Necessidade | Serviço |
|---|---|
| Big data com Hadoop/Spark | EMR |
| ETL serverless | Glue |
| Catálogo de metadados | Glue Data Catalog |
| SQL no S3 (ad-hoc) | Athena |
| Dados em tempo real (streaming) | Kinesis |
| Data lake seguro | Lake Formation |
| Busca e análise de logs | OpenSearch |
| Data warehouse (OLAP) | Redshift |

---

## Resumo rápido para a prova

| Pergunta | Serviço |
|---|---|
| Processar big data com Hadoop/Spark | EMR |
| ETL serverless, catálogo de dados | Glue |
| SQL direto no S3, sem servidor | Athena |
| Processar dados em tempo real | Kinesis |
| Entregar streaming para S3/Redshift | Kinesis Data Firehose |
| Criar data lake seguro no S3 | Lake Formation |
| Busca full-text e análise de logs | OpenSearch Service |
| Dashboard de BI serverless | QuickSight |
| Streaming com Apache Kafka | MSK |
| Dados de terceiros na nuvem | Data Exchange |
