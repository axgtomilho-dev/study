# 6. Armazenamento

## Armazenamento de Objetos

### Amazon S3 (Simple Storage Service)

Serviço de armazenamento de **objetos** com durabilidade de 99,999999999% (11 noves). Um dos serviços mais importantes da AWS.

**Conceitos fundamentais:**

- **Bucket** — container de objetos (nome único globalmente)
- **Objeto** — arquivo + metadados (até 5 TB por objeto)
- **Key** — caminho/nome do objeto dentro do bucket
- Armazenamento **ilimitado** — sem limite de objetos por bucket
- Acesso via HTTP/HTTPS (API REST)

**Funcionalidades importantes para a prova:**

- **Versionamento** — mantém múltiplas versões de um objeto
- **Criptografia** — server-side (SSE-S3, SSE-KMS, SSE-C) e client-side
- **Replicação** — Cross-Region (CRR) e Same-Region (SRR)
- **Lifecycle Policies** — mover objetos automaticamente entre classes de armazenamento
- **Bucket Policies** — controle de acesso no nível do bucket (JSON)
- **ACLs** — controle de acesso no nível do objeto (legado, evitar)
- **S3 Block Public Access** — barreira extra contra exposição acidental

**Classes de armazenamento:**

| Classe | Uso | Disponibilidade |
|---|---|---|
| **S3 Standard** | Acesso frequente | 99,99% |
| **S3 Standard-IA** | Acesso infrequente, acesso rápido quando necessário | 99,9% |
| **S3 One Zone-IA** | Infrequente, uma AZ só (mais barato, menos resiliente) | 99,5% |
| **S3 Intelligent-Tiering** | Move automaticamente entre tiers com base no padrão de acesso | 99,9% |
| **S3 Glacier Instant Retrieval** | Arquivamento com acesso em milissegundos | 99,9% |
| **S3 Glacier Flexible Retrieval** | Arquivamento com recuperação em minutos a horas | 99,99% |
| **S3 Glacier Deep Archive** | Arquivamento de longo prazo, recuperação em 12-48 horas | 99,99% |

```mermaid
graph TD
    subgraph "S3 Lifecycle - Transição entre classes"
        STD["S3 Standard<br/>Acesso frequente"] -->|"30+ dias"| IA["S3 Standard-IA<br/>Acesso infrequente"]
        STD -->|"30+ dias"| IT["S3 Intelligent-Tiering<br/>Automático"]
        IA -->|"dias"| GIR["Glacier Instant Retrieval<br/>ms de acesso"]
        IA -->|"dias"| GFR["Glacier Flexible<br/>min-horas"]
        GFR -->|"dias"| GDA["Glacier Deep Archive<br/>12-48h ⬅️ MENOR CUSTO"]
    end

    style STD fill:#4caf50,color:#fff
    style GDA fill:#1565c0,color:#fff
```

### Amazon S3 Intelligent-Tiering

Move objetos automaticamente entre tiers de acesso frequente e infrequente **sem impacto na performance**. Cobra uma pequena taxa de monitoramento por objeto.

**Na prova:** "não sei o padrão de acesso dos dados" = S3 Intelligent-Tiering.

### Amazon S3 Glacier / Glacier Deep Archive

Armazenamento de **arquivamento** de baixo custo para dados que raramente são acessados.

- **Glacier Flexible Retrieval** — recuperação em minutos (Expedited) a horas (Standard/Bulk)
- **Glacier Deep Archive** — mais barato de todos, recuperação em **12-48 horas**

**Na prova:** "armazenar dados por anos com menor custo" = Glacier Deep Archive.

### Amazon S3 Select

Permite usar **consultas SQL simples** para extrair apenas os dados necessários de um objeto S3 (CSV, JSON, Parquet), sem baixar o objeto inteiro.

**Na prova:** "filtrar dados dentro de um objeto S3" = S3 Select.

---

## Armazenamento de Arquivos

### Amazon EFS (Elastic File System)

Sistema de arquivos **NFS gerenciado** que pode ser montado simultaneamente por múltiplas instâncias EC2.

**Pontos-chave para a prova:**

- **Compartilhado** — múltiplas instâncias acessam o mesmo sistema de arquivos
- Escala automaticamente (cresce e encolhe conforme uso)
- Funciona apenas com **Linux**
- Multi-AZ por padrão
- Cobrança por GB armazenado

**Na prova:** "armazenamento compartilhado entre múltiplas instâncias Linux" = EFS.

### Amazon FSx

Sistemas de arquivos **totalmente gerenciados** para cargas específicas:

- **FSx for Windows File Server** — servidor de arquivos Windows com suporte a SMB e Active Directory
- **FSx for Lustre** — sistema de arquivos de alta performance para HPC (High Performance Computing) e ML

**Na prova:** "file server Windows" = FSx for Windows. "HPC de alta performance" = FSx for Lustre.

---

## Armazenamento de Blocos

