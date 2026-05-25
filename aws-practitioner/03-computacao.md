# 3. Computação

## Servidores e Serviços de Computação

### Amazon EC2 (Elastic Compute Cloud)

Serviço que fornece **servidores virtuais** (instâncias) na nuvem com capacidade computacional redimensionável.

**Pontos-chave para a prova:**

- Modelo **IaaS** — o cliente controla o SO, aplicações e configurações
- Pode escolher tipo de instância (CPU, memória, rede), SO (Linux, Windows) e Região/AZ
- Pode anexar volumes EBS para armazenamento persistente
- Security Groups controlam o tráfego de rede da instância
- **User Data** — script executado na inicialização da instância (bootstrapping)

**AMI (Amazon Machine Image):**

Template que contém a configuração do SO, aplicações e dados para lançar uma instância EC2. Funciona como uma "imagem" do servidor.

- **AMIs públicas** — fornecidas pela AWS e pela comunidade (ex.: Amazon Linux, Ubuntu)
- **AMIs do AWS Marketplace** — fornecidas por vendors com software pré-configurado
- **AMIs personalizadas** — criadas pelo cliente a partir de instâncias existentes
- AMIs são **regionais** — para usar em outra Região, é preciso copiá-la

**Na prova:** "template para lançar instâncias com configuração pré-definida" = AMI.

**Armazenamento: Instance Store vs EBS:**

| Característica | Instance Store | EBS |
|---|---|---|
| Persistência | **Efêmero** — dados perdidos ao parar/terminar | **Persistente** — dados mantidos |
| Localização | Disco físico no host da instância | Volume de rede independente |
| Performance | Muito alta (I/O local) | Alta (rede otimizada) |
| Uso ideal | Cache, buffers, dados temporários | Bancos de dados, SO, dados importantes |

**Na prova:** Instance Store = armazenamento **temporário** de alta performance. EBS = armazenamento **persistente** (padrão). Se a instância parar, dados no Instance Store são **perdidos**.

**Elastic IP:**

Endereço IPv4 **estático** que você pode associar a uma instância EC2. Diferente do IP público padrão, o Elastic IP **não muda** quando a instância é parada e reiniciada.

- É **gratuito** enquanto estiver associado a uma instância em execução
- **Cobra** se alocado mas **não associado** a uma instância (para evitar desperdício de IPs)
- Limite padrão: 5 Elastic IPs por Região

**Na prova:** "IP fixo para EC2" = Elastic IP.

**Famílias de instâncias (simplificado):**

| Família | Otimizada para | Exemplo de uso |
|---|---|---|
| **T** (General Purpose) | Uso geral, burstable | Aplicações web, dev/test |
| **M** (General Purpose) | Balanceado | Aplicações corporativas |
| **C** (Compute) | CPU | Processamento de dados, ML |
| **R** (Memory) | Memória | Bancos de dados em memória |
| **G/P** (Accelerated) | GPU | Machine learning, renderização |
| **I/D** (Storage) | Storage/IO | Data warehouses, Hadoop |

### Amazon Lightsail

Serviço de **VPS (Virtual Private Server) simplificado** para quem quer lançar aplicações rapidamente sem precisar entender a infraestrutura AWS em profundidade.

**Inclui tudo em um pacote com preço fixo mensal:**

- Servidor virtual (compute)
- Armazenamento SSD
- Transferência de dados
- IP estático
- Gerenciamento de DNS

**Casos de uso:**

- Blogs (WordPress), sites simples
- Ambientes de desenvolvimento/teste
- Aplicações pequenas com tráfego previsível

**Na prova:** "VPS simples com preço fixo" ou "alternativa simples ao EC2 para aplicações pequenas" = Lightsail. Lightsail é ideal para quem está começando ou para workloads simples.

### AWS Elastic Beanstalk

Serviço **PaaS** — você faz upload do código e o Beanstalk cuida de tudo: provisionamento de EC2, load balancing, auto scaling, monitoramento e deploy.

**Na prova:**

- "Deploy rápido sem gerenciar infraestrutura" = Elastic Beanstalk
- Você **ainda tem acesso** aos recursos subjacentes (EC2, ELB etc.)
- Suporta Java, .NET, PHP, Node.js, Python, Ruby, Go, Docker
- **Gratuito** — você paga apenas pelos recursos provisionados (EC2, ELB etc.)

### AWS App Runner

Serviço **totalmente gerenciado** para rodar aplicações web e APIs containerizadas. Mais simples que Beanstalk, sem necessidade de configurar infraestrutura.

**Na prova:** "rodar container web sem configurar nada" = App Runner.

### AWS Fargate

Motor de computação **serverless para containers**. Funciona com ECS e EKS. Você define CPU/memória por container e o Fargate gerencia os servidores.

**Na prova:**

- "Containers sem gerenciar servidores" = Fargate
- Comparação: EC2 = você gerencia os servidores; Fargate = serverless

### AWS Lambda

Serviço de computação **serverless** que executa código em resposta a eventos. Você paga apenas pelo tempo de execução.

**Pontos-chave para a prova:**

- Não há servidores para gerenciar
- Escala automaticamente (de 0 a milhares de execuções simultâneas)
- Cobrado por **número de requisições** e **tempo de execução** (em ms)
- Tempo máximo de execução: **15 minutos** por invocação
- Suporta Python, Node.js, Java, C#, Go, Ruby e mais
- Pode ser acionado por: S3, DynamoDB, API Gateway, SQS, EventBridge etc.

**Na prova:** "executar código sem servidor" ou "serverless compute" = Lambda.

### AWS Auto Scaling

Ajusta automaticamente o **número de instâncias EC2** com base na demanda.

**Conceitos importantes:**

