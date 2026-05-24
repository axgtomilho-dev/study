# 02. Redes Empresariais

> **Base SAA:** `../aws-solutions-architect/02-vpc-avancado.md` — VPC Peering, Endpoints, PrivateLink, NAT.
> Aqui: Transit Gateway avançado, DNS híbrido, multi-VPC design, Direct Connect avançado, network segmentation at scale.

---

## Transit Gateway — Avançado

### Arquitetura Hub-and-Spoke

```mermaid
graph TD
    subgraph "Região us-east-1"
        TGW["🔀 Transit Gateway<br/>(Hub Central)"]
        
        VPC_SHARED["🔗 VPC Shared Services<br/>AD, DNS, CI/CD"]
        VPC_PROD1["☁️ VPC Prod App1"]
        VPC_PROD2["☁️ VPC Prod App2"]
        VPC_DEV["🧪 VPC Dev"]
        VPC_SEC["🔒 VPC Security<br/>Inspection"]
        
        VPC_SHARED --- TGW
        VPC_PROD1 --- TGW
        VPC_PROD2 --- TGW
        VPC_DEV --- TGW
        VPC_SEC --- TGW
    end
    
    ONPREM["🏢 On-Premises"] -->|"Direct Connect<br/>ou VPN"| TGW
    
    subgraph "Região eu-west-1"
        TGW2["🔀 Transit Gateway"]
        VPC_DR["☁️ VPC DR"]
        VPC_DR --- TGW2
    end
    
    TGW <-->|"Peering inter-region"| TGW2
```

### Route Tables no Transit Gateway

Permitem **segmentação de rede** — controlar quem fala com quem.

```mermaid
graph LR
    subgraph "TGW Route Tables"
        RT_PROD["📋 RT Prod<br/>Prod ↔ Shared ✅<br/>Prod ↔ Dev ❌"]
        RT_DEV["📋 RT Dev<br/>Dev ↔ Shared ✅<br/>Dev ↔ Prod ❌"]
        RT_SHARED["📋 RT Shared<br/>Shared ↔ Todos ✅"]
    end
    
    VPC_P["VPC Prod"] -.->|"Associação"| RT_PROD
    VPC_D["VPC Dev"] -.->|"Associação"| RT_DEV
    VPC_S["VPC Shared"] -.->|"Associação"| RT_SHARED
```

**Cenário SAP:**
> "Prod não pode se comunicar com Dev, mas ambos acessam Shared Services" → **TGW com route tables separadas**

### Transit Gateway + Network Firewall (Inspection VPC)

Todo tráfego entre VPCs ou para internet passa por uma **VPC de inspeção**.

```mermaid
graph TD
    VPC1["VPC App 1"] --> TGW3["🔀 TGW"]
    VPC2["VPC App 2"] --> TGW3
    TGW3 --> INSPECT["🔥 Inspection VPC<br/>AWS Network Firewall"]
    INSPECT --> TGW3
    INSPECT --> IGW2["🌐 Internet Gateway"]
    ONPREM2["🏢 On-Prem"] --> TGW3
```

**Cenário SAP:**
> "Inspecionar todo tráfego entre VPCs e para internet centralmente" → **TGW + Inspection VPC com Network Firewall**

---

## Direct Connect — Enterprise

### Resiliência de Direct Connect

| Nível | Configuração | SLA |
|---|---|---|
| **Desenvolvimento** | 1 conexão em 1 location | Sem SLA |
| **Crítico** | 2 conexões em 1 location | Maior disponibilidade |
| **Produção** | 2+ conexões em 2+ locations | ~99.99% |
| **Máxima** | 2 conexões em 2 locations + VPN backup | ~99.99%+ |

```mermaid
graph LR
    subgraph "Máxima Resiliência"
        DC["🏢 Data Center"]
        DC -->|"Conexão 1"| LOC1["📡 DX Location A"]
        DC -->|"Conexão 2"| LOC1
        DC -->|"Conexão 3"| LOC2["📡 DX Location B"]
        DC -->|"Conexão 4"| LOC2
        DC -->|"VPN Backup<br/>(via internet)"| VPN3["🔐 VPN"]
        
        LOC1 --> AWS3["☁️ AWS"]
        LOC2 --> AWS3
        VPN3 --> AWS3
    end
```

### Direct Connect Gateway

Conecta Direct Connect a **múltiplas VPCs em diferentes Regiões** através de um único gateway.

```mermaid
graph LR
    DC2["🏢 Data Center"] --> DX["📡 Direct Connect"]
    DX --> DXGW["🔀 DX Gateway"]
    DXGW --> VPC_US["VPC us-east-1"]
    DXGW --> VPC_EU["VPC eu-west-1"]
    DXGW --> VPC_AP["VPC ap-southeast-1"]
```

### VIFs (Virtual Interfaces)

