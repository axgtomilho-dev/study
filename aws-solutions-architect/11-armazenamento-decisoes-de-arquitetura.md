# 11. Armazenamento — Decisões de Arquitetura

> **Base no Practitioner:** `../aws-practitioner/06-armazenamento.md`
> Aqui: como **escolher** o tipo de storage certo, comparações detalhadas, decision trees para a prova.

---

## Decision Tree — Tipo de Armazenamento

```mermaid
graph TD
    Q["💾 Que tipo de acesso?"] --> OBJ{"Objetos<br/>(HTTP/API)"}
    Q --> BLK{"Blocos<br/>(disco EC2)"}
    Q --> FILE{"Arquivos<br/>(compartilhado)"}
    Q --> HYB{"Híbrido<br/>(on-premises)"}

    OBJ -->|"Frequente"| STD["S3 Standard"]
    OBJ -->|"Infrequente"| IA["S3 Standard-IA"]
    OBJ -->|"Desconhecido"| IT["S3 Intelligent-Tiering"]
    OBJ -->|"Arquivamento"| GLAC["Glacier / Deep Archive"]

    BLK -->|"Persistente"| EBS["EBS (gp3/io2/st1)"]
    BLK -->|"Efêmero, máx IOPS"| IS["Instance Store"]

    FILE -->|"Linux NFS"| EFS["EFS"]
    FILE -->|"Windows SMB"| FSXW["FSx for Windows"]
    FILE -->|"HPC"| FSXL["FSx for Lustre"]

    HYB -->|"Acesso contínuo"| SGW["Storage Gateway"]
    HYB -->|"Migração"| DSYNC["DataSync"]
    HYB -->|"Offline massivo"| SNOW["Snow Family"]
```

---

## EBS — Tipos de Volume Detalhados

### SSD (Operações aleatórias, IOPS)

| Tipo | IOPS máx | Throughput máx | Caso de uso |
|---|---|---|---|
| **gp3** | 16.000 | 1.000 MB/s | Uso geral (melhor custo-benefício) |
| **gp2** | 16.000 | 250 MB/s | Uso geral (legado, burst) |
| **io2 Block Express** | **256.000** | 4.000 MB/s | Banco de dados crítico |
| **io1** | 64.000 | 1.000 MB/s | Banco de dados (legado) |

### HDD (Operações sequenciais, throughput)

| Tipo | Throughput máx | IOPS máx | Caso de uso |
|---|---|---|---|
| **st1** | 500 MB/s | 500 | Big data, logs, data warehouse |
| **sc1** | 250 MB/s | 250 | Dados frios, menor custo |

**Regras importantes:**
- **Apenas SSD** (gp/io) pode ser **volume de boot**
- HDD **não pode** ser volume de boot
- **gp3** é geralmente a melhor escolha padrão (IOPS e throughput configuráveis independentemente)
- **io2 Block Express** para workloads que precisam de > 16.000 IOPS
- **EBS Multi-Attach** — apenas io1/io2: um volume anexado a **múltiplas instâncias** na mesma AZ

**Cenário SAA:**
> "Banco de dados com 100.000 IOPS" → **io2 Block Express**
> "Volume de uso geral com melhor custo" → **gp3**
> "Volume compartilhado entre instâncias na mesma AZ" → **io1/io2 Multi-Attach**
> "Log processing com throughput sequencial" → **st1**

---

## EBS vs Instance Store vs EFS vs S3

| Aspecto | EBS | Instance Store | EFS | S3 |
|---|---|---|---|---|
| Tipo | Bloco | Bloco | Arquivo (NFS) | Objeto |
| Persistência | Sim | **Não** | Sim | Sim |
| Acesso | 1 instância (ou Multi-Attach) | 1 instância | **Múltiplas instâncias** | Via HTTP/API |
| Escopo | 1 AZ | Host físico | Multi-AZ / Multi-Region | Global |
| Escala | Até 64 TB por volume | Fixo pelo tipo EC2 | Automática (petabytes) | Ilimitado |
| Performance máx | 256K IOPS (io2 BE) | Milhões IOPS | ~500K IOPS | 5.500 GET/s por prefixo |
| Custo | Por GB provisionado | Incluso no EC2 | Por GB usado | Por GB armazenado + requests |

---

## EFS — Detalhes para o SAA

### Classes de armazenamento

| Classe | Custo | Quando usar |
|---|---|---|
| **Standard** | Maior | Dados acessados frequentemente |
| **Standard-IA** | ~92% mais barato | Dados acessados raramente |
| **One Zone** | Menor (mesma AZ) | Dev/test, dados não-críticos |
| **One Zone-IA** | O mais barato | Dados infrequentes, não-críticos |

**Lifecycle Policy:** move automaticamente arquivos não acessados para IA classes.

### Performance Modes

| Modo | Descrição |
|---|---|
| **General Purpose** | Menor latência (padrão) |
| **Max I/O** | Maior throughput e IOPS, latência levemente maior (big data, media) |

### Throughput Modes

| Modo | Descrição |
|---|---|
| **Bursting** | Throughput escala com tamanho do filesystem |
| **Provisioned** | Throughput fixo configurável |
| **Elastic** | Escala automaticamente com a carga (recomendado) |

**Cenário SAA:**
> "Armazenamento compartilhado entre containers Fargate" → **EFS**
> "File system Linux compartilhado multi-AZ" → **EFS**
> "File system Windows com AD" → **FSx for Windows**

---

## FSx — Quando usar cada tipo

| Tipo | Protocolo | Caso de uso |
|---|---|---|
| **FSx for Windows** | SMB | File server Windows, AD, quotas, DFS |
| **FSx for Lustre** | POSIX | HPC, ML training, renderização, integração com S3 |
| **FSx for NetApp ONTAP** | NFS, SMB, iSCSI | Multi-protocol, migração de NetApp, multicloud |
| **FSx for OpenZFS** | NFS | Migração de ZFS, snapshots, compressão |

### FSx for Lustre + S3

- Lustre pode ler/escrever **diretamente do/para S3**
- Dados no S3 são apresentados como filesystem POSIX
- Ideal para: processar dados do S3 com performance de Lustre, depois escrever resultados de volta

**Cenário SAA:**
> "Processamento HPC de dados que estão no S3" → **FSx for Lustre** integrado com S3
> "Migrar NetApp para AWS com NFS + SMB" → **FSx for NetApp ONTAP**

---

## Cenários clássicos SAA — Armazenamento

| Cenário | Solução |
|---|---|
| Banco de dados com 100K+ IOPS | io2 Block Express |
| Volume boot padrão, bom custo | gp3 |
| Cache temporário, máximo IOPS | Instance Store |
| File share Linux multi-AZ | EFS |
| File share Windows com AD | FSx for Windows |
| HPC + dados no S3 | FSx for Lustre |
| Dados acessados raramente, menor custo | S3 Glacier Deep Archive |
| Padrão de acesso desconhecido | S3 Intelligent-Tiering |
| Volume compartilhado entre EC2 na mesma AZ | EBS io1/io2 Multi-Attach |
| Arquivos pequenos acessados frequentemente | EFS Standard |
