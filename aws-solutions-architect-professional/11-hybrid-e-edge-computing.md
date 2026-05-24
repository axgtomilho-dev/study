# 11. Hybrid e Edge Computing

> **Base Practitioner:** `../aws-practitioner/03-computacao.md` (Outposts mencionado brevemente).
> Aqui: Outposts em profundidade, Wavelength, Local Zones, Snow Edge computing, VMware Cloud on AWS, hybrid patterns.

---

## Spectrum de Infraestrutura AWS

```mermaid
graph LR
    CLOUD["☁️ AWS Regions<br/>Full cloud"] 
    LZ["📍 Local Zones<br/>Extensão da Região<br/>perto do usuário"]
    WL["📶 Wavelength<br/>Na borda da rede 5G"]
    OP["🏠 Outposts<br/>Hardware AWS<br/>no seu data center"]
    SNOW["❄️ Snow Family<br/>Edge processing<br/>em qualquer lugar"]
    
    CLOUD --- LZ --- WL
    CLOUD --- OP
    CLOUD --- SNOW
```

---

## AWS Outposts

Hardware AWS **instalado no data center do cliente**, com mesma API, ferramentas e serviços.

### Dois formatos

| Formato | Descrição |
|---|---|
| **Outposts Rack** | Rack completo (42U), EC2/EBS/S3/RDS/ECS/EKS |
| **Outposts Server** | Servidor 1U/2U individual, menor footprint |

### Serviços disponíveis no Outpost

| Categoria | Serviços |
|---|---|
| **Compute** | EC2, ECS, EKS |
| **Storage** | EBS, S3 on Outposts |
| **Database** | RDS, ElastiCache |
| **Networking** | ALB, VPC |

```mermaid
graph TD
    subgraph "Data Center do Cliente"
        OP2["🏠 Outpost Rack"]
        EC2_OP["🖥️ EC2"]
        EBS_OP["💾 EBS"]
        S3_OP["📦 S3 on Outpost"]
        RDS_OP["🗄️ RDS"]
    end
    
    subgraph "AWS Region"
        REGION["☁️ Region (parent)"]
        S3_R["📦 S3"]
        IAM_R["🔐 IAM"]
        CW_R["📊 CloudWatch"]
    end
    
    OP2 <-->|"Service Link<br/>(conexão privada)"| REGION
    S3_OP -->|"Replicação"| S3_R
    EC2_OP -.->|"Managed by"| REGION
    
    NOTE4["Requer conexão de rede<br/>com a Região parent"]
    NOTE4 -.-> OP2
```

**Quando usar Outposts:**

- **Data residency** — dados não podem sair do local
- **Latência ultra-baixa** — processamento precisa estar perto da fonte
- **Migração gradual** — usar APIs AWS on-premises enquanto migra
- **Aplicações legacy** — precisam de infraestrutura local + serviços AWS

**Cenário SAP:**
> "Empresa precisa de EC2 e S3 no próprio data center por regulação de dados" → **Outposts**
> "Processamento de dados de fábrica com latência < 10ms" → **Outposts**

---

## AWS Local Zones

**Extensão de uma Região** em uma cidade sem Região AWS. Reduz latência para usuários locais.

| Aspecto | Region | Local Zone |
|---|---|---|
| Serviços | Todos | Subset (EC2, EBS, ALB, ECS, etc.) |
| Distância | Pode ser longe do usuário | Na cidade do usuário |
| Latência | Variável | Single-digit ms |
| Gerenciamento | N/A | Subnet na VPC da Região parent |

**Cenário SAP:**
> "App em São Paulo precisa de latência < 5ms para usuários no Rio" → **Local Zone no Rio (se disponível)**
> "Renderização de vídeo precisa de GPU EC2 perto dos estúdios em LA" → **Local Zone em Los Angeles**

---

## AWS Wavelength

AWS compute dentro da rede **5G** do carrier (Verizon, Vodafone, etc.).

```mermaid
graph LR
    PHONE["📱 Device 5G"] -->|"Ultra-low latency<br/>(single-digit ms)"| WL_ZONE["📶 Wavelength Zone<br/>EC2 na borda 5G"]
    WL_ZONE -->|"AWS backbone"| REGION2["☁️ AWS Region"]
```

**Quando usar:**
- Gaming mobile em tempo real
- AR/VR streaming
- Veículos autônomos (V2X)
- IoT industrial em tempo real