| Tipo | Conecta a | Quando usar |
|---|---|---|
| **Private VIF** | VPC (via VGW ou DX Gateway) | Acesso privado a recursos AWS |
| **Public VIF** | Serviços AWS públicos (S3, DynamoDB) | Acesso a endpoints públicos sem internet |
| **Transit VIF** | Transit Gateway | Conectar DX a múltiplas VPCs via TGW |

**Cenário SAP:**
> "Direct Connect para 20 VPCs em 5 Regiões" → **DX → DX Gateway → Transit Gateway (Transit VIF)**

---

## DNS Híbrido

### Route 53 Resolver

Permite resolução DNS **bidirecional** entre on-premises e AWS.

```mermaid
graph LR
    subgraph "On-Premises"
        DNS_OP["🖥️ DNS Server<br/>corp.local"]
    end
    
    subgraph "AWS VPC"
        R53R["🌐 Route 53 Resolver"]
        IN_EP["📥 Inbound Endpoint<br/>(on-prem → AWS)"]
        OUT_EP["📤 Outbound Endpoint<br/>(AWS → on-prem)"]
    end
    
    DNS_OP -->|"Resolver app.aws.internal"| IN_EP
    OUT_EP -->|"Resolver server.corp.local"| DNS_OP
    
    EC2_3["🖥️ EC2"] -->|"server.corp.local?"| OUT_EP
    SRV["🖥️ Server On-Prem"] -->|"app.aws.internal?"| IN_EP
```

### Resolver Rules

- **Forward Rules** — encaminhar queries de domínios específicos para DNS targets (on-prem, outra VPC)
- **System Rules** — override das regras de encaminhamento
- **Podem ser compartilhadas** via RAM para múltiplas contas/VPCs

**Cenário SAP:**
> "EC2 precisa resolver nomes do Active Directory on-premises" → **Route 53 Resolver Outbound Endpoint + Forward Rule**
> "Servidores on-premises precisam resolver nomes de serviços na AWS" → **Route 53 Resolver Inbound Endpoint**

---

## Multi-VPC Design Patterns

### Shared VPC (VPC Sharing via RAM)

Uma conta cria a VPC e compartilha **subnets específicas** com outras contas via RAM.

```mermaid
graph TD
    subgraph "Conta Network (owner)"
        VPC_SHARED2["🌐 VPC Compartilhada"]
        SUB_A["Subnet App"]
        SUB_B["Subnet DB"]
        SUB_C["Subnet Web"]
    end
    
    subgraph "Conta App Team A"
        EC2_A["🖥️ EC2"] -.->|"Usa subnet"| SUB_A
    end
    
    subgraph "Conta App Team B"
        EC2_B["🖥️ EC2"] -.->|"Usa subnet"| SUB_B
    end
    
    RAM2["🔗 RAM<br/>Compartilha subnets"]
    VPC_SHARED2 -.-> RAM2
    RAM2 -.-> EC2_A
    RAM2 -.-> EC2_B
```

**Vantagens:** menos VPCs para gerenciar, menos custos de VPC Peering/TGW, subnets compartilhadas.

### Quando usar cada pattern

| Pattern | Quando usar | Trade-off |
|---|---|---|
| **VPC por conta + TGW** | Isolamento forte, muitas equipes | Mais custo de rede, mais complexidade |
| **Shared VPC (RAM)** | Equipes que precisam compartilhar rede | Menos isolamento de rede |
| **VPC Peering** | Poucas VPCs (< 5), baixa latência | Não escala, não é transitivo |
| **PrivateLink** | Exposição seletiva de serviços | Por serviço, não rede inteira |

---

## IP Address Management (IPAM)

### VPC IPAM

Serviço para **planejar, rastrear e monitorar** endereços IP em toda a organização.

- **Pools** — blocos CIDR organizados hierarquicamente
- **Scopes** — público e privado
- Previne **sobreposição de CIDR** entre VPCs
- Integra com Organizations para gestão centralizada
- Pode ser delegado para conta de infraestrutura

**Cenário SAP:**
> "Gerenciar CIDRs de 200 VPCs em 50 contas sem sobreposição" → **VPC IPAM**

---

## Cenários clássicos SAP — Redes

| Cenário | Solução |
|---|---|
| Conectar 50+ VPCs com segmentação | TGW + route tables por segmento |
| Inspecionar todo tráfego inter-VPC | TGW + Inspection VPC + Network Firewall |
| DX para múltiplas Regiões | DX → DX Gateway |
| DX para múltiplas VPCs via TGW | Transit VIF → DX Gateway → TGW |
| Resiliência máxima DX | 2+ conexões em 2+ locations + VPN backup |
| DNS híbrido on-prem ↔ AWS | Route 53 Resolver (Inbound + Outbound) |
| Compartilhar subnets entre contas | VPC Sharing via RAM |
| Gerenciar IPs de centenas de VPCs | VPC IPAM |
| Tráfego inter-region privado | TGW Peering inter-region |
