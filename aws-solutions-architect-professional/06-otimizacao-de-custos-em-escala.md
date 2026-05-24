# 06. Otimização de Custos em Escala

> **Base Practitioner:** `../aws-practitioner/14-custos-e-suporte.md` — Cost Explorer, Budgets, Pricing Calculator.
> Aqui: chargeback/showback, tagging enforcement, RI/SP strategy organizacional, right-sizing, cost anomaly detection.

---

## Tagging Strategy (Fundação de tudo)

Sem tags consistentes, **nenhuma otimização de custo funciona** em escala.

### Padrão de Tags Obrigatórias

| Tag | Exemplo | Propósito |
|---|---|---|
| `CostCenter` | `CC-12345` | Chargeback por centro de custo |
| `Environment` | `prod`, `dev`, `staging` | Diferenciar ambientes |
| `Project` | `project-alpha` | Atribuir custo por projeto |
| `Owner` | `team-platform` | Responsabilidade |
| `ManagedBy` | `terraform`, `cloudformation` | IaC tracking |

### Enforcement de Tags

```mermaid
graph TD
    subgraph "Prevenir (antes)"
        SCP_TAG["🚫 SCP<br/>Deny ec2:RunInstances<br/>se falta tag CostCenter"]
        CFN_HOOK["🪝 CloudFormation Hook<br/>Bloqueia deploy sem tags"]
    end
    
    subgraph "Detectar (depois)"
        CONFIG_TAG["⚙️ Config Rule<br/>required-tags"]
        CONFIG_TAG -->|"Non-compliant"| REMEDIATE2["🔧 Auto-remediate<br/>SSM add tag + notify"]
    end
    
    subgraph "Tag Policies (Organizations)"
        TP["📋 Tag Policies<br/>Define keys/values válidos<br/>Enforça consistência"]
    end
```

**SCP para forçar tags no launch:**
```json
{
  "Effect": "Deny",
  "Action": "ec2:RunInstances",
  "Resource": "arn:aws:ec2:*:*:instance/*",
  "Condition": {
    "Null": { "aws:RequestTag/CostCenter": "true" }
  }
}
```

---

## Chargeback e Showback

### Chargeback
Cobrar equipes/BUs **diretamente** pelo consumo AWS.

### Showback
Mostrar o custo para conscientização **sem cobrança direta**.

```mermaid
graph TD
    subgraph "Fontes de dados"
        CUR["📊 Cost & Usage Report (CUR)<br/>Detalhamento máximo<br/>→ S3"]
        CE["📈 Cost Explorer<br/>Visualização"]
        TAGS2["🏷️ Tags de CostCenter"]
    end
    
    CUR --> ATHENA["🔍 Athena<br/>Query SQL no CUR"]
    CUR --> QS["📊 QuickSight<br/>Dashboards"]
    
    ATHENA --> CHARGEBACK["💰 Relatório Chargeback<br/>por CostCenter / BU"]
    QS --> SHOWBACK["📊 Dashboard Showback<br/>por equipe"]
```

### Cost & Usage Report (CUR)

O relatório de custos **mais detalhado** da AWS.

- Dados por recurso, por hora, com tags
- Exportado para **S3** em formato Parquet ou CSV
- Consultável via **Athena** para análise customizada
- Integra com **QuickSight** para dashboards

**Cenário SAP:**
> "CFO precisa de relatório mensal de custo por unidade de negócio" → **CUR + tags de CostCenter + Athena + QuickSight**

---

## RI/SP Strategy Organizacional

### Reserved Instances vs Savings Plans — Trade-offs

