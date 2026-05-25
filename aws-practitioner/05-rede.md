# 5. Rede

## Balanceamento de Carga

### Elastic Load Balancing (ELB)

Distribui automaticamente o tráfego de entrada entre múltiplos destinos (EC2, containers, IPs). Garante **alta disponibilidade** e **tolerância a falhas**.

**Características gerais:**

- Integra-se com Auto Scaling
- Faz health checks nos destinos
- Pode operar em múltiplas AZs
- Gerenciado pela AWS (não precisa provisionar servidores)

### Application Load Balancer (ALB)

Opera na **camada 7** (HTTP/HTTPS).

- Roteamento baseado em: path (`/api`, `/images`), host, headers, query strings
- Ideal para: aplicações web, microsserviços, containers
- Suporta WebSockets e HTTP/2

**Na prova:** roteamento inteligente por URL/path = ALB.

### Network Load Balancer (NLB)

Opera na **camada 4** (TCP/UDP).

- Altíssima performance — milhões de requisições por segundo
- Latência ultra-baixa
- IP estático por AZ
- Ideal para: aplicações que precisam de performance extrema, jogos, IoT

**Na prova:** alta performance + TCP/UDP + IP estático = NLB.

### Gateway Load Balancer (GWLB)

Opera na **camada 3** (rede). Usado para direcionar tráfego a **appliances de segurança** (firewalls, IDS/IPS) de terceiros.

**Na prova:** raramente cobrado no Cloud Practitioner.

---

## Rede Privada (VPC)

### Amazon VPC (Virtual Private Cloud)

Rede virtual **isolada** dentro da AWS onde você lança seus recursos. É o fundamento de rede de quase tudo na AWS.

**Conceitos fundamentais:**

- Cada VPC tem um range de IP (CIDR block), ex.: `10.0.0.0/16`
- Uma VPC existe dentro de uma **Região** e pode abranger múltiplas **AZs**
- A AWS cria uma **VPC padrão** em cada Região automaticamente

### Subnets Públicas

- Têm rota para o **Internet Gateway**
- Recursos nelas podem receber IP público e acessar/receber tráfego da internet
- Usadas para: load balancers, bastion hosts, servidores web

### Subnets Privadas

- **Sem rota direta** para a internet
- Recursos nelas só são acessíveis internamente
- Usadas para: bancos de dados, servidores de aplicação
- Podem acessar a internet **de saída** via NAT Gateway

### Internet Gateway

Componente que permite a comunicação entre a VPC e a **internet**. Anexado à VPC.

- Sem Internet Gateway, nenhum recurso na VPC pode acessar a internet
- Altamente disponível e escalável

### NAT Gateway

Permite que recursos em **subnets privadas** acessem a internet (para updates, downloads), mas **impede que a internet inicie conexões** com eles.

- Fica em uma subnet pública
- Gerenciado pela AWS
- Cobrado por hora e por GB de dados processados

**Na prova:** "instância em subnet privada precisa baixar updates" = NAT Gateway.

### Route Tables (Tabelas de Rotas)

Definem para onde o tráfego de rede é direcionado. Cada subnet é associada a uma route table.

- Subnet pública: rota `0.0.0.0/0` → Internet Gateway
- Subnet privada: rota `0.0.0.0/0` → NAT Gateway (ou sem rota para internet)

### Security Groups

**Firewall virtual** no nível da **instância** (ENI).

- **Stateful** — se o tráfego de entrada é permitido, o retorno é automático
- Regras de **Allow** apenas (não existe regra Deny)
- Padrão: todo tráfego de entrada **bloqueado**, todo tráfego de saída **permitido**

### Network ACLs (ACLs de Sub-rede)

**Firewall** no nível da **subnet**.

- **Stateless** — precisa de regra explícita para entrada E saída
- Suporta regras de **Allow e Deny**
- Processadas em **ordem numérica** (a primeira que bate é aplicada)
- A ACL padrão permite todo tráfego

**Na prova — diferença importante:**

| Aspecto | Security Group | Network ACL |
|---|---|---|
| Nível | Instância | Subnet |
| Estado | Stateful | Stateless |
| Regras | Apenas Allow | Allow e Deny |
| Avaliação | Todas as regras | Ordem numérica |

### AWS Direct Connect

Conexão de rede **dedicada e privada** entre o data center do cliente e a AWS. Não passa pela internet.

- Latência consistente e alta largura de banda
- Ideal para: transferência de grandes volumes de dados, ambientes híbridos
- Leva semanas/meses para ser estabelecida

**Na prova:** "conexão privada dedicada, sem internet" = Direct Connect.

### AWS VPN (Site-to-Site VPN)

Conexão criptografada entre o data center do cliente e a AWS **pela internet**.

- Mais rápida de configurar que Direct Connect
- Menor custo que Direct Connect
- Tráfego criptografado via IPsec

**Na prova:** Direct Connect = dedicado, privado, sem internet. VPN = criptografado, pela internet, setup rápido.

### AWS Transit Gateway

Hub central que conecta **múltiplas VPCs e redes on-premises** em uma única topologia.

- Simplifica redes complexas (ao invés de N conexões ponto-a-ponto)
- Suporta milhares de VPCs

