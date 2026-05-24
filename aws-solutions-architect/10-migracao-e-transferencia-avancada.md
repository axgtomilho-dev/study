# 10. Migração e Transferência Avançada

> **Base no Practitioner:** `../aws-practitioner/11-migracao.md`
> Aqui: Snow Family detalhado, DMS em profundidade, estratégias de migração híbrida, decisão de transfer method.

---

## Decision Tree — Como transferir dados?

```mermaid
graph TD
    Q["📦 Quanto dados?<br/>+ Banda de rede?"] --> SM["< 1 TB<br/>Boa rede"]
    Q --> MED["1-10 TB<br/>Boa rede"]
    Q --> BIG["10-80 TB"]
    Q --> HUGE["80 TB - 10 PB"]
    Q --> MASSIVE["> 10 PB"]

    SM --> CLI["📤 AWS CLI / S3 API"]
    MED --> DSYNC["🔄 DataSync<br/>Acelerado"]
    BIG --> SBE["📦 Snowball Edge<br/>(80 TB)"]
    HUGE --> MSBE["📦📦📦 Múltiplos<br/>Snowball Edge"]
    MASSIVE --> SMOB["🚛 Snowmobile<br/>(100 PB)"]

    Q2["🔄 Contínua?"] --> DSYNC2["DataSync<br/>(agendado)"]
    Q2 --> DMS2["DMS + CDC<br/>(banco)"]
    Q2 --> KIN["Kinesis Firehose<br/>(streaming)"]
```

**Regra prática:** calcular tempo de transferência pela rede. Se demora **semanas**, use Snow Family.

---

## AWS Snow Family — Detalhado

### Snowcone

| Aspecto | Valor |
|---|---|
| Armazenamento | **8 TB HDD** ou **14 TB SSD** |
| Peso | ~2 kg |
| Computação | 2 vCPUs, 4 GB RAM |
| Transferência | Offline (envio físico) ou **online via DataSync** |
| Quando usar | Ambientes remotos, borda, espaços apertados |

### Snowball Edge

| Variante | Storage | Compute | Quando usar |
|---|---|---|---|
| **Storage Optimized** | **80 TB** utilizável | 40 vCPUs, 80 GB RAM | Transferência massiva |
| **Compute Optimized** | **42 TB** utilizável | 104 vCPUs, 416 GB RAM | Processamento local + transferência |

**Funcionalidades adicionais:**
- Pode executar **EC2 instances** e **Lambda functions** localmente
- Clustering: até **15 Snowball Edge** em cluster para storage distribuído
- Compatível com **S3-compatible storage** no dispositivo

### Snowmobile

- **100 PB** por caminhão
- Segurança física (escolta, GPS, vigilância 24/7)
- Tempo: ~semanas para transferência + transporte
- Usado para migração de **data centers inteiros**

**Cenário SAA:**
> "Migrar 50 TB, rede de 100 Mbps" → cálculo: 50 TB / 100 Mbps ≈ 46 dias. **Snowball Edge** (dias vs semanas)
> "Processar dados em local remoto sem internet confiável" → **Snowball Edge Compute Optimized**
> "Migrar 5 PB de um data center" → **Múltiplos Snowball Edge** (Snowmobile a partir de ~10 PB)

---

## AWS DMS — Em Profundidade

### Arquitetura

```mermaid
graph LR
    subgraph "On-Premises"
        SRC["🗄️ Oracle<br/>Source DB"]
    end

    subgraph "AWS"
        SCT["🔧 SCT<br/>Schema Conversion"] -->|"Converte schema"| TGT
        DMS["🔄 DMS<br/>Replication Instance"] -->|"Migra dados"| TGT["🗄️ Aurora PostgreSQL<br/>Target DB"]
    end

    SRC -->|"Full Load + CDC"| DMS
    SRC -->|"Schema"| SCT
```

- A **Replication Instance** é uma EC2 gerenciada que executa as tasks de migração
- Dimensionar corretamente (CPU, memória) é importante para performance

### Tipos de migração

| Tipo | Descrição |
|---|---|
| **Full Load** | Copia todos os dados existentes de uma vez |
| **CDC (Change Data Capture)** | Replica apenas mudanças contínuas |
| **Full Load + CDC** | Cópia inicial + replicação contínua de mudanças |

