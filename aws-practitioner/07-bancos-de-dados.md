# 7. Bancos de Dados

## Bancos Relacionais

### Amazon RDS (Relational Database Service)

Serviço gerenciado para bancos de dados **relacionais**. A AWS cuida de: provisionamento, patching, backup, recuperação e réplicas.

**Engines suportados:**

- MySQL
- PostgreSQL
- MariaDB
- Oracle
- SQL Server
- **Amazon Aurora** (engine próprio da AWS)

**Funcionalidades importantes para a prova:**

- **Multi-AZ** — réplica em standby em outra AZ para alta disponibilidade (failover automático)
- **Read Replicas** — réplicas de leitura para melhorar performance (até 15 réplicas no Aurora)
- **Backups automáticos** — retenção de 1-35 dias, point-in-time recovery
- **Snapshots manuais** — backups sob demanda, sem expiração

**O que a AWS gerencia (responsabilidade compartilhada):**

- Hardware, patching do SO, backups, alta disponibilidade
- **O cliente gerencia:** dados, esquemas, queries, controle de acesso ao banco

**Na prova:** "banco relacional gerenciado" = RDS. "Instalar meu próprio banco no servidor" = EC2 (não RDS).

### Amazon Aurora

Engine de banco de dados **próprio da AWS**, compatível com MySQL e PostgreSQL. Projetado para a nuvem com performance e disponibilidade superiores.

**Pontos-chave para a prova:**

- Até **5x mais rápido** que MySQL padrão e **3x mais rápido** que PostgreSQL
- Armazenamento **auto-scaling** de 10 GB até 128 TB
- **6 cópias** dos dados em 3 AZs automaticamente
- Até **15 Read Replicas** com baixa latência
- **Aurora Serverless** — escala automaticamente a capacidade com base na demanda (pague por uso)

**Na prova:** "banco relacional com melhor performance e disponibilidade na AWS" = Aurora.

---

## Bancos NoSQL

### Amazon DynamoDB

Banco de dados **NoSQL** (chave-valor e documento) totalmente gerenciado, serverless.

**Pontos-chave para a prova:**

- Latência de **milissegundos de um dígito** em qualquer escala
- **Serverless** — não há servidores para gerenciar
- Escala automaticamente (capacidade sob demanda ou provisionada)
- **DynamoDB Accelerator (DAX)** — cache in-memory para DynamoDB (microsegundos)
- **Global Tables** — replicação multi-região totalmente gerenciada
- **DynamoDB Streams** — captura de mudanças em tempo real

**Na prova:** "banco NoSQL serverless" ou "latência de milissegundos" = DynamoDB.

### Amazon DocumentDB

Banco de dados de **documentos** compatível com **MongoDB**. Totalmente gerenciado.

**Na prova:** "compatível com MongoDB" = DocumentDB.

---

## Banco de Grafos

### Amazon Neptune

Banco de dados de **grafos** totalmente gerenciado. Ideal para dados altamente conectados.

**Casos de uso:**

- Redes sociais (quem conhece quem)
- Mecanismos de recomendação
- Detecção de fraudes
- Knowledge graphs

**Na prova:** "banco de grafos" ou "dados com relacionamentos complexos" = Neptune.

---

## Data Warehouse

### Amazon Redshift

Serviço de **data warehouse** (armazém de dados) para análise de grandes volumes de dados usando SQL.

**Pontos-chave para a prova:**

- Otimizado para **OLAP** (análise), não OLTP (transações)
- Armazenamento colunar para queries analíticas rápidas
- Escala de GB a petabytes
- **Redshift Spectrum** — consulta dados diretamente no S3 sem carregar no Redshift
- **Redshift Serverless** — sem necessidade de gerenciar clusters

**Na prova:** "data warehouse" ou "análise de grandes volumes com SQL" = Redshift.

---

## Cache

### Amazon ElastiCache

Serviço de **cache in-memory** totalmente gerenciado. Melhora performance de leitura em aplicações.

**Engines:**