**Na prova:** "conectar muitas VPCs entre si" = Transit Gateway.

### VPC Endpoints

Permitem acessar serviços AWS **sem sair da rede privada** (sem passar pela internet).

| Tipo | Descrição | Exemplo |
|---|---|---|
| **Gateway Endpoint** | Gratuito. Funciona apenas para **S3 e DynamoDB** | EC2 em subnet privada acessa S3 sem NAT |
| **Interface Endpoint** | Usa PrivateLink. Funciona para a maioria dos serviços AWS | Acesso a SQS, KMS, CloudWatch via rede privada |

**Na prova:** "acessar S3 de uma subnet privada sem internet" = VPC Gateway Endpoint. "Acessar serviços AWS de forma privada" = VPC Endpoints.

### AWS PrivateLink

Permite expor um serviço **de forma privada** para outras VPCs ou contas AWS, sem precisar de VPC Peering, VPN ou tráfego pela internet.

**Na prova:** "expor serviço para outra VPC de forma privada" = PrivateLink.

```mermaid
graph TB
    subgraph "VPC 10.0.0.0/16"
        IGW["🌐 Internet Gateway"]

        subgraph "AZ-1"
            subgraph "Subnet Pública 10.0.1.0/24"
                ALB["⚖️ ALB"]
                NAT["🔀 NAT Gateway"]
            end
            subgraph "Subnet Privada 10.0.2.0/24"
                EC2A["🖥️ EC2 App"]
                RDSA["🗄️ RDS Primary"]
            end
        end

        subgraph "AZ-2"
            subgraph "Subnet Pública 10.0.3.0/24"
                ALB2["⚖️ ALB"]
            end
            subgraph "Subnet Privada 10.0.4.0/24"
                EC2B["🖥️ EC2 App"]
                RDSB["🗄️ RDS Standby"]
            end
        end
    end

    Internet["🌐 Internet"] --> IGW --> ALB
    IGW --> ALB2
    ALB --> EC2A
    ALB2 --> EC2B
    EC2A --> RDSA
    RDSA <-->|"Multi-AZ Sync"| RDSB
    EC2A -->|"Updates via NAT"| NAT --> IGW

    OnPrem["🏢 On-Premises"] -->|"Direct Connect<br/>(dedicado)"| EC2A
    OnPrem -->|"VPN<br/>(criptografado)"| EC2B
```

### AWS Global Accelerator

Melhora a **performance e disponibilidade** de aplicações globais usando a rede backbone da AWS. Direciona o tráfego do usuário para o endpoint mais próximo e saudável.

- Fornece IPs estáticos anycast
- Diferente do CloudFront: Global Accelerator otimiza a **rede**, CloudFront faz **cache de conteúdo**

---

## DNS e CDN

### Amazon Route 53

Serviço de **DNS** (Domain Name System) altamente disponível e escalável.

**Funcionalidades:**

- Registro de domínios
- Resolução DNS (traduzir nomes em IPs)
- Health checks e roteamento baseado em saúde

**Políticas de roteamento (cobradas na prova):**

| Política | Descrição |
|---|---|
| **Simple** | Um registro, um destino |
| **Weighted** | Distribui % do tráfego entre destinos |
| **Latency** | Direciona para a Região com menor latência |
| **Failover** | Redireciona para backup se o primário falhar |
| **Geolocation** | Baseado na localização do usuário |

### Amazon CloudFront

Serviço de **CDN** (Content Delivery Network) que distribui conteúdo globalmente com baixa latência.

- Usa **Edge Locations** para cachear conteúdo perto dos usuários
- Integra-se com S3, EC2, ALB e origens customizadas
- Suporta HTTPS com certificados ACM gratuitos
- Proteção contra DDoS com Shield Standard (incluso)

**Na prova:** "entregar conteúdo com baixa latência globalmente" ou "CDN" = CloudFront.

```mermaid
graph LR
    User["👤 Usuário<br/>Brasil"] -->|"DNS"| R53["🌐 Route 53"]
    R53 --> CF["☁️ CloudFront<br/>Edge Location SP"]
    CF -->|"Cache HIT"| User
    CF -->|"Cache MISS"| S3["📦 S3 Origin<br/>us-east-1"]
    CF -->|"ou"| ALB["⚖️ ALB Origin"]
```

---

## Resumo rápido para a prova

| Pergunta | Serviço |
|---|---|
| Roteamento HTTP inteligente (camada 7) | ALB |
| Alta performance TCP/UDP (camada 4) | NLB |
| Rede virtual isolada | VPC |
| Acesso internet da subnet privada | NAT Gateway |
| Firewall por instância (stateful) | Security Group |
| Firewall por subnet (stateless, allow/deny) | Network ACL |
| Conexão privada dedicada (sem internet) | Direct Connect |
| Conexão criptografada pela internet | VPN |
| Conectar muitas VPCs | Transit Gateway |
| DNS | Route 53 |
| CDN (cache global) | CloudFront |
| Otimizar rede global (não cache) | Global Accelerator |
| Acessar S3/DynamoDB sem internet (gratuito) | VPC Gateway Endpoint |
| Acessar serviços AWS via rede privada | VPC Interface Endpoint |
| Expor serviço para outra VPC | PrivateLink |
