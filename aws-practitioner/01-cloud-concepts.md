# 1. Cloud Concepts

## Infraestrutura Global da AWS

### Região (Region)

Uma **Região** é uma área geográfica que contém múltiplas Zonas de Disponibilidade. Exemplos: `us-east-1` (Virgínia), `sa-east-1` (São Paulo).

**Critérios para escolher uma Região:**

- **Conformidade legal** — alguns dados precisam ficar no país (ex.: LGPD)
- **Latência** — escolha a Região mais próxima dos usuários finais
- **Disponibilidade de serviços** — nem todos os serviços estão em todas as Regiões
- **Preço** — o custo varia entre Regiões

### Zonas de Disponibilidade (Availability Zones — AZs)

Cada Região tem no mínimo **2 AZs** (geralmente 3). Cada AZ é composta por um ou mais data centers físicos isolados, com energia, rede e refrigeração independentes.

**Por que importa na prova:**

- Distribuir recursos em múltiplas AZs garante **alta disponibilidade**
- Se uma AZ falhar, a outra continua operando
- AZs dentro da mesma Região são conectadas por rede de baixa latência

### Edge Locations

São pontos de presença usados pelo **Amazon CloudFront** (CDN) e pelo **Route 53** (DNS) para entregar conteúdo com baixa latência ao usuário final.

- Existem muito mais Edge Locations do que Regiões
- Fazem **cache de conteúdo** próximo ao usuário
- Não executam serviços completos como EC2 ou RDS

### Local Zones

Extensões de uma Região que ficam mais próximas de centros populacionais. Permitem executar cargas de trabalho sensíveis a latência (como renderização de vídeo e jogos) mais perto do usuário final.

```mermaid
graph TB
    subgraph "Infraestrutura Global AWS"
        subgraph "Região us-east-1"
            AZ1["AZ us-east-1a<br/>🏢 Data Centers"]
            AZ2["AZ us-east-1b<br/>🏢 Data Centers"]
            AZ3["AZ us-east-1c<br/>🏢 Data Centers"]
            AZ1 <-->|"Rede de baixa latência"| AZ2
            AZ2 <-->|"Rede de baixa latência"| AZ3
            AZ1 <-->|"Rede de baixa latência"| AZ3
        end

        subgraph "Região sa-east-1"
            AZ4["AZ sa-east-1a"]
            AZ5["AZ sa-east-1b"]
            AZ6["AZ sa-east-1c"]
        end

        EL1["🌐 Edge Location<br/>São Paulo"]
        EL2["🌐 Edge Location<br/>Rio de Janeiro"]
        EL3["🌐 Edge Location<br/>Buenos Aires"]
        LZ["📍 Local Zone<br/>Extensão da Região"]
    end

    User["👤 Usuário"] --> EL1
    EL1 -->|"CloudFront / Route 53"| AZ4
```

---

## Modelos e Frameworks

### AWS Shared Responsibility Model (Modelo de Responsabilidade Compartilhada)

Define quem é responsável por quê na nuvem. **Cai muito na prova.**

| Responsabilidade | AWS | Cliente |
|---|---|---|
| Hardware físico, rede, data centers | Sim | Não |
| Hipervisor e infraestrutura | Sim | Não |
| Sistema operacional do EC2 | Não | Sim |
| Configuração de firewall (Security Groups) | Não | Sim |
| Dados e criptografia | Não | Sim |
| IAM (usuários, permissões) | Não | Sim |

**Regra geral:**

- **AWS** = segurança **DA** nuvem (infraestrutura física)
- **Cliente** = segurança **NA** nuvem (dados, acesso, configurações)

```mermaid
graph TB
    subgraph Cliente["🔵 Responsabilidade do CLIENTE (NA nuvem)"]
        D["Dados do cliente"]
        E["Criptografia"]
        F["IAM / Controle de acesso"]
        G["Configuração de SO e rede"]
        H["Security Groups / NACLs"]
        I["Aplicações"]
    end

    subgraph AWS["🟠 Responsabilidade da AWS (DA nuvem)"]
        A["Hardware / Data Centers"]
        B["Infraestrutura de Rede Global"]
        C["Hipervisor"]
        J["Regiões, AZs, Edge Locations"]
    end

    Cliente -.->|"Segurança NA nuvem"| AWS
    AWS -.->|"Segurança DA nuvem"| Cliente
```

**Exceções importantes:**

- Em serviços gerenciados (Lambda, RDS, S3), a AWS assume mais responsabilidade (ex.: patching do SO no RDS)
- O cliente sempre é responsável pelos **dados** e pelo **gerenciamento de acesso**

### AWS Well-Architected Framework

Framework com **6 pilares** para projetar soluções na nuvem:

1. **Excelência operacional** — automação, monitoramento, melhoria contínua
2. **Segurança** — proteção de dados, controle de acesso, rastreabilidade
3. **Confiabilidade** — recuperação de falhas, alta disponibilidade
4. **Eficiência de performance** — uso eficiente dos recursos computacionais
5. **Otimização de custos** — eliminar gastos desnecessários
6. **Sustentabilidade** — reduzir o impacto ambiental

### AWS Well-Architected Tool

Ferramenta gratuita no console AWS que permite avaliar sua arquitetura contra os 6 pilares do framework. Gera relatórios com recomendações de melhoria.

---

## Conceitos adicionais para a prova

### Benefícios da nuvem AWS

- **Troca de despesa de capital (CapEx) por despesa operacional (OpEx)** — pague pelo que usar
- **Economias de escala** — a AWS compra em volume, reduzindo custos
- **Elasticidade** — escale para cima ou para baixo conforme a demanda
- **Agilidade** — provisionamento de recursos em minutos
- **Alcance global** — deploy em múltiplas Regiões em minutos
- **Sem necessidade de gerenciar data centers**

### Modelos de Cloud Computing

| Modelo | Descrição | Exemplo |
|---|---|---|
| **IaaS** | Infraestrutura como serviço | EC2, VPC |
| **PaaS** | Plataforma como serviço | Elastic Beanstalk, Lambda |
| **SaaS** | Software como serviço | Amazon WorkMail, Chime |

### Modelos de implantação

- **Nuvem pública** — tudo na AWS
- **Híbrida** — parte on-premises, parte na nuvem (ex.: AWS Outposts, Direct Connect)
- **On-premises (nuvem privada)** — infraestrutura própria usando ferramentas de virtualização

```mermaid
graph LR
    subgraph "IaaS"
        EC2["EC2 / VPC"]
    end
    subgraph "PaaS"
        EB["Elastic Beanstalk<br/>Lambda"]
    end
    subgraph "SaaS"
        WM["WorkMail<br/>Chime"]
    end

    EC2 -->|"Mais controle<br/>Mais responsabilidade"| EB
    EB -->|"Menos controle<br/>Menos responsabilidade"| WM
```
