# 09. Compute e Deploy Avançado

> **Base SAA:** `../aws-solutions-architect/06-serverless-em-profundidade.md` e `../aws-solutions-architect/` em geral.
> Aqui: deployment strategies at scale, immutable infrastructure, blue/green enterprise, multi-account CI/CD, container orchestration patterns.

---

## Deployment Strategies at Scale

```mermaid
graph LR
    subgraph "In-Place (Rolling)"
        R1["🟢 v1"] --> R2["🟢 v1"] --> R3["🔵 v2"] --> R4["🔵 v2"]
        R_NOTE["Atualiza instâncias<br/>em batches"]
    end
    
    subgraph "Blue/Green"
        B1["🟢 Blue (v1)<br/>100% tráfego"]
        B2["🔵 Green (v2)<br/>0% tráfego"]
        B1 -->|"Switch DNS/LB"| B2
        BG_NOTE["Rollback: voltar tráfego<br/>para Blue"]
    end
    
    subgraph "Canary"
        C1["🟢 v1<br/>90% tráfego"]
        C2["🔵 v2<br/>10% tráfego"]
        C2 -->|"Gradual"| C3["🔵 v2<br/>100%"]
        CA_NOTE["Menor risco<br/>Detecção precoce"]
    end
```

### Blue/Green — Implementações AWS

| Serviço | Mecanismo |
|---|---|
| **EC2 + ALB** | 2 Target Groups, ALB weighted routing (0/100 → 100/0) |
| **Elastic Beanstalk** | URL swap entre environments |
| **ECS** | CodeDeploy com replacement task set |
| **Lambda** | Alias com weighted routing (canary/linear) |
| **Route 53** | Weighted routing entre 2 endpoints |
| **CloudFormation** | Stack update com novo ASG |
| **API Gateway** | Canary release (stage variables) |

### Lambda Deploy com Alias

```mermaid
graph LR
    ALIAS["🏷️ Alias: PROD"] -->|"90%"| V1["⚡ Lambda v1"]
    ALIAS -->|"10%"| V2["⚡ Lambda v2"]
    
    subgraph "CodeDeploy Configs"
        CAN["Canary10Percent5Minutes<br/>10% por 5 min, depois 100%"]
        LIN["Linear10PercentEvery1Minute<br/>+10% a cada minuto"]
        ALL["AllAtOnce<br/>100% imediato"]
    end
```

---

## Multi-Account CI/CD Pipeline

```mermaid
graph LR
    subgraph "Conta Tools (CI/CD)"
        CC["📁 CodeCommit"]
        CB["🔨 CodeBuild"]
        CP["🔄 CodePipeline"]
        ART["📦 S3 Artifacts"]
    end
    
    subgraph "Conta Dev"
        DEV_CFN["☁️ Deploy Dev<br/>(CloudFormation)"]
    end
    
    subgraph "Conta Staging"
        STG_CFN["☁️ Deploy Staging"]
        TESTS["🧪 Integration Tests"]
    end
    
    subgraph "Conta Prod"
        PROD_CFN["☁️ Deploy Prod"]
    end
    
    CC --> CB --> CP
    CP -->|"Cross-account role"| DEV_CFN
    DEV_CFN -->|"Manual approval"| STG_CFN
    STG_CFN --> TESTS
    TESTS -->|"Manual approval"| PROD_CFN
    
    CP -.->|"Artifacts"| ART
```

**Cross-account deploy:** CodePipeline assume **IAM Role na conta destino** para executar CloudFormation.

**KMS cross-account:** artifacts criptografados com CMK compartilhada entre contas.

**Cenário SAP:**
> "Pipeline CI/CD centralizado que deploya em contas de dev, staging e prod" → **CodePipeline na conta tools com cross-account roles**

---

## Immutable Infrastructure

Em vez de **atualizar** instâncias (mutable), **substituir** por novas com a versão atualizada.

