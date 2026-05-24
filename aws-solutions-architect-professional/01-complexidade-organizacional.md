# 01. Complexidade Organizacional

> **Base SAA:** `../aws-solutions-architect/` não cobre multi-account em profundidade.
> **Base Practitioner:** `../aws-practitioner/13-governanca-multi-conta.md` — conceitos básicos de Organizations, SCPs, Control Tower.
> Aqui: estratégias multi-conta enterprise, landing zones, delegated admin, SCPs avançados, Account Factory.

---

## Multi-Account Strategy

### Por que múltiplas contas?

Uma conta AWS = um **blast radius**. Múltiplas contas isolam:
- Ambientes (dev/staging/prod)
- Unidades de negócio (financeiro/marketing/engenharia)
- Compliance (PCI, HIPAA)
- Billing (chargeback por equipe)
- Limites de serviço (quotas por conta)

### Padrão Enterprise de OUs

```mermaid
graph TD
    ROOT["🏛️ Root<br/>Management Account<br/>(apenas billing + Organizations)"]
    
    ROOT --> OU_SEC["🔒 Security OU"]
    ROOT --> OU_INFRA["🏗️ Infrastructure OU"]
    ROOT --> OU_SANDBOX["🧪 Sandbox OU"]
    ROOT --> OU_WORKLOADS["📦 Workloads OU"]
    ROOT --> OU_SUSPENDED["⛔ Suspended OU"]
    ROOT --> OU_POLICY["📋 Policy Staging OU"]
    
    OU_SEC --> ACC_LOG["📝 Log Archive"]
    OU_SEC --> ACC_AUDIT["🔍 Security Audit"]
    OU_SEC --> ACC_SECHUB["🛡️ Security Tooling"]
    
    OU_INFRA --> ACC_NET["🌐 Network Hub<br/>(Transit Gateway, DNS)"]
    OU_INFRA --> ACC_SHARED["🔗 Shared Services<br/>(AD, CI/CD, AMIs)"]
    
    OU_WORKLOADS --> OU_PROD["📁 Prod OU"]
    OU_WORKLOADS --> OU_NONPROD["📁 Non-Prod OU"]
    OU_PROD --> ACC_APP1["☁️ App1-Prod"]
    OU_PROD --> ACC_APP2["☁️ App2-Prod"]
    OU_NONPROD --> ACC_APP1D["☁️ App1-Dev"]
    OU_NONPROD --> ACC_APP1S["☁️ App1-Staging"]
    
    OU_SUSPENDED --> ACC_OLD["❌ Conta desativada"]
```

**Contas especializadas (SAP cobra esses padrões):**

| Conta | Propósito |
|---|---|
| **Management Account** | Apenas Organizations, billing. Mínimo de recursos |
| **Log Archive** | Centralizar todos os logs (CloudTrail, Config, VPC Flow Logs) |
| **Security Audit** | GuardDuty delegated admin, Security Hub, acesso read-only cross-account |
| **Network Hub** | Transit Gateway, DNS, Direct Connect, VPN |
| **Shared Services** | Active Directory, CI/CD pipelines, Golden AMIs |
| **Suspended OU** | Contas sendo descomissionadas (SCP nega tudo) |

---

## SCPs Avançados

### Padrões de SCP Enterprise

**1. Deny List (mais comum):** SCP padrão permite tudo (`FullAWSAccess`), SCPs adicionais **negam** ações específicas.

**2. Allow List:** SCP padrão é removida, SCPs explicitamente **permitem** apenas serviços aprovados.

### SCPs que caem na prova SAP

**Impedir saída da organização:**
```json
{
  "Effect": "Deny",
  "Action": "organizations:LeaveOrganization",
  "Resource": "*"
}
```

**Restringir Regiões:**
```json
{
  "Effect": "Deny",
  "NotAction": [
    "iam:*", "sts:*", "organizations:*",
    "support:*", "budgets:*"
  ],
  "Resource": "*",
  "Condition": {
    "StringNotEquals": {
      "aws:RequestedRegion": ["us-east-1", "sa-east-1"]
    }
  }
}
```

**Proteger roles de segurança (impedir deleção):**
```json
{
  "Effect": "Deny",
  "Action": ["iam:DeleteRole", "iam:DetachRolePolicy"],
  "Resource": "arn:aws:iam::*:role/SecurityAuditRole"
}
```

```mermaid
graph TD
    subgraph "SCP Evaluation"
        ROOT_SCP["Root: FullAWSAccess ✅"] --> OU_SCP["OU Prod: Deny us-west-2 ❌"]
        OU_SCP --> ACC_SCP["Conta: Deny ec2:TerminateInstances ❌"]
        ACC_SCP --> IAM["IAM Policy: Allow ec2:* ✅"]
        IAM --> RESULT["Resultado: ec2:RunInstances em us-east-1 ✅<br/>ec2:RunInstances em us-west-2 ❌<br/>ec2:TerminateInstances ❌"]
    end
    
    NOTE["⚠️ SCPs não afetam a Management Account"] -.-> ROOT_SCP
```