### Amazon EBS (Elastic Block Store)

Volumes de armazenamento em **blocos** que se anexam a instâncias EC2. Equivalente a um HD/SSD virtual.

**Pontos-chave para a prova:**

- **Anexado a UMA instância por vez** (com exceção de EBS Multi-Attach para io1/io2)
- Persiste independentemente do ciclo de vida da instância (se configurado)
- Preso a uma **AZ específica** — para mover, crie um snapshot
- **Snapshots** — backups incrementais armazenados no S3
- Tipos: gp3/gp2 (SSD geral), io1/io2 (SSD alta performance), st1 (HDD throughput), sc1 (HDD cold)

**Na prova:** "armazenamento de disco para EC2" = EBS. "Armazenamento que persiste após terminar a instância" = EBS (não instance store).

---

## Armazenamento Híbrido

### AWS Storage Gateway

Conecta a infraestrutura **on-premises ao armazenamento AWS**. Ideal para ambientes híbridos.

**Tipos:**

| Tipo | Descrição |
|---|---|
| **File Gateway** | Acessa S3 como um file server NFS/SMB |
| **Volume Gateway** | Volumes iSCSI com backup no S3 |
| **Tape Gateway** | Substitui fitas físicas por armazenamento virtual no S3/Glacier |

**Na prova:** "integrar storage on-premises com a nuvem" = Storage Gateway.

### AWS DataSync

Serviço de **transferência de dados** automatizada e acelerada entre on-premises e AWS (S3, EFS, FSx).

- Transfere até 10x mais rápido que ferramentas tradicionais
- Agendamento, validação de integridade e criptografia incluídos

**Na prova:** "migrar/transferir grandes volumes de dados para a AWS" = DataSync.

### AWS Backup

Serviço centralizado para **gerenciar e automatizar backups** de múltiplos serviços AWS (EC2, EBS, RDS, DynamoDB, EFS, FSx, S3).

- **Backup Plans** — políticas automatizadas de backup (frequência, retenção, regras de transição)
- **Backup Vault** — armazena backups com criptografia
- **Cross-Region e Cross-Account** — cópia de backups para outra Região ou conta
- Suporta conformidade com **AWS Backup Vault Lock** (backups imutáveis)

**Na prova:** "centralizar backups de múltiplos serviços" ou "backup automatizado e gerenciado" = AWS Backup.

### S3 Transfer Acceleration

Acelera uploads para S3 usando **Edge Locations** da CloudFront como ponto de entrada. O dado viaja pela rede backbone da AWS em vez da internet pública.

**Na prova:** "upload rápido de longa distância para S3" = S3 Transfer Acceleration.

---

## Comparação dos tipos de armazenamento

| Tipo | Serviço | Acesso | Persistência |
|---|---|---|---|
| **Objetos** | S3 | Via HTTP/API | Independente |
| **Arquivos** | EFS, FSx | Montagem NFS/SMB | Compartilhado |
| **Blocos** | EBS | Anexado a EC2 | Vinculado a AZ |
| **Temporário** | Instance Store | Local ao host EC2 | Perdido ao parar instância |

```mermaid
graph TB
    subgraph "Tipos de Armazenamento AWS"
        subgraph "Objetos"
            S3["📦 S3<br/>HTTP/API<br/>Ilimitado"]
        end
        subgraph "Blocos"
            EBS["💾 EBS<br/>1 instância por AZ"]
            IS["⚡ Instance Store<br/>Efêmero, ultra-rápido"]
        end
        subgraph "Arquivos"
            EFS["📂 EFS<br/>NFS Linux<br/>Multi-AZ"]
            FSX["📁 FSx<br/>Windows/Lustre"]
        end
        subgraph "Híbrido"
            SGW["🔗 Storage Gateway<br/>On-prem ↔ AWS"]
            DS["🔄 DataSync<br/>Migração rápida"]
        end
    end

    EC2["🖥️ EC2"] --> EBS
    EC2 --> IS
    EC2 --> EFS
    App["📱 App"] -->|"HTTP"| S3
    OnPrem["🏢 On-Prem"] --> SGW --> S3
```

---

## Resumo rápido para a prova

| Pergunta | Serviço |
|---|---|
| Armazenamento de objetos ilimitado | S3 |
| Não sei o padrão de acesso | S3 Intelligent-Tiering |
| Arquivamento de menor custo (12-48h) | S3 Glacier Deep Archive |
| Sistema de arquivos compartilhado Linux | EFS |
| File server Windows com AD | FSx for Windows |
| Disco virtual para EC2 | EBS |
| Backup de EBS | EBS Snapshots |
| Integrar storage on-premises com AWS | Storage Gateway |
| Transferir dados on-premises → AWS | DataSync |
| Consulta SQL dentro de objeto S3 | S3 Select |
| Upload rápido para S3 de longa distância | S3 Transfer Acceleration |
| Centralizar backups de múltiplos serviços | AWS Backup |