- **Redis** — mais recursos (replicação, persistência, pub/sub, tipos de dados avançados)
- **Memcached** — mais simples, multi-threaded, ideal para cache simples

**Casos de uso:**

- Cache de sessões de usuário
- Cache de queries frequentes de banco de dados
- Leaderboards em tempo real (Redis)

**Na prova:** "cache in-memory para reduzir carga no banco" = ElastiCache.

---

## Bancos de Dados Especializados (cobrados na prova)

### Amazon Keyspaces

Banco de dados compatível com **Apache Cassandra**, serverless e totalmente gerenciado.

**Na prova:** "compatível com Cassandra" = Amazon Keyspaces.

### Amazon Timestream

Banco de dados de **séries temporais** serverless, otimizado para dados de IoT e operacionais (métricas, logs com timestamp).

**Na prova:** "armazenar dados de séries temporais" ou "dados de IoT com timestamp" = Timestream.

### Amazon QLDB (Quantum Ledger Database)

Banco de dados de **ledger** (livro-razão) totalmente gerenciado. Fornece um log de transações **imutável e verificável criptograficamente**.

- Não é descentralizado (diferente de blockchain)
- Histórico completo e imutável de todas as mudanças

**Na prova:** "histórico imutável de transações" ou "ledger verificável" = QLDB.

### Amazon MemoryDB for Redis

Banco de dados **in-memory** durável compatível com Redis. Diferente do ElastiCache, o MemoryDB é projetado como **banco de dados primário** (não apenas cache).

**Na prova:** "banco de dados primário in-memory com durabilidade" = MemoryDB. "Cache temporário" = ElastiCache.

---

## Comparação dos bancos de dados

| Tipo | Serviço | Quando usar |
|---|---|---|
| Relacional gerenciado | RDS | CRUD, transações, SQL tradicional |
| Relacional alta performance | Aurora | Melhor performance/disponibilidade, compatível MySQL/PostgreSQL |
| NoSQL chave-valor | DynamoDB | Serverless, escala massiva, baixa latência |
| Documentos (MongoDB) | DocumentDB | Migrar workloads MongoDB |
| Grafos | Neptune | Relacionamentos complexos, redes sociais |
| Data warehouse | Redshift | Analytics, OLAP, consultas analíticas |
| Cache in-memory | ElastiCache | Reduzir latência, cache de sessão |

```mermaid
graph TD
    Q["🤔 Qual banco usar?"] --> SQL{"Relacional<br/>(SQL)?"}
    Q --> NOSQL{"NoSQL?"}
    Q --> SPEC{"Especializado?"}

    SQL -->|"MySQL/PostgreSQL<br/>alta performance"| AUR["⭐ Aurora"]
    SQL -->|"Oracle/SQL Server<br/>ou outros"| RDS["🗄️ RDS"]

    NOSQL -->|"Chave-valor<br/>serverless"| DDB["⚡ DynamoDB"]
    NOSQL -->|"Documentos<br/>MongoDB"| DOC["📄 DocumentDB"]

    SPEC -->|"Grafos"| NEP["🕸️ Neptune"]
    SPEC -->|"Analytics OLAP"| RED["📊 Redshift"]
    SPEC -->|"Cache in-memory"| ELC["💨 ElastiCache"]

    DDB -.->|"Cache μs"| DAX["🚀 DAX"]
```

---

## Resumo rápido para a prova

| Pergunta | Serviço |
|---|---|
| Banco relacional gerenciado | RDS |
| Melhor performance relacional na AWS | Aurora |
| NoSQL serverless, milissegundos | DynamoDB |
| Compatível com MongoDB | DocumentDB |
| Dados com grafos/relacionamentos | Neptune |
| Data warehouse / analytics SQL | Redshift |
| Cache in-memory | ElastiCache |
| Cache específico para DynamoDB | DAX |
| Banco relacional que escala sob demanda | Aurora Serverless |
| Compatível com Cassandra | Keyspaces |
| Séries temporais (IoT) | Timestream |
| Histórico imutável de transações | QLDB |
| Banco primário in-memory (não só cache) | MemoryDB for Redis |