**Ponto SAP:** SCPs são avaliados na interseção. Se QUALQUER nível nega, o acesso é negado — mesmo que a IAM Policy permita.

---

## Control Tower — Enterprise

### Landing Zone

Ambiente multi-conta pré-configurado com:
- **Account Factory** — provisiona contas padronizadas (via Service Catalog)
- **Guardrails obrigatórios** — rules que não podem ser desabilitadas
- **Guardrails eletivos** — rules opcionais configuráveis
- **Dashboard de conformidade** — status de todas as contas

### Guardrails vs SCPs vs Config Rules

| Mecanismo | Tipo | Quando atua |
|---|---|---|
| **Guardrails preventivos (SCPs)** | Proíbe a ação | **Antes** da ação acontecer |
| **Guardrails detective (Config Rules)** | Detecta não-conformidade | **Depois** da ação acontecer |
| **Guardrails proativos (CloudFormation Hooks)** | Valida templates antes do deploy | **Durante** o provisionamento |

### Account Factory Customization (AFC)

- Templates customizados para novas contas (VPC padrão, roles, configurações)
- Blueprints com CloudFormation/Terraform
- Pré-configura: networking, logging, security baselines

**Cenário SAP:**
> "Provisionar contas com VPC padronizada, roles de segurança e logging automático" → **Control Tower + Account Factory Customization**

---

## Delegated Administrator

A Management Account pode **delegar** a administração de serviços para outras contas, evitando concentrar tudo na Management Account.

| Serviço | Delegado para |
|---|---|
| **GuardDuty** | Security Tooling account |
| **Security Hub** | Security Tooling account |
| **AWS Config** | Security Audit account |
| **CloudFormation StackSets** | Infrastructure account |
| **Firewall Manager** | Security Tooling account |
| **Service Catalog** | Shared Services account |

**Por que delegar?** A Management Account deve ter **mínimo de recursos** — se comprometida, o impacto é catastrófico. Delegar reduz o blast radius.

**Cenário SAP:**
> "Equipe de segurança precisa gerenciar GuardDuty em todas as contas sem acesso à Management Account" → **Delegated Administrator para GuardDuty**

---

## CloudFormation StackSets

Deploy de templates CloudFormation em **múltiplas contas e Regiões** simultaneamente.

```mermaid
graph TD
    ADMIN["🏛️ Admin Account<br/>(ou delegated admin)"] -->|"StackSet"| ACC1["☁️ Conta A<br/>us-east-1"]
    ADMIN --> ACC2["☁️ Conta A<br/>eu-west-1"]
    ADMIN --> ACC3["☁️ Conta B<br/>us-east-1"]
    ADMIN --> ACC4["☁️ Conta B<br/>eu-west-1"]
    ADMIN --> ACC5["☁️ Conta C<br/>us-east-1"]
    
    NOTE2["Template define:<br/>Config Rules, CloudTrail,<br/>IAM Roles, VPC padrão"]
    NOTE2 -.-> ADMIN
```

**Modos de permissão:**
- **Self-managed** — você cria roles de trust manualmente
- **Service-managed** — Organizations gerencia automaticamente (recomendado)

**Auto-deployment:** quando uma nova conta entra na OU, o StackSet é aplicado automaticamente.

**Cenário SAP:**
> "Aplicar baseline de segurança automaticamente em toda nova conta" → **StackSets com service-managed permissions + auto-deployment**

---

## AWS Service Catalog

Portal de **produtos aprovados** (templates CloudFormation) que usuários podem provisionar sem precisar de permissões AWS diretas.

- **Portfolios** — coleções de produtos organizados por equipe/projeto
- **Products** — templates CloudFormation aprovados
- **Constraints** — restrições (ex.: apenas t3.medium para EC2)
- **Launch Constraints** — role usada para provisionar (usuário não precisa de permissões IAM diretas)

**Cenário SAP:**
> "Desenvolvedores precisam criar ambientes padronizados sem acesso ao console AWS" → **Service Catalog**

---

## Cenários clássicos SAP — Organizacional

| Cenário | Solução |
|---|---|
| Baseline de segurança em todas as contas | StackSets com auto-deployment |
| Provisionar contas padronizadas | Control Tower Account Factory |
| Restringir Regiões por OU | SCP com condition aws:RequestedRegion |
| Centralizar logs de todas as contas | Log Archive account + CloudTrail org trail |
| Gerenciar GuardDuty sem usar Management Account | Delegated Administrator |
| Ambientes self-service para devs | Service Catalog |
| Conta comprometida — isolar imediatamente | Mover para Suspended OU (SCP Deny *) |
| Chargeback por equipe | Uma conta por equipe + tags + Cost Explorer |