```mermaid
graph TD
    subgraph "Mutable (anti-pattern)"
        MUT["🖥️ EC2 v1"] -->|"apt update<br/>deploy code"| MUT2["🖥️ EC2 v1.1<br/>⚠️ Configuration drift"]
    end
    
    subgraph "Immutable (recomendado)"
        AMI1["📀 AMI v1"] -->|"Pipeline"| AMI2["📀 AMI v2"]
        AMI2 --> ASG2["📊 ASG<br/>Launch novas instâncias"]
        ASG2 -->|"Terminar"| OLD["🗑️ Instâncias v1"]
    end
```

**Ferramentas:**
- **EC2 Image Builder** — pipeline automatizado para criar AMIs
- **Packer** (HashiCorp) — build de AMIs scriptado
- **CloudFormation** — `UpdatePolicy: AutoScalingReplacingUpdate`

**EC2 Image Builder Pipeline:**

```mermaid
graph LR
    RECIPE["📋 Image Recipe<br/>Base AMI + Components"] --> PIPE["🔧 Image Pipeline<br/>(scheduled ou manual)"]
    PIPE --> BUILD2["🔨 Build<br/>Install, configure"]
    BUILD2 --> TEST2["🧪 Test<br/>Validate image"]
    TEST2 --> DIST["📤 Distribute<br/>Copy to Regions<br/>Share to accounts"]
```

**Cenário SAP:**
> "Garantir que todas as instâncias em 10 contas usam AMI aprovada" → **EC2 Image Builder + distribute to accounts + ASG launch template**

---

## Container Orchestration Patterns (Enterprise)

### ECS vs EKS — Decisão Enterprise

| Fator | ECS | EKS |
|---|---|---|
| Curva de aprendizado | Menor | Maior |
| Portabilidade multi-cloud | Não | Sim (Kubernetes) |
| Ecossistema/tooling | AWS-only | Imenso (open-source) |
| Service mesh | App Mesh | Istio, Linkerd, App Mesh |
| GitOps | Limitado | ArgoCD, Flux |
| Custo do control plane | Grátis | $0.10/hora (~$73/mês) |

### Service Mesh — AWS App Mesh

Gerencia comunicação **service-to-service** com observabilidade, traffic control e segurança.

```mermaid
graph TD
    subgraph "App Mesh"
        SVC_A["🐳 Service A"] -->|"Envoy Proxy"| MESH["🕸️ App Mesh<br/>Virtual Router"]
        MESH -->|"90%"| SVC_B1["🐳 Service B v1"]
        MESH -->|"10%"| SVC_B2["🐳 Service B v2"]
    end
    
    MESH -.->|"Métricas"| CW3["📊 CloudWatch"]
    MESH -.->|"Traces"| XRAY2["🔬 X-Ray"]
```

### ECS Anywhere / EKS Anywhere

Executar containers gerenciados pelo ECS/EKS **on-premises**.

- **ECS Anywhere** — agente ECS em servers on-prem
- **EKS Anywhere** — cluster Kubernetes on-prem com control plane local

**Cenário SAP:**
> "Rodar containers on-premises com mesma API do ECS" → **ECS Anywhere**
> "Kubernetes on-premises compatível com EKS" → **EKS Anywhere**

---

## Cenários clássicos SAP — Compute & Deploy

| Cenário | Solução |
|---|---|
| Deploy sem downtime com rollback instantâneo | Blue/Green (ALB target groups ou Route 53) |
| Deploy gradual com detecção de erros | Canary (CodeDeploy, Lambda alias) |
| Pipeline multi-account (dev/staging/prod) | CodePipeline + cross-account IAM roles |
| AMI padronizada em todas as contas | EC2 Image Builder + distribute |
| Eliminar configuration drift | Immutable infrastructure (AMI pipeline) |
| Containers multi-cloud | EKS (Kubernetes) |
| Service mesh para microsserviços | App Mesh (AWS) ou Istio (EKS) |
| Containers on-premises | ECS Anywhere ou EKS Anywhere |
| Lambda gradual deploy com rollback | CodeDeploy + Lambda alias weighted |
