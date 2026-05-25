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

### AWS Wavelength Zones

Semelhante às Local Zones, mas integradas diretamente à infraestrutura de **redes 5G** das operadoras de telecomunicações. Permitem entregar aplicações com latência ultrabaixa (single-digit milliseconds) para dispositivos móveis conectados via 5G.

- Ideais para: streaming de jogos, AR/VR, inferência de ML em tempo real no edge
- Os recursos ficam dentro do data center da operadora
- Acessam serviços da Região-pai normalmente

> **Na prova:** Se a questão mencionar **5G** e **latência ultrabaixa**, a resposta é **Wavelength Zones**. Se mencionar apenas proximidade geográfica sem 5G, é **Local Zones**.

### AWS Outposts

Hardware gerenciado pela AWS instalado **fisicamente no data center do cliente**. Permite executar serviços AWS (EC2, EBS, S3, RDS, EKS, etc.) on-premises com a mesma API e ferramentas da nuvem.

- Ideal para cargas com requisitos de residência de dados ou latência local
- A AWS gerencia, monitora e atualiza o hardware
- Mantém uma experiência híbrida consistente

> **Na prova:** Se a questão falar em "executar serviços AWS no data center do cliente" ou "experiência híbrida consistente", pense em **AWS Outposts**. Veja mais detalhes no capítulo de Computação.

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
        WZ["📡 Wavelength Zone<br/>Rede 5G"]
        OP["🏭 Outposts<br/>Data Center do Cliente"]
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

> **Dica de memorização (mnemônico):** **S-E-C-O-C-S** — **S**egurança, **E**xcelência operacional, **C**onfiabilidade, **O**timização de custos, e**C**iência de performance, **S**ustentabilidade. Ou lembre-se: "**SE COCS**" (6 pilares, 6 letras).

### AWS Well-Architected Tool

Ferramenta gratuita no console AWS que permite avaliar sua arquitetura contra os 6 pilares do framework. Gera relatórios com recomendações de melhoria.

---

## Conceitos adicionais para a prova

### As 6 Vantagens da Computação em Nuvem (conforme AWS)

A AWS define oficialmente **6 vantagens** que aparecem no guia do exame CLF-C02:

1. **Troque despesa de capital (CapEx) por despesa variável (OpEx)** — pague apenas pelo que consumir
2. **Beneficie-se de enormes economias de escala** — a AWS compra em volume, reduzindo custos repassados ao cliente
3. **Pare de adivinhar capacidade** — escale para cima ou para baixo conforme a demanda real (elasticidade)
4. **Aumente a velocidade e agilidade** — provisionamento de recursos em minutos em vez de semanas
5. **Pare de gastar dinheiro mantendo data centers** — foque no que diferencia o seu negócio
6. **Torne-se global em minutos** — deploy em múltiplas Regiões ao redor do mundo rapidamente

> **Na prova:** Essas 6 vantagens são cobradas literalmente. Memorize a lista acima — especialmente a diferença entre **elasticidade** (item 3) e **agilidade** (item 4).

### Custo Total de Propriedade (TCO — Total Cost of Ownership)

O **TCO** é uma estimativa financeira que compara o custo de manter infraestrutura on-premises versus migrar para a nuvem. Inclui:

- **Custos diretos:** servidores, armazenamento, licenças de software
- **Custos indiretos:** equipe de TI, energia elétrica, refrigeração, espaço físico
- **Custos operacionais:** manutenção, upgrades, downtime

**Por que importa na prova:**

- A AWS argumenta que o TCO total na nuvem é menor porque elimina custos indiretos e operacionais
- A ferramenta **AWS Pricing Calculator** ajuda a estimar custos na nuvem
- Questões sobre TCO geralmente pedem para identificar vantagens financeiras da migração para a nuvem

> **Na prova:** Se a questão perguntar sobre "justificar financeiramente a migração para a nuvem", pense em **análise de TCO**. Se perguntar sobre a ferramenta para estimar custos, é o **AWS Pricing Calculator**.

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

### AWS Cloud Adoption Framework (AWS CAF)

O **AWS CAF** fornece orientações para ajudar organizações a planejar e executar a migração para a nuvem. Ele organiza a jornada de adoção em **6 perspectivas**:

| Perspectiva | Foco | Stakeholders |
|---|---|---|
| **Negócio (Business)** | Alinhamento entre TI e objetivos de negócio | Gerentes, executivos |
| **Pessoas (People)** | Gestão de mudança, treinamento, estrutura organizacional | RH, liderança |
| **Governança (Governance)** | Orçamento, conformidade, gerenciamento de riscos | CIO, PMO |
| **Plataforma (Platform)** | Arquitetura, infraestrutura, provisionamento | CTO, arquitetos |
| **Segurança (Security)** | Controle de acesso, proteção de dados, conformidade | CISO, equipe de segurança |
| **Operações (Operations)** | Monitoramento, gerenciamento de incidentes, continuidade | Equipe de operações |

> **Na prova:** O CAF aparece em questões sobre **planejamento de migração**. Lembre-se: as 3 primeiras perspectivas (Negócio, Pessoas, Governança) são focadas em **capacidades de negócio**, e as 3 últimas (Plataforma, Segurança, Operações) são focadas em **capacidades técnicas**.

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
