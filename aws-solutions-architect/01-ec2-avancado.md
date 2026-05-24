# 01. EC2 Avançado

> **Base no Practitioner:** `../aws-practitioner/03-computacao.md`
> Aqui: configurações avançadas, placement groups, networking EC2 e cenários de arquitetura.

---

## Placement Groups (Grupos de Posicionamento)

Controlam **como** as instâncias são posicionadas no hardware físico da AWS.

### Cluster

- Todas as instâncias na **mesma AZ, mesmo rack**
- Latência de rede ultra-baixa (10 Gbps entre instâncias)
- Se o rack falhar, **todas as instâncias falham**
- **Quando usar:** HPC, big data jobs que precisam de comunicação rápida entre nós

### Spread (Espalhado)

- Cada instância em **hardware físico diferente**
- Máximo de **7 instâncias por AZ** por grupo
- Minimiza falha correlacionada
- **Quando usar:** aplicações críticas que precisam de isolamento de falha (ex.: cluster de banco)

### Partition

- Instâncias divididas em **partições** (cada partição em rack diferente)
- Até **7 partições por AZ**, sem limite de instâncias por partição
- **Quando usar:** grandes workloads distribuídos (Hadoop, Cassandra, Kafka) que precisam de consciência de falha por partição

```mermaid
graph TB
    subgraph "Cluster"
        direction LR
        C1["🖥️"] --- C2["🖥️"] --- C3["🖥️"]
        C4["Mesmo rack, mesma AZ<br/>Latência ultra-baixa"]
    end

    subgraph "Spread"
        direction LR
        S1["🖥️<br/>Rack 1"] ~~~ S2["🖥️<br/>Rack 2"] ~~~ S3["🖥️<br/>Rack 3"]
        S4["Racks diferentes<br/>Max 7 por AZ"]
    end

    subgraph "Partition"
        direction LR
        subgraph "P1 [Rack A]"
            PA1["🖥️"]
            PA2["🖥️"]
        end
        subgraph "P2 [Rack B]"
            PB1["🖥️"]
            PB2["🖥️"]
        end
        P3["Partições em racks distintos<br/>Hadoop, Kafka, Cassandra"]
    end
```

**Cenário SAA:**
> "Aplicação HPC que precisa de menor latência possível entre instâncias" → **Cluster Placement Group**
> "Aplicação crítica com instâncias que não podem falhar juntas" → **Spread Placement Group**

---

## Elastic Network Interface (ENI)

Componente lógico de rede que representa uma **placa de rede virtual**.

- Cada instância tem uma ENI primária (eth0) — não pode ser removida
- Pode anexar ENIs adicionais (eth1, eth2...) para múltiplos IPs
- ENIs podem ser movidas entre instâncias **na mesma AZ**
- Cada ENI pode ter: IP privado, IP público, Elastic IP, Security Groups, MAC address

**Cenário SAA:**
> "Preciso de failover rápido de rede entre instâncias" → mover ENI secundária com Elastic IP para outra instância

---

## Elastic IP (EIP)

Endereço IPv4 **estático** que você aloca e associa a uma instância ou ENI.

- Limite padrão: **5 EIPs por Região** (pode solicitar aumento)
- Se associado a uma instância rodando → **gratuito**
- Se alocado mas **não associado** → **cobrado** (para evitar desperdício de IPs)
- Persiste entre stop/start da instância (diferente do IP público normal)

**Cenário SAA:**
> "Preciso de IP fixo que sobreviva ao restart da instância" → **Elastic IP**
> Alternativa melhor para alta disponibilidade → **Load Balancer** (evitar EIP quando possível)

---

## AMI (Amazon Machine Image)

Imagem pré-configurada que contém SO, aplicações e configurações para lançar instâncias.

**Tipos:**

| Tipo | Descrição |
|---|---|
| **AWS Managed** | Fornecidas pela AWS (Amazon Linux, Ubuntu, Windows) |
| **Marketplace** | Imagens de terceiros (com ou sem custo de licença) |
| **Custom** | Criadas por você a partir de instâncias configuradas |

**Processo de criação de AMI customizada:**

