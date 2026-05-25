# 10. DevOps e Desenvolvimento

## Infraestrutura como Código (IaC)

### AWS CloudFormation

Serviço de **Infrastructure as Code (IaC)** que permite definir e provisionar recursos AWS usando **templates** (YAML ou JSON).

**Pontos-chave para a prova:**

- **Template** — arquivo que descreve os recursos desejados
- **Stack** — conjunto de recursos criados a partir de um template
- Cria, atualiza e deleta recursos de forma **previsível e repetível**
- Suporta **rollback automático** se algo falhar durante a criação/atualização
- **Drift Detection** — detecta mudanças manuais feitas fora do CloudFormation
- **Gratuito** — paga apenas pelos recursos provisionados

**Na prova:** "provisionar infraestrutura como código" ou "automatizar criação de recursos" = CloudFormation.

### AWS CDK (Cloud Development Kit)

Framework que permite definir infraestrutura usando **linguagens de programação** (TypeScript, Python, Java, C#, Go) em vez de YAML/JSON.

**Pontos-chave para a prova:**

- O CDK gera templates CloudFormation por baixo dos panos
- Mais produtivo para desenvolvedores que preferem código a YAML
- Usa "constructs" — componentes reutilizáveis de infraestrutura

**Na prova:** "IaC com linguagem de programação" = CDK. "IaC com YAML/JSON" = CloudFormation.

---

## Pipeline CI/CD

### AWS CodeCommit

Serviço de **repositório Git** privado, gerenciado pela AWS. Equivalente ao GitHub/GitLab privado.

**Na prova:** "repositório Git na AWS" = CodeCommit.

> **Nota:** a AWS anunciou a descontinuação do CodeCommit para novos clientes. Questões mais recentes podem não cobrir este serviço.

### AWS CodeBuild

Serviço de **build** totalmente gerenciado. Compila código, executa testes e produz artefatos prontos para deploy.

**Pontos-chave para a prova:**

- **Serverless** — sem servidores de build para gerenciar
- Escala automaticamente
- Paga por minuto de build
- Usa um arquivo `buildspec.yml` para definir os passos

**Na prova:** "compilar e testar código automaticamente" = CodeBuild.

### AWS CodeDeploy

Serviço de **deploy automatizado** para EC2, Lambda, ECS e servidores on-premises.

**Estratégias de deploy:**

| Estratégia | Descrição |
|---|---|
| **In-place** | Atualiza as instâncias existentes (downtime possível) |
| **Blue/Green** | Cria novo ambiente, testa, e redireciona o tráfego |
| **Canary** | Deploy gradual para uma porcentagem do tráfego |

**Na prova:** "deploy automatizado em EC2/Lambda" = CodeDeploy.

### AWS CodePipeline

Serviço de **CI/CD (Continuous Integration / Continuous Delivery)** que orquestra todo o pipeline: source → build → test → deploy.

**Pontos-chave para a prova:**

- Integra CodeCommit, CodeBuild, CodeDeploy e serviços de terceiros (GitHub, Jenkins)
- Pipeline visual com estágios e ações
- Execução automática ao detectar mudanças no repositório

**Na prova:** "pipeline CI/CD completo" = CodePipeline.

### AWS CodeStar

Interface unificada para gerenciar projetos de desenvolvimento de software. Configura o pipeline CI/CD completo com um clique (CodeCommit + CodeBuild + CodeDeploy + CodePipeline).

**Na prova:** "setup rápido de projeto com CI/CD" = CodeStar.

### AWS CodeArtifact

Repositório de **artefatos de software** gerenciado (pacotes npm, PyPI, Maven, NuGet). Permite armazenar, publicar e compartilhar pacotes internos com segurança.

**Na prova:** "repositório de pacotes/artefatos" = CodeArtifact.

### Fluxo completo do pipeline AWS

```mermaid
graph LR
    subgraph "🔄 CodePipeline (orquestra tudo)"
        CC["📁 CodeCommit<br/>Source"] -->|"Código"| CB["🔨 CodeBuild<br/>Build & Test"]
        CB -->|"Artefato"| CD["🚀 CodeDeploy<br/>Deploy"]
        CD --> EC2["🖥️ EC2"]
        CD --> LAM["⚡ Lambda"]
        CD --> ECS2["🐳 ECS"]
    end

    DEV["👨‍💻 Dev"] -->|"git push"| CC
```

---

## Operações

### AWS Systems Manager

Plataforma de **gerenciamento operacional** para recursos AWS e on-premises. Centraliza múltiplas ferramentas operacionais.

**Funcionalidades principais:**

- **Session Manager** — acesso SSH/RDP sem abrir portas (sem bastion host)
- **Parameter Store** — armazena configurações e segredos (gratuito para parâmetros padrão)
- **Patch Manager** — automatiza patching de SO
- **Run Command** — executa comandos em múltiplas instâncias remotamente
- **Inventory** — coleta informações sobre instâncias (SO, software instalado)

**Na prova:** "gerenciar instâncias sem SSH" = Systems Manager Session Manager. "Armazenar configurações" = Parameter Store.

---

## Monitoramento

### Amazon CloudWatch

Serviço de **monitoramento e observabilidade** para recursos e aplicações AWS.

**Componentes principais:**

| Componente | Descrição |
|---|---|
| **Metrics** | Métricas de recursos (CPU, rede, disco etc.) |
| **Alarms** | Alertas baseados em métricas (ex.: CPU > 80%) |
| **Logs** | Coleta e armazenamento centralizado de logs |
| **Dashboards** | Painéis visuais customizáveis |
| **Events/EventBridge** | Reagir a mudanças de estado dos recursos |

**Pontos-chave para a prova:**

- Métricas padrão: CPU, rede, disco (coletadas a cada 5 min gratuitamente)
- **Detailed Monitoring** — métricas a cada 1 minuto (pago)
- **Custom Metrics** — métricas definidas pelo cliente (ex.: uso de memória RAM — não é métrica padrão!)
- CloudWatch Alarms podem acionar: Auto Scaling, SNS, Lambda

**Na prova:** "monitorar recursos" ou "criar alarmes" = CloudWatch. "Memória RAM de EC2 não aparece por padrão" — precisa de custom metric.

### AWS X-Ray

Serviço de **rastreamento distribuído** para analisar e depurar aplicações, especialmente microsserviços.

**Pontos-chave para a prova:**

- Visualiza o fluxo de requisições entre serviços
- Identifica gargalos de performance e erros
- Cria um **service map** mostrando dependências

**Na prova:** "rastrear requisições entre microsserviços" ou "encontrar gargalos em apps distribuídas" = X-Ray.

### AWS CloudShell

Terminal baseado em browser com **AWS CLI pré-instalada**. Gratuito, sem necessidade de configurar credenciais.

**Na prova:** "acessar CLI da AWS sem instalar nada" = CloudShell.

### AWS Cloud9

**IDE na nuvem** (ambiente de desenvolvimento integrado) acessível pelo browser. Permite escrever, executar e depurar código diretamente na AWS.

**Na prova:** "IDE na nuvem" = Cloud9.

```mermaid
graph TB
    subgraph "Monitoramento AWS"
        CW["📊 CloudWatch"]
        CW --> MET["📈 Metrics<br/>CPU, rede, disco"]
        CW --> LOG["📝 Logs<br/>Coleta centralizada"]
        CW --> ALR["🔔 Alarms<br/>Alertas automáticos"]
        CW --> DASH["📺 Dashboards"]

        ALR -->|"CPU > 80%"| ASG["Auto Scaling"]
        ALR -->|"Notifica"| SNS2["📢 SNS"]

        XRAY["🔬 X-Ray"] -->|"Trace de requisição"| SM["🗺️ Service Map"]
    end
```

---

## Resumo rápido para a prova

| Pergunta | Serviço |
|---|---|
| IaC com YAML/JSON | CloudFormation |
| IaC com linguagem de programação | CDK |
| Repositório Git na AWS | CodeCommit |
| Build e testes automatizados | CodeBuild |
| Deploy automatizado | CodeDeploy |
| Pipeline CI/CD completo | CodePipeline |
| Gerenciar instâncias sem SSH | Systems Manager |
| Armazenar configurações/segredos (grátis) | Systems Manager Parameter Store |
| Monitorar recursos e criar alarmes | CloudWatch |
| Rastrear requisições entre microsserviços | X-Ray |
| Repositório de pacotes/artefatos | CodeArtifact |
| Terminal AWS no browser | CloudShell |
| IDE na nuvem | Cloud9 |