**Cenário SAP:**
> "App de gaming mobile que precisa de latência < 10ms via 5G" → **Wavelength**

---

## Snow Family — Edge Computing

Além de transferência de dados, Snow devices podem executar **compute na borda**.

### Snow Edge Computing

| Dispositivo | Compute | Caso de uso edge |
|---|---|---|
| **Snowcone** | 2 vCPUs, 4 GB RAM | IoT gateway, data collection |
| **Snowball Edge Compute** | 104 vCPUs, 416 GB RAM, GPU opcional | ML inference, analytics local |
| **Snowball Edge Storage** | 40 vCPUs, 80 GB RAM | Preprocessing antes de enviar |

**Serviços no Snow:**
- **EC2 instances** — rodar VMs localmente
- **Lambda** (via IoT Greengrass) — funções na borda
- **ECS** — containers no dispositivo
- **S3-compatible storage** — acesso S3 API localmente

```mermaid
graph TD
    subgraph "Ambiente Remoto (sem internet confiável)"
        SENSORS["📡 Sensores / Câmeras"]
        SNOW2["❄️ Snowball Edge"]
        ML_EDGE["🤖 ML Inference<br/>(SageMaker Neo)"]
        LAMBDA_EDGE["⚡ Lambda via<br/>Greengrass"]
    end
    
    SENSORS --> SNOW2
    SNOW2 --> ML_EDGE
    SNOW2 --> LAMBDA_EDGE
    
    SNOW2 -->|"Quando possível<br/>ou envio físico"| S3_CLOUD["☁️ S3<br/>Cloud"]
```

**Cenário SAP:**
> "Processar dados de câmeras em plataforma de petróleo sem internet" → **Snowball Edge Compute com ML inference**

---

## VMware Cloud on AWS

Rodar **VMware vSphere** em hardware dedicado na AWS.

| Aspecto | Descrição |
|---|---|
| **O que é** | VMware SDDC (software-defined data center) rodando em bare metal AWS |
| **Gerenciamento** | vCenter, vSAN, NSX — mesmas ferramentas VMware |
| **Networking** | Conecta ao VPC via ENI |
| **Quando usar** | Migrar VMs sem alterar nada (Relocate), DR para VMware, extend data center |

**Cenário SAP:**
> "Migrar 200 VMs VMware para AWS sem converter para AMI/EC2" → **VMware Cloud on AWS (Relocate)**
> "DR para ambiente VMware on-premises" → **VMware Cloud on AWS com SRM (Site Recovery Manager)**

---

## IoT Greengrass

Runtime que estende funcionalidades AWS para **edge devices**.

- Rodar Lambda functions localmente
- ML inference na borda
- Message broker local (MQTT)
- Sincronizar com AWS IoT Core quando conectado

**Cenário SAP:**
> "Dispositivos IoT precisam processar dados localmente quando offline" → **IoT Greengrass**

---

## Comparação: Onde executar compute?

| Opção | Latência | Conectividade | Serviços | Quando usar |
|---|---|---|---|---|
| **Region** | 10-100+ ms | Internet/DX | Todos | Maioria dos workloads |
| **Local Zone** | < 10 ms | VPC extension | Subset | Latência para cidade específica |
| **Wavelength** | < 10 ms (5G) | Rede 5G carrier | EC2, EBS | Apps mobile 5G |
| **Outposts** | < 1 ms (local) | Service Link | Subset grande | Data residency, ultra-low latency |
| **Snow Edge** | Local | Offline/batch | EC2, Lambda, ECS | Sem internet, ambientes remotos |
| **VMware Cloud** | Same as Region | ENI ao VPC | VMware stack | Migrar VMware sem alterar |

---

## Cenários clássicos SAP — Hybrid & Edge

| Cenário | Solução |
|---|---|
| AWS no próprio data center (regulação) | Outposts |
| Latência < 5ms para cidade específica | Local Zone |
| App 5G com latência < 10ms | Wavelength |
| Compute em plataforma offshore sem internet | Snowball Edge Compute |
| Migrar VMs VMware sem converter | VMware Cloud on AWS |
| Lambda em device IoT offline | IoT Greengrass |
| ML inference em fábrica remota | Snowball Edge + SageMaker Neo |
| S3 armazenamento local no data center | S3 on Outposts |
