# 02. VPC Avançado

> **Base no Practitioner:** `../aws-practitioner/05-rede.md`
> Aqui: VPC Peering, Endpoints, PrivateLink, arquiteturas de rede multi-VPC e cenários avançados.

---

## VPC Peering

Conexão de rede **privada** entre duas VPCs usando a infraestrutura AWS (sem passar pela internet).

**Regras importantes:**

- Funciona entre VPCs na mesma conta ou contas diferentes, mesma Região ou cross-region
- **Não é transitivo** — se A↔B e B↔C, A **não** alcança C (precisa de peering A↔C direto)
- Os CIDR blocks **não podem se sobrepor**
- Precisa atualizar as **Route Tables** em ambas as VPCs
- Security Groups da outra VPC podem ser referenciados (mesma Região)

```mermaid
graph TB
    subgraph "VPC Peering (não transitivo)"
        VPCA["VPC A"] <-->|"Peering"| VPCB["VPC B"]
        VPCB <-->|"Peering"| VPCC["VPC C"]
        VPCA x--x|"❌ A não alcança C<br/>Precisa de peering direto"| VPCC
    end

    subgraph "Transit Gateway (hub central)"
        TGW["🔀 Transit Gateway"]
        V1["VPC 1"] --- TGW
        V2["VPC 2"] --- TGW
        V3["VPC 3"] --- TGW
        V4["VPC N..."] --- TGW
        ON["🏢 On-Prem"] --- TGW
    end
```

**Cenário SAA:**
> "Conectar 2 VPCs de forma privada" → **VPC Peering**
> "Conectar 10+ VPCs entre si" → **Transit Gateway** (peering não escala bem — N×(N-1)/2 conexões)

---

## VPC Endpoints

Permitem conectar a VPC a serviços AWS **sem sair da rede AWS** (sem Internet Gateway, NAT ou VPN).

### Interface Endpoint (AWS PrivateLink)

- Cria uma **ENI com IP privado** na sua subnet
- Suportado pela maioria dos serviços AWS e por serviços de terceiros
- Cobrado por hora + dados processados
- Usa **Security Groups** para controle de acesso
- Funciona cross-VPC e cross-account

### Gateway Endpoint

- Entrada na **Route Table** que direciona tráfego ao serviço
- Suporta **apenas S3 e DynamoDB**
- **Gratuito**
- Não usa ENI, não precisa de Security Group
- Configurado por AZ na Route Table

**Decisão de prova:**

| Aspecto | Interface Endpoint | Gateway Endpoint |
|---|---|---|
| Serviços | Quase todos | Apenas S3 e DynamoDB |
| Custo | Pago | Gratuito |
| Mecanismo | ENI na subnet | Entrada na Route Table |
| On-premises acesso | Sim (via VPN/DX) | Não |
| Cross-Region | Não | Não |

```mermaid
graph TB
    subgraph "VPC - Subnet Privada"
        EC2["🖥️ EC2"]
    end

    subgraph "Gateway Endpoint (grátis)"
        GW["🚪 Gateway Endpoint"]
        EC2 -->|"Route Table"| GW
        GW --> S3["📦 S3"]
        GW --> DDB["⚡ DynamoDB"]
    end

    subgraph "Interface Endpoint (ENI)"
        IE["🔌 Interface Endpoint<br/>(ENI com IP privado)"]
        EC2 -->|"DNS privado"| IE
        IE --> SQS["📬 SQS"]
        IE --> KMS2["🔑 KMS"]
        IE --> CW["📊 CloudWatch"]
    end

    NAT["❌ NAT Gateway<br/>Não precisa!"]

    style NAT fill:#ffcdd2
    style GW fill:#c8e6c9
```

**Cenário SAA:**
> "EC2 em subnet privada precisa acessar S3 sem NAT Gateway" → **Gateway Endpoint para S3** (gratuito)
> "Acessar serviço SQS de forma privada" → **Interface Endpoint**
> "Serviço on-premises precisa acessar S3 pela Direct Connect" → **Interface Endpoint para S3** (Gateway Endpoint não funciona via DX)

---

## AWS PrivateLink (Endpoint Services)

Expõe **seu serviço** para outras VPCs/contas de forma privada, sem VPC Peering, Internet Gateway ou NAT.

**Arquitetura:**

```
VPC do Consumidor                    VPC do Provedor
┌─────────────────┐                 ┌──────────────────┐
│  ENI (Interface  │ ──PrivateLink──▶│  Network Load    │
│  Endpoint)       │                 │  Balancer (NLB)  │
└─────────────────┘                 └──────────────────┘
```