1. Lançar instância e configurar (instalar software, patches)
2. Criar AMI a partir da instância (cria snapshots dos volumes EBS)
3. Lançar novas instâncias a partir da AMI

**Pontos importantes:**

- AMIs são **regionais** — para usar em outra Região, copie a AMI
- AMIs podem ser **compartilhadas** com outras contas
- **Golden AMI** — AMI padronizada com toda a configuração da empresa (pattern comum na prova)

```mermaid
graph LR
    subgraph "Golden AMI Pattern"
        BASE["📀 AMI Base<br/>Amazon Linux"] -->|"Instalar software<br/>Configurar"| EC2["🖥️ EC2 Customizada"]
        EC2 -->|"Criar AMI"| GOLD["🌟 Golden AMI<br/>Pronta para produção"]
        GOLD -->|"Launch rápido"| ASG["📊 Auto Scaling Group<br/>Boot em segundos"]
        GOLD -->|"Copiar para outra Região"| GOLD2["🌟 Golden AMI<br/>us-west-2"]
    end
```

**Cenário SAA:**
> "Reduzir tempo de boot de instâncias Auto Scaling" → usar **Golden AMI** pré-configurada em vez de User Data

---

## Instance Store (Armazenamento de Instância)

Disco **fisicamente anexado** ao host onde a instância roda. Armazenamento **efêmero**.

**Características:**

- Performance I/O altíssima (centenas de milhares de IOPS)
- **Dados perdidos** ao: stop, terminate, ou falha de hardware
- Não pode ser desanexado ou movido
- Ideal para: cache, buffers, dados temporários, scratch data

**Cenário SAA:**
> "Preciso do maior IOPS possível e os dados são temporários" → **Instance Store**
> "Preciso de dados persistentes" → **EBS**

---

## EC2 Instance Metadata (IMDS)

Permite que a instância obtenha informações sobre si mesma em runtime.

- **URL:** `http://169.254.169.254/latest/meta-data/`
- Retorna: instance ID, tipo, AZ, Security Groups, IAM Role credentials, IP
- **IMDSv2** (recomendado) — requer token de sessão (mais seguro contra SSRF)
- **User Data** — acessível em `http://169.254.169.254/latest/user-data/`

**Cenário SAA:**
> "Aplicação na EC2 precisa saber em qual AZ está rodando" → **Instance Metadata**
> "Proteger metadata contra ataques SSRF" → **IMDSv2**

---

## EC2 Hibernate

Para a instância preservando o **estado da RAM** no volume EBS root.

- A instância retoma exatamente de onde parou (processos em memória preservados)
- O volume root EBS deve ser **criptografado**
- RAM máxima: 150 GB
- Período máximo de hibernate: **60 dias**

**Cenário SAA:**
> "Instância precisa ser retomada rapidamente sem perder estado em memória" → **EC2 Hibernate**

---

## Nitro System e Nitro Enclaves

### Nitro System
Plataforma de virtualização de nova geração da AWS. Instâncias Nitro oferecem:
- Melhor performance de rede e EBS
- Suporte a tipos de instância mais novos (C5, M5, R5 e acima)

### Nitro Enclaves
Ambientes de computação isolados dentro de EC2 para processar **dados altamente sensíveis** (PII, dados financeiros, saúde).
- Sem acesso à rede, sem armazenamento persistente
- Apenas comunicação via vsock com a instância pai
- Usa attestation criptográfica

**Cenário SAA:**
> "Processar dados de cartão de crédito com isolamento máximo" → **Nitro Enclaves**

---

## Cenários clássicos SAA — EC2

| Cenário | Solução |
|---|---|
| Menor latência entre instâncias (HPC) | Cluster Placement Group |
| Instâncias não podem falhar juntas | Spread Placement Group |
| IP fixo que sobrevive restart | Elastic IP |
| Tempo de boot rápido no Auto Scaling | Golden AMI |
| Maior IOPS possível, dados temporários | Instance Store |
| Persistir estado em memória entre stops | EC2 Hibernate |
| Failover de rede entre instâncias | Mover ENI/EIP |
| Reduzir custo com carga tolerante a interrupção | Spot Instances + diversificação de tipos |