- **Scaling Out** — adicionar mais instâncias (horizontal)
- **Scaling In** — remover instâncias
- **Scaling Up** — aumentar o tamanho da instância (vertical — não é Auto Scaling)
- Define **mínimo**, **desejado** e **máximo** de instâncias
- Usa métricas do CloudWatch para decidir quando escalar (ex.: CPU > 70%)

**Na prova:** Auto Scaling garante **alta disponibilidade** e **otimização de custos** (não pagar por capacidade ociosa).

```mermaid
graph TB
    subgraph "Espectro de Computação AWS"
        direction LR
        EC2["🖥️ EC2<br/>IaaS<br/>Controle total"] 
        EB["🌱 Elastic Beanstalk<br/>PaaS<br/>Deploy fácil"]
        FAR["📦 Fargate<br/>Containers Serverless"]
        LAM["⚡ Lambda<br/>Serverless<br/>Código por evento"]
    end
    EC2 -->|"Menos controle →"| EB -->|"→"| FAR -->|"→ Mais gerenciado"| LAM

    subgraph "Auto Scaling"
        MIN["Mínimo: 2"] --- DES["Desejado: 3"] --- MAX["Máximo: 6"]
        CW["📊 CloudWatch<br/>CPU > 70%"] -->|"Scale Out"| DES
    end
```

### AWS Batch

Executa **jobs em lote** (batch) em grande escala. O Batch provisiona automaticamente a quantidade ideal de recursos computacionais.

**Na prova:** "processamento em lote" ou "batch processing" = AWS Batch.

### AWS Outposts

Hardware AWS instalado **no data center do cliente** (on-premises). Permite usar serviços AWS localmente com a mesma API e ferramentas.

**Na prova:** "serviços AWS on-premises" ou "nuvem híbrida com hardware AWS local" = Outposts.

---

## Modelos de Precificação do EC2

### On-Demand (Sob Demanda)

- Pague por hora ou por segundo (mínimo 60 segundos)
- **Sem compromisso**, cancele a qualquer momento
- Ideal para: cargas imprevisíveis, testes, desenvolvimento

### Spot Instances

- Até **90% de desconto** em relação ao On-Demand
- Usa capacidade ociosa da AWS — **pode ser interrompida** com 2 minutos de aviso
- Ideal para: processamento em lote, análise de dados, workloads tolerantes a interrupção
- **Não usar para:** bancos de dados, aplicações críticas

### Reserved Instances (Instâncias Reservadas)

- Compromisso de **1 ou 3 anos**
- Desconto de até **72%** em relação ao On-Demand
- Tipos:
  - **Standard** — maior desconto, menos flexibilidade
  - **Convertible** — permite trocar a família de instância, menor desconto
- Ideal para: cargas previsíveis e constantes (ex.: banco de dados de produção)

### Savings Plans

- Compromisso de **gasto por hora** (ex.: $10/hora) por 1 ou 3 anos
- Mais flexível que Reserved Instances — aplica-se a EC2, Lambda e Fargate
- Desconto similar ao Reserved Instances

**Na prova:** Savings Plans = flexibilidade. Reserved Instances = compromisso com tipo de instância específico.

```mermaid
graph LR
    subgraph "Modelos de Preço EC2 - do mais barato ao mais caro"
        SPOT["💰 Spot<br/>Até 90% off<br/>⚠️ Pode ser interrompido"]
        RI["📅 Reserved<br/>Até 72% off<br/>1-3 anos"]
        SP["💳 Savings Plans<br/>Flexível<br/>1-3 anos"]
        OD["🔄 On-Demand<br/>Sem compromisso<br/>Preço cheio"]
        DH["🏠 Dedicated Host<br/>Hardware dedicado<br/>Mais caro"]
    end
    SPOT --- RI --- SP --- OD --- DH
```

### Dedicated Hosts (Hosts Dedicados)

- Servidor **físico inteiro** dedicado ao cliente
- Atende requisitos de **licenciamento** (ex.: licenças por socket/core)
- Mais caro que as outras opções

### Dedicated Instances (Instâncias Dedicadas)

- Instâncias que rodam em hardware **dedicado ao cliente**, mas sem controle do servidor físico
- Diferença do Dedicated Host: não controla o posicionamento das instâncias no hardware

### Capacity Reservations (Reservas de Capacidade)

- Reserva capacidade de EC2 em uma **AZ específica** por qualquer duração
- Garante que você **terá capacidade disponível** quando precisar
- **Sem compromisso** de 1 ou 3 anos (diferente de Reserved Instances)
- Pode combinar com Savings Plans ou Reserved Instances para ter desconto + garantia de capacidade
- Cobrado pelo preço On-Demand enquanto a reserva estiver ativa (usando ou não)

**Na prova:** "garantir capacidade em uma AZ" sem compromisso de longo prazo = Capacity Reservations.

---

## Resumo rápido para a prova

| Pergunta | Resposta |
|---|---|
| Servidor virtual na nuvem (IaaS) | EC2 |
| Deploy sem gerenciar infra (PaaS) | Elastic Beanstalk |
| Código sem servidor (serverless) | Lambda |
| Containers sem servidor | Fargate |
| Escalar instâncias automaticamente | Auto Scaling |
| Hardware AWS on-premises | Outposts |
| VPS simples com preço fixo | Lightsail |
| Template para lançar instâncias | AMI |
| IP fixo para EC2 | Elastic IP |
| Armazenamento efêmero no host | Instance Store |
| Maior desconto, aceita interrupção | Spot Instances |
| Compromisso 1-3 anos, carga estável | Reserved Instances |
| Flexibilidade + desconto | Savings Plans |
| Licenciamento por socket/core | Dedicated Hosts |
| Garantir capacidade em uma AZ | Capacity Reservations |