### Migrações Homogêneas vs Heterogêneas

**Homogênea** (mesmo engine): MySQL → MySQL, Oracle → Oracle
- DMS direto, sem conversão de schema

**Heterogênea** (engines diferentes): Oracle → Aurora PostgreSQL
- **AWS SCT (Schema Conversion Tool)** primeiro — converte schema, stored procedures, views
- Depois **DMS** para migrar os dados

### Fontes e Destinos

**Fontes:** Oracle, SQL Server, MySQL, PostgreSQL, MongoDB, SAP, S3, Azure SQL e mais

**Destinos:** RDS, Aurora, DynamoDB, Redshift, S3, OpenSearch, Kinesis Data Streams, DocumentDB, Neptune

**Cenário SAA:**
> "Migrar Oracle on-premises para Aurora PostgreSQL" → **SCT (converter schema) + DMS (migrar dados)**
> "Migrar com zero downtime" → **DMS Full Load + CDC** (source continua operando)
> "Migrar dados de S3 para DynamoDB" → **DMS com S3 como source**

---

## AWS DataSync vs Storage Gateway vs Transfer Family

| Serviço | Propósito | Protocolo | Direção |
|---|---|---|---|
| **DataSync** | Migração/sync de dados | Agente proprietário | On-prem → AWS (one-time ou recorrente) |
| **Storage Gateway** | Integração híbrida contínua | NFS, SMB, iSCSI | On-prem ↔ AWS (acesso contínuo) |
| **Transfer Family** | Transferência de parceiros/clientes | SFTP, FTPS, FTP, AS2 | Externo → S3/EFS |

**Regra de decisão:**
- **DataSync** — "migrar dados" ou "sincronizar periodicamente"
- **Storage Gateway** — "acessar storage AWS como se fosse local" (uso contínuo)
- **Transfer Family** — "parceiros enviam arquivos via SFTP"

---

## Storage Gateway — Tipos Detalhados

### S3 File Gateway

- Apresenta S3 como **file share NFS/SMB** no on-premises
- Cache local dos arquivos mais acessados
- Arquivos no S3, acessados como file system
- Suporta Lifecycle Policies no S3

### FSx File Gateway

- Cache local para **FSx for Windows File Server**
- Acesso SMB com integração Active Directory
- Para usuários que precisam de acesso de baixa latência a FSx

### Volume Gateway

| Modo | Descrição |
|---|---|
| **Cached** | Dados no S3, cache local do hot data |
| **Stored** | Dados locais, backup assíncrono para S3 |

- Apresenta volumes **iSCSI** para o servidor on-premises
- Snapshots de volumes podem criar EBS volumes na AWS

### Tape Gateway

- Substitui biblioteca de fitas físicas por **Virtual Tape Library (VTL)** no S3/Glacier
- Compatível com softwares de backup existentes (Veeam, NetBackup, etc.)
- Fitas arquivadas no S3 Glacier ou Glacier Deep Archive

**Cenário SAA:**
> "Aplicação on-premises precisa acessar S3 como NFS" → **S3 File Gateway**
> "Substituir fitas de backup por storage na nuvem" → **Tape Gateway**
> "Volumes iSCSI com backup na AWS" → **Volume Gateway**

---

## Cenários clássicos SAA — Migração

| Cenário | Solução |
|---|---|
| 50 TB para migrar, rede lenta | Snowball Edge |
| Data center inteiro (petabytes) | Múltiplos Snowball Edge ou Snowmobile |
| Migrar banco Oracle → Aurora | SCT + DMS |
| Migrar banco com zero downtime | DMS Full Load + CDC |
| Sincronizar dados on-prem → S3 periodicamente | DataSync |
| Acesso contínuo a S3 como file share | Storage Gateway (S3 File) |
| Parceiros enviam arquivos via SFTP | Transfer Family |
| Processamento de dados em local remoto | Snowball Edge Compute Optimized |
| Substituir fitas de backup | Tape Gateway → S3 Glacier |
| Calcular se precisa de Snow | Dados / Bandwidth rede = tempo. Se > semanas → Snow |