- O provedor expõe o serviço atrás de um **NLB**
- O consumidor cria um **Interface Endpoint** para acessar
- Tráfego **nunca sai da rede AWS**

**Cenário SAA:**
> "Expor meu serviço para centenas de clientes sem peering" → **PrivateLink**
> "SaaS que precisa ser acessado de forma privada por clientes AWS" → **PrivateLink**

---

## Bastion Host (Jump Box)

Instância EC2 em **subnet pública** que serve como ponto de entrada para acessar instâncias em **subnets privadas**.

**Configuração de segurança:**

- Security Group do Bastion: permite SSH (porta 22) apenas de IPs do admin
- Security Group das instâncias privadas: permite SSH apenas do Security Group do Bastion

**Alternativa moderna:** **Systems Manager Session Manager** — acesso sem abrir porta 22, sem Bastion Host, sem chaves SSH. Logs de sessão no CloudTrail.

**Cenário SAA:**
> "Acessar instâncias em subnet privada de forma segura" → **SSM Session Manager** (preferível) ou Bastion Host
> "Sem abrir portas de entrada" → **SSM Session Manager** obrigatoriamente

---

## NAT — Comparação Detalhada

| Aspecto | NAT Gateway | NAT Instance |
|---|---|---|
| Gerenciamento | AWS gerenciado | Você gerencia (EC2) |
| Disponibilidade | Alta (dentro da AZ) | Você configura |
| Bandwidth | Até 100 Gbps | Depende do tipo EC2 |
| Security Groups | Não suporta | Suporta |
| Pode ser Bastion? | Não | Sim |
| Custo | Maior | Menor (pode ser t2.micro) |

**Multi-AZ resilience:** Crie **um NAT Gateway por AZ** para tolerância a falhas. Se a AZ do NAT cair, as subnets privadas naquela AZ perdem internet, mas as outras AZs continuam funcionando.

---

## CIDR e Design de VPC

**Planejamento de CIDR é crucial no SAA.**

Regras:
- CIDR mínimo: `/28` (16 IPs), máximo: `/16` (65.536 IPs)
- AWS reserva **5 IPs** por subnet (primeiro 4 + último)
- Exemplo: subnet `10.0.1.0/24` → 256 IPs - 5 reservados = **251 IPs disponíveis**
- Pode adicionar CIDRs secundários à VPC (até 5)
- CIDRs de VPCs em peering **não podem se sobrepor**

**Cenário SAA:**
> "VPC sem IPs suficientes" → adicionar CIDR secundário
> "Planejar VPC para peering futuro" → garantir CIDRs não sobrepostos

---

## IPv6 na VPC

- Todos os endereços IPv6 são **públicos** (não existe IPv6 privado na AWS)
- **Dual-stack** — instâncias podem ter IPv4 + IPv6 simultaneamente
- **Egress-Only Internet Gateway** — equivalente ao NAT Gateway para IPv6 (saída sem entrada)

---

## Network Firewall

Firewall gerenciado de rede que protege toda a VPC.

- Inspeção de tráfego na camada 3-7
- Filtragem por IP, porta, protocolo, domínio e regras Suricata
- Deploy na borda da VPC (antes do Internet Gateway ou Transit Gateway)

**Diferença WAF vs Network Firewall:**

| Aspecto | WAF | Network Firewall |
|---|---|---|
| Camada | 7 (HTTP/HTTPS) | 3-7 (rede completa) |
| Protege | CloudFront, ALB, API GW | Toda a VPC |
| Foco | SQL injection, XSS, bots | Tráfego de rede geral |

---

## Cenários clássicos SAA — VPC

| Cenário | Solução |
|---|---|
| Conectar 2 VPCs privativamente | VPC Peering |
| Conectar 10+ VPCs | Transit Gateway |
| EC2 privada acessar S3 sem NAT | Gateway Endpoint (gratuito) |
| Acessar SQS/SNS sem internet | Interface Endpoint |
| Expor serviço para outras contas privativamente | PrivateLink (NLB + Endpoint) |
| Acessar instância privada sem SSH | SSM Session Manager |
| Resiliência de NAT multi-AZ | 1 NAT Gateway por AZ |
| Acessar S3 do on-premises via Direct Connect | Interface Endpoint (não Gateway) |
| Firewall de rede na VPC inteira | AWS Network Firewall |
