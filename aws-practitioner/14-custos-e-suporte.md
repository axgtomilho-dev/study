# 14. Custos e Suporte

## Gerenciamento de Custos

### AWS Cost Explorer

Ferramenta visual para **analisar e entender os custos** AWS ao longo do tempo.

**Funcionalidades:**

- Gráficos de custos por serviço, conta, tag, Região etc.
- Visualização de dados históricos (até 12 meses)
- **Previsão de custos** — projeção para os próximos 12 meses
- Filtros e agrupamentos para análise detalhada
- Identificação de tendências e anomalias de custo
- Recomendações de **Reserved Instances** e **Savings Plans**

**Na prova:** "visualizar e analisar custos" ou "prever custos futuros" = Cost Explorer.

### AWS Budgets

Permite definir **orçamentos** e receber alertas quando os custos (reais ou previstos) excederem os limites definidos.

**Tipos de orçamento:**

| Tipo | Monitora |
|---|---|
| **Cost Budget** | Gastos totais |
| **Usage Budget** | Uso de serviços (ex.: horas de EC2) |
| **Reservation Budget** | Utilização de Reserved Instances |
| **Savings Plans Budget** | Cobertura de Savings Plans |

**Funcionalidades:**

- Alertas por e-mail e SNS
- Ações automáticas quando o limite é atingido (ex.: aplicar SCP para bloquear novos recursos)
- Até 2 orçamentos gratuitos por conta

**Na prova:** "definir limite de gastos e receber alertas" = AWS Budgets.

**Diferença Cost Explorer vs Budgets:**

| Aspecto | Cost Explorer | Budgets |
|---|---|---|
| Função principal | Analisar custos passados e prever | Definir limites e alertar |
| Foco | Visualização e análise | Controle e prevenção |
| Alertas | Não (apenas análise) | Sim (e-mail, SNS, ações) |

```mermaid
graph LR
    subgraph "Ciclo de Gerenciamento de Custos"
        BEFORE["🔮 ANTES de usar"] -->|"Estimar"| CALC["🧮 Pricing Calculator"]
        DURING["📊 DURANTE o uso"] -->|"Analisar"| CE["📈 Cost Explorer"]
        DURING -->|"Alertar"| BUD["🔔 Budgets"]
        DURING -->|"Otimizar"| CO["⚙️ Compute Optimizer"]
        BUD -->|"Limite atingido"| SNS["📢 SNS Alert"]
        BUD -->|"Ação automática"| SCP["🚫 SCP Bloqueia"]
    end
```

### AWS Pricing Calculator

Ferramenta web para **estimar custos** de arquiteturas AWS antes de usar. Substitui a antiga "Simple Monthly Calculator".

**Funcionalidades:**

- Estimar custos de serviços individuais ou arquiteturas completas
- Comparar configurações diferentes
- Gerar relatórios para compartilhar com stakeholders
- Acessível em: https://calculator.aws

**Na prova:** "estimar custos antes de migrar/usar" = AWS Pricing Calculator.

### AWS Compute Optimizer

Usa machine learning para recomendar **recursos computacionais otimizados** com base no uso real.

**Analisa:**

- Instâncias EC2 (sugere tipo/tamanho ideal)
- Auto Scaling Groups
- Volumes EBS
- Funções Lambda (memória)

**Na prova:** "minha instância está superdimensionada, como otimizar?" = Compute Optimizer.

### AWS Cost Anomaly Detection

Usa machine learning para **detectar automaticamente gastos anômalos** e enviar alertas.

- Identifica padrões incomuns de custo (picos inesperados, novos serviços)
- Alertas por e-mail ou SNS
- Análise de causa raiz do anomalia

**Na prova:** "detectar gastos inesperados automaticamente" = Cost Anomaly Detection.

### AWS Cost and Usage Report (CUR)

O relatório **mais detalhado** de custos da AWS. Contém dados granulares sobre cada recurso utilizado.

- Exporta para S3 em formato CSV
- Pode ser analisado com Athena, Redshift ou QuickSight
- Base para sistemas avançados de chargeback/showback

**Na prova:** "relatório mais detalhado de custos" = Cost and Usage Report (CUR).

---

## Suporte

### AWS Health Dashboard

Fornece informações sobre a **saúde dos serviços AWS** e como eventos podem afetar seus recursos.

**Dois componentes:**

| Dashboard | Descrição |
|---|---|
| **Service Health Dashboard** | Status geral de todos os serviços AWS em todas as Regiões (público) |
| **Personal Health Dashboard** | Alertas personalizados sobre eventos que afetam **seus recursos específicos** |

**Na prova:** "saber se um serviço AWS está com problemas" = Health Dashboard. "Alertas que afetam minha conta" = Personal Health Dashboard.

### AWS Trusted Advisor

Serviço que inspeciona seu ambiente AWS e fornece **recomendações** em 5 categorias:

| Categoria | Exemplos |
|---|---|
| **Otimização de custos** | Instâncias ociosas, EBS não utilizados |
| **Performance** | EC2 com alta utilização, CloudFront mal configurado |
| **Segurança** | Security Groups muito abertos, MFA não habilitado no root, S3 público |
| **Tolerância a falhas** | RDS sem Multi-AZ, backups ausentes |
| **Limites de serviço** | Próximo ao limite de instâncias EC2 por Região |

**Disponibilidade por plano de suporte:**

| Verificação | Basic/Developer | Business/Enterprise |
|---|---|---|
| Verificações básicas (6-7) | Sim | Sim |
| Todas as verificações | Não | Sim |
| Acesso via API | Não | Sim |

**Na prova:** "recomendações de segurança, custo e performance" = Trusted Advisor.

```mermaid
graph TB
    TA["🧠 Trusted Advisor<br/>5 Categorias de Recomendação"]
    TA --> C1["💰 Otimização de Custos<br/>Instâncias ociosas"]
    TA --> C2["🚀 Performance<br/>EC2 sobrecarregado"]
    TA --> C3["🔒 Segurança<br/>MFA, S3 público, SG aberto"]
    TA --> C4["🛡️ Tolerância a Falhas<br/>RDS sem Multi-AZ"]
    TA --> C5["📊 Limites de Serviço<br/>Perto do limite por Região"]

    BASIC["Basic/Developer"] -.->|"7 checks básicos"| TA
    BIZ["Business/Enterprise"] -.->|"TODAS as verificações + API"| TA
```

### AWS Support Plans

| Plano | Preço | Tempo de resposta (crítico) | Trusted Advisor | TAM | Concierge |
|---|---|---|---|---|---|
| **Basic** | Gratuito | N/A | 7 verificações básicas | Não | Não |
| **Developer** | A partir de $29/mês | 12 horas (general) | 7 verificações básicas | Não | Não |
| **Business** | A partir de $100/mês | **1 hora** (produção down) | **Todas** as verificações | Não | Não |
| **Enterprise On-Ramp** | A partir de $5.500/mês | **30 minutos** (business-critical) | Todas | Pool de TAMs | Não |
| **Enterprise** | A partir de $15.000/mês | **15 minutos** (business-critical) | Todas | **TAM dedicado** | **Sim** |

**Conceitos importantes para a prova:**

- **TAM (Technical Account Manager)** — gerente técnico dedicado, disponível apenas no Enterprise
- **Concierge Support** — equipe de especialistas em billing, apenas no Enterprise
- **Infrastructure Event Management** — planejamento para eventos de grande escala (Business e acima)

**Na prova:**

| Pergunta | Resposta |
|---|---|
| Preciso de TAM dedicado | Enterprise |
| Tempo de resposta < 15 min | Enterprise |
| Todas as verificações do Trusted Advisor | Business ou superior |
| Suporte técnico por e-mail | Developer ou superior |
| Suporte por chat/telefone 24/7 | Business ou superior |

---

## Modelos de precificação AWS (conceitos gerais)

**Princípios fundamentais:**

- **Pay-as-you-go** — pague pelo que usar, sem compromisso
- **Pague menos ao reservar** — Reserved Instances e Savings Plans
- **Pague menos ao usar mais** — descontos por volume (ex.: S3, tráfego de dados)
- **Tráfego de entrada (ingress) é gratuito** — dados entrando na AWS não são cobrados
- **Tráfego de saída (egress) é cobrado** — dados saindo da AWS têm custo

**O que é gratuito:**

- IAM
- VPC (o serviço em si)
- Consolidated Billing
- Elastic Beanstalk (paga pelos recursos)
- CloudFormation (paga pelos recursos)
- Auto Scaling (paga pelos recursos)

### AWS Free Tier

Três tipos de ofertas gratuitas:

| Tipo | Descrição | Exemplo |
|---|---|---|
| **Always Free** | Sempre gratuito, sem limite de tempo | Lambda 1M requisições/mês, DynamoDB 25 GB |
| **12 Months Free** | Gratuito por 12 meses após criar a conta | EC2 t2.micro 750h/mês, S3 5 GB |
| **Trials** | Período de teste de curta duração | SageMaker 250h nos primeiros 2 meses |

---

## Resumo rápido para a prova

| Pergunta | Serviço |
|---|---|
| Analisar e visualizar custos | Cost Explorer |
| Prever custos futuros | Cost Explorer |
| Definir orçamento e alertas | Budgets |
| Estimar custos antes de usar | Pricing Calculator |
| Otimizar tipo/tamanho de instância | Compute Optimizer |
| Status dos serviços AWS | Health Dashboard |
| Recomendações de segurança/custo/performance | Trusted Advisor |
| TAM dedicado e resposta < 15 min | Enterprise Support |
| Todas as verificações Trusted Advisor | Business Support ou superior |
| Dados entrando na AWS (ingress) | Gratuito |
| Dados saindo da AWS (egress) | Cobrado |
| Detectar gastos anômalos automaticamente | Cost Anomaly Detection |
| Relatório mais detalhado de custos | Cost and Usage Report (CUR) |