```mermaid
graph TD
    Q2["💰 Reduzir custos de compute"] --> STABLE{"Carga estável<br/>e previsível?"}
    
    STABLE -->|"Sim, tipo/tamanho fixo"| RI["📅 Reserved Instances<br/>Maior desconto (até 72%)<br/>Menos flexibilidade"]
    STABLE -->|"Sim, mas flexível"| CSP["💳 Compute Savings Plans<br/>Aplica a EC2, Fargate, Lambda<br/>Qualquer instância"]
    STABLE -->|"Sim, mesma família"| ESP["💳 EC2 Instance SP<br/>Mais desconto que Compute SP<br/>Fixo por família + Região"]
    STABLE -->|"Não, variável"| OD["🔄 On-Demand<br/>+ Spot para tolerant"]
```

### Compartilhar RI/SP na Organization

- **Consolidated Billing** compartilha descontos automaticamente entre contas
- RI de uma conta se aplica a instâncias em qualquer conta da organização
- Para **desabilitar** compartilhamento: configurar na conta que possui o RI

### Compute Optimizer + Right-sizing

Fluxo organizacional:

1. Habilitar **Compute Optimizer** em todas as contas (delegated admin)
2. Identificar instâncias **over-provisioned** (CPU < 20% por 14 dias)
3. **Right-size** antes de comprar RI/SP (não travar desconto em instância grande demais)
4. Comprar RI/SP para carga otimizada

**Cenário SAP:**
> "Otimizar custos de EC2 em 50 contas" → **1. Compute Optimizer → 2. Right-size → 3. Savings Plans**

---

## Cost Anomaly Detection

CloudWatch-based service que usa ML para detectar **gastos anômalos**.

- Detecta picos de custo por serviço, conta, tag
- Alerta via SNS / e-mail
- Analisa root cause automaticamente
- Zero configuração de thresholds (ML define o baseline)

**Cenário SAP:**
> "Alertar se gastos de qualquer conta saírem do padrão" → **Cost Anomaly Detection + SNS**

---

## Padrões de Economia SAP

| Estratégia | Economia estimada |
|---|---|
| **Right-sizing** (Compute Optimizer) | 20-40% |
| **Savings Plans** (1-3 anos) | 30-72% |
| **Spot Instances** (workloads tolerantes) | Até 90% |
| **S3 Lifecycle** (Glacier) | 60-90% em storage |
| **VPC Gateway Endpoint** (em vez de NAT) | 100% (gratuito) |
| **ElastiCache** (reduzir RDS reads) | Reduz custo de RDS |
| **Aurora Serverless** (workloads variáveis) | Paga por uso |
| **Lambda** (substituir EC2 idle) | Paga por invocação |

### Checklist de otimização enterprise

```mermaid
graph TD
    START["🔍 Audit de Custos"] --> UNUSED["1. Eliminar recursos não usados<br/>EBS desanexados, EIPs, old snapshots"]
    UNUSED --> RIGHTSIZE["2. Right-size<br/>Compute Optimizer"]
    RIGHTSIZE --> SPOT2["3. Spot para workloads tolerantes<br/>Batch, EMR, dev/test"]
    SPOT2 --> RISP["4. RI/SP para carga estável"]
    RISP --> STORAGE2["5. S3 Lifecycle + Intelligent-Tiering"]
    STORAGE2 --> ARCH2["6. Arquitetura<br/>Serverless, cache, VPC endpoints"]
    ARCH2 --> MONITOR2["7. Monitorar<br/>Budgets + Anomaly Detection"]
```

---

## Cenários clássicos SAP — Custos

| Cenário | Solução |
|---|---|
| Chargeback por unidade de negócio | CUR + Tags + Athena + QuickSight |
| Forçar tags em todos os recursos | SCP condition + Tag Policies + Config Rule |
| Otimizar antes de comprar RI | Compute Optimizer → Right-size → SP/RI |
| Detectar gastos anômalos | Cost Anomaly Detection |
| Compartilhar RI entre contas | Consolidated Billing (habilitado por padrão) |
| Reduzir custo de NAT Gateway | VPC Gateway Endpoint para S3/DynamoDB |
| 90% de desconto em batch processing | Spot Instances (diversificar tipos) |
| Banco de dados com carga variável | Aurora Serverless v2 |
