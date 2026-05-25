# 4. Containers

## Serviços de Container na AWS

### Amazon ECR (Elastic Container Registry)

Registro de imagens Docker **totalmente gerenciado**. Funciona como um repositório privado para armazenar, gerenciar e implantar imagens de container.

**Pontos-chave para a prova:**

- Equivalente ao Docker Hub, mas privado e integrado à AWS
- Integra-se nativamente com ECS e EKS
- Suporta scan de vulnerabilidades nas imagens
- Criptografia em repouso com KMS

**Na prova:** "armazenar imagens Docker na AWS" = ECR.

### Amazon ECS (Elastic Container Service)

Serviço de **orquestração de containers** da própria AWS. Permite executar e gerenciar containers Docker em escala.

**Conceitos importantes:**

- **Task Definition** — blueprint do container (imagem, CPU, memória, portas)
- **Task** — instância em execução de uma Task Definition
- **Service** — garante que o número desejado de tasks esteja rodando
- **Cluster** — agrupamento lógico de recursos (EC2 ou Fargate)

**Dois modos de execução:**

| Modo | Descrição |
|---|---|
| **EC2 Launch Type** | Você gerencia as instâncias EC2 do cluster |
| **Fargate Launch Type** | Serverless — AWS gerencia a infraestrutura |

**Na prova:** ECS = orquestração de containers **nativa AWS**. Se a questão não mencionar Kubernetes, provavelmente é ECS.

### Amazon EKS (Elastic Kubernetes Service)

Serviço gerenciado de **Kubernetes** na AWS. Kubernetes é um sistema open-source para orquestração de containers.

**Pontos-chave para a prova:**

- Usa Kubernetes como motor de orquestração (diferente do ECS que usa motor próprio)
- Compatível com o ecossistema Kubernetes (ferramentas, plugins, comunidade)
- Também suporta EC2 e Fargate como modos de execução
- Ideal para quem já usa Kubernetes on-premises e quer migrar

**Na prova:** EKS = Kubernetes gerenciado. ECS = orquestração AWS nativa.

### AWS App Runner

Serviço **totalmente gerenciado** para executar aplicações web e APIs containerizadas **sem configurar infraestrutura**.

- Aponte para um repositório de código ou imagem de container e o App Runner cuida do resto
- Auto scaling, load balancing, criptografia e health checks automáticos
- Mais simples que ECS/EKS — ideal para desenvolvedores que querem focar no código

**Na prova:** "rodar container web da forma mais simples possível" = App Runner. Se a questão pede mais controle, pense em ECS/EKS.

### AWS Copilot

CLI que simplifica a criação, lançamento e operação de **aplicações containerizadas no ECS e Fargate**. Gera a infraestrutura automaticamente a partir de poucas configurações.

**Na prova:** raramente cobrado diretamente, mas bom saber que existe como ferramenta de produtividade para containers.

---

## Comparação ECS vs EKS vs Fargate

| Aspecto | ECS | EKS | Fargate |
|---|---|---|---|
| Motor de orquestração | Proprietário AWS | Kubernetes | N/A (modo de execução) |
| Complexidade | Menor | Maior | Menor |
| Portabilidade | AWS-only | Multi-cloud | Usado com ECS/EKS |
| Gerenciamento de servidores | EC2 ou Fargate | EC2 ou Fargate | Serverless |
| Quando usar | Apps AWS-native | Já usa Kubernetes | Não quer gerenciar servidores |

**Ponto importante:** Fargate **não é** um serviço de orquestração — é um **modo de execução** serverless usado pelo ECS e EKS. Ele elimina a necessidade de gerenciar instâncias EC2.

```mermaid
graph TB
    DEV["👨‍💻 Desenvolvedor"] -->|"docker push"| ECR["📦 ECR<br/>Registro de Imagens"]

    ECR --> ECS["🐳 ECS<br/>Orquestração AWS"]
    ECR --> EKS["☸️ EKS<br/>Kubernetes"]

    ECS --> EC2M["🖥️ EC2 Launch Type<br/>Você gerencia servidores"]
    ECS --> FARG["⚡ Fargate<br/>Serverless"]

    EKS --> EC2M2["🖥️ EC2 Launch Type"]
    EKS --> FARG2["⚡ Fargate"]

    style FARG fill:#e8f5e9
    style FARG2 fill:#e8f5e9
    style ECR fill:#fff3e0
```

---

## Resumo rápido para a prova

| Pergunta | Serviço |
|---|---|
| Armazenar imagens Docker | ECR |
| Orquestrar containers (AWS nativo) | ECS |
| Kubernetes gerenciado | EKS |
| Containers sem gerenciar servidores | Fargate |
| Já usa Kubernetes e quer migrar para AWS | EKS |
| Quer simplicidade sem Kubernetes | ECS + Fargate |
| Container web sem config de infra | App Runner |
