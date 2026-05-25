# 11. Migração

## Serviços de Migração

### AWS Application Migration Service (MGN)

Serviço principal para **migração lift-and-shift** de servidores para a AWS. Automatiza a replicação e conversão de servidores físicos, virtuais ou de outra nuvem para instâncias EC2.

**Como funciona:**

1. Instala um agente de replicação no servidor de origem
2. Replica continuamente os dados para a AWS (bloco a bloco)
3. Permite testar a migração antes do cutover final
4. Faz o cutover com tempo mínimo de inatividade

**Pontos-chave para a prova:**

- Substitui o antigo **AWS Server Migration Service (SMS)**
- Abordagem **lift-and-shift** — migra o servidor "como está" sem alterar código
- Suporta: Windows, Linux, servidores físicos, VMware, Hyper-V, outras nuvens
- Replicação contínua até o momento do cutover

**Na prova:** "migrar servidores para AWS" ou "lift-and-shift" = AWS MGN (Application Migration Service).

### AWS Server Migration Service (SMS)

Serviço **legado** de migração de máquinas virtuais (VMware, Hyper-V, Azure) para a AWS. Cria AMIs automaticamente.

**Na prova:** O MGN é o serviço recomendado atualmente. Se a prova mencionar SMS, saiba que é o serviço antigo para migração de VMs.

### AWS Database Migration Service (DMS)

Serviço para **migrar bancos de dados** para a AWS com tempo mínimo de inatividade. O banco de origem permanece operacional durante a migração.

**Pontos-chave para a prova:**

- Suporta migrações **homogêneas** (ex.: MySQL → MySQL) e **heterogêneas** (ex.: Oracle → Aurora)
- Para migrações heterogêneas, use o **AWS Schema Conversion Tool (SCT)** para converter o schema primeiro
- Suporta **replicação contínua** (CDC — Change Data Capture)
- Fontes: Oracle, SQL Server, MySQL, PostgreSQL, MongoDB, S3 e mais
- Destinos: RDS, Aurora, DynamoDB, Redshift, S3 e mais

**Na prova:** "migrar banco de dados para AWS" = DMS. "Converter schema de Oracle para Aurora" = SCT + DMS.

### AWS DataSync

Serviço de **transferência de dados** automatizada entre armazenamento on-premises e serviços de armazenamento AWS.

**Pontos-chave para a prova:**

- Transfere dados para **S3, EFS ou FSx**
- Até **10x mais rápido** que ferramentas de cópia tradicionais
- Validação de integridade automática
- Criptografia em trânsito
- Pode agendar transferências recorrentes

**Na prova:** "transferir grandes volumes de dados para S3/EFS" = DataSync.

---

## Outros serviços de migração (bom saber)

| Serviço | Descrição |
|---|---|
| **AWS Snow Family** | Dispositivos físicos para transferir petabytes de dados offline (Snowcone, Snowball, Snowmobile) |
| **AWS Migration Hub** | Painel centralizado para rastrear o progresso de migrações |
| **AWS Application Discovery Service** | Descobre e coleta informações sobre servidores on-premises para planejar migração |
| **AWS Transfer Family** | Transferência de arquivos via SFTP, FTPS, FTP para S3/EFS |

### AWS Snow Family (muito cobrado na prova)

Para transferências massivas de dados quando a rede não é viável:

| Dispositivo | Capacidade | Caso de uso |
|---|---|---|
| **Snowcone** | 8-14 TB | Ambientes remotos, edge computing |
| **Snowball Edge** | 80 TB (Storage) / 42 TB (Compute) | Migração de dados em escala, computação local |
| **Snowmobile** | 100 PB (caminhão!) | Migração de data centers inteiros |

**Na prova:** "transferir petabytes de dados, rede insuficiente" = Snowball/Snowmobile.

```mermaid
graph LR
    subgraph "Migração para AWS"
        subgraph "Servidores"
            SRV["🖥️ Servidores On-Prem"] -->|"Lift & Shift"| MGN["🔄 MGN"]
            MGN --> EC2["☁️ EC2"]
        end
        subgraph "Bancos de Dados"
            DB["🗄️ Oracle On-Prem"] -->|"Schema"| SCT["🔧 SCT"]
            SCT --> DMS["🔄 DMS"]
            DMS --> AUR["☁️ Aurora"]
        end
        subgraph "Dados"
            DAT["📁 Files On-Prem"] -->|"< 10TB, boa rede"| DSYNC["📤 DataSync"]
            DAT2["📦 50TB+"] -->|"Rede lenta"| SNOW["📦 Snowball Edge"]
            DSYNC --> S3["☁️ S3"]
            SNOW --> S3
        end
    end
```

---

## Estratégias de migração (6 Rs)

A AWS define 6 estratégias de migração — conhecidas como os **6 Rs**:

| Estratégia | Descrição | Exemplo |
|---|---|---|
| **Rehost** (lift-and-shift) | Mover como está, sem alterar | MGN para EC2 |
| **Replatform** (lift-tinker-shift) | Pequenas otimizações | Migrar banco para RDS |
| **Refactor** | Reescrever para nuvem nativa | Converter para Lambda/containers |
| **Repurchase** | Trocar por SaaS | Migrar CRM para Salesforce |
| **Retire** | Desligar o que não é mais necessário | Servidores sem uso |
| **Retain** | Manter on-premises por enquanto | Sistemas legados complexos |
| **Relocate** | Mover infraestrutura inteira para a nuvem | VMware Cloud on AWS |

> **Nota:** Algumas fontes citam **7 Rs** (incluindo Relocate). O CLF-C02 pode usar 6 ou 7 Rs — conheça todos.

**Na prova:** saber identificar qual estratégia se aplica a cada cenário.

```mermaid
graph LR
    subgraph "6 Rs da Migração"
        direction TB
        RH["🏗️ Rehost<br/>Lift & Shift<br/>Mover como está"]
        RP["🔧 Replatform<br/>Lift-Tinker-Shift<br/>Pequenas otimizações"]
        RF["♻️ Refactor<br/>Reescrever<br/>Cloud-native"]
        RPU["🛒 Repurchase<br/>Trocar por SaaS"]
        RT["🗑️ Retire<br/>Desligar"]
        RN["⏸️ Retain<br/>Manter on-prem"]
    end
    RH ---|"Mais rápido"| RP ---|"Mais esforço"| RF
```

---

## Resumo rápido para a prova

| Pergunta | Serviço |
|---|---|
| Migrar servidores (lift-and-shift) | AWS MGN |
| Migrar bancos de dados | AWS DMS |
| Converter schema entre engines diferentes | AWS SCT |
| Transferir dados para S3/EFS | AWS DataSync |
| Transferir petabytes offline | AWS Snow Family |
| Rastrear progresso de migrações | AWS Migration Hub |
| Migrar sem alterar código | Rehost (lift-and-shift) |
| Pequenas otimizações na migração | Replatform |
| Descobrir servidores on-premises para planejar | Application Discovery Service |
| Transferir arquivos via SFTP/FTPS para S3 | Transfer Family |
