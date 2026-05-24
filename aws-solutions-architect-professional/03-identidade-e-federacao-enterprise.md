# 03. Identidade e Federação Enterprise

> **Base SAA:** `../aws-solutions-architect/09-seguranca-avancada.md` — cross-account access, STS, resource policies.
> Aqui: federation patterns complexos, permission boundaries, session policies, identity broker, cross-account chains.

---

## Federation Patterns

### SAML 2.0 Federation (Corporativo)

```mermaid
sequenceDiagram
    participant User as 👤 Funcionário
    participant IdP as 🏢 IdP (AD FS / Okta)
    participant STS as 🔑 AWS STS
    participant Console as ☁️ AWS Console

    User->>IdP: 1. Login corporativo
    IdP->>IdP: 2. Autentica (AD/LDAP)
    IdP-->>User: 3. SAML Assertion
    User->>STS: 4. AssumeRoleWithSAML + SAML Assertion
    STS-->>User: 5. Credenciais temporárias
    User->>Console: 6. Acesso ao Console / API
```

**Quando usar:** empresa com Active Directory/LDAP existente quer SSO para AWS.

### IAM Identity Center (recomendado)

```mermaid
graph TD
    USERS["👥 Funcionários"] --> IC["🔐 IAM Identity Center"]
    IC -->|"SSO"| ACC1["☁️ Conta Prod"]
    IC -->|"SSO"| ACC2["☁️ Conta Dev"]
    IC -->|"SSO"| ACC3["☁️ Conta Staging"]
    IC -->|"SSO"| APPS["📱 Apps (Salesforce, Slack)"]
    
    subgraph "Identity Sources"
        AD["Active Directory"] --> IC
        OKTA["Okta / Azure AD"] --> IC
        BUILTIN["Built-in directory"] --> IC
    end
    
    IC -.->|"Permission Sets<br/>(templates de IAM Roles)"| ACC1
```

**Permission Sets:** templates de permissões que se tornam IAM Roles em cada conta.

| Identity Source | Quando usar |
|---|---|
| **Built-in** | Pequenas empresas sem IdP |
| **Active Directory** | Empresa com AD on-premises via AD Connector ou AWS Managed AD |
| **External IdP (Okta, Azure AD)** | Empresa com IdP SaaS via SCIM |

**Cenário SAP:**
> "SSO para 200 contas AWS com Active Directory existente" → **IAM Identity Center + AD Connector**
> "SSO com Okta para múltiplas contas" → **IAM Identity Center + External IdP (SCIM)**

### Web Identity Federation (Apps)

Para **usuários de aplicações** (não funcionários), via Cognito.

```mermaid
graph LR
    USER2["📱 Usuário App"] -->|"Login Google/Facebook"| COG["🔐 Cognito<br/>User Pool"]
    COG -->|"Token"| COGID["🪪 Cognito<br/>Identity Pool"]
    COGID -->|"AssumeRoleWithWebIdentity"| STS2["🔑 STS"]
    STS2 -->|"Credenciais temporárias<br/>(scoped por user)"| S3_2["📦 S3<br/>prefix=user_id/*"]
```

**Cenário SAP:**
> "Usuários de app mobile precisam acessar seus dados no S3 sem backend intermediário" → **Cognito Identity Pool + IAM Role com policy condicionada ao user_id**

---

## Permission Boundaries

**Limite máximo** de permissões que um IAM entity pode ter, independentemente das policies anexadas.

```mermaid
graph TD
    subgraph "Effective Permissions"
        POLICY["🟢 IAM Policy<br/>Allow: ec2:*, s3:*, rds:*"]
        BOUNDARY["🔴 Permission Boundary<br/>Allow: ec2:*, s3:*"]
        RESULT["✅ Efetivo:<br/>ec2:* + s3:*<br/>❌ rds:* negado pelo boundary"]
    end
    POLICY --> RESULT
    BOUNDARY --> RESULT
```

**Use case principal no SAP:** delegar a criação de IAM roles **sem escalar privilégios**.

**Cenário:**
1. Admin cria Permission Boundary `DevBoundary` que permite apenas EC2, S3, Lambda
2. Dev recebe permissão `iam:CreateRole` com condição: toda role criada deve ter `DevBoundary`
3. Dev não pode criar roles com mais permissões do que o boundary permite

```json
{
  "Effect": "Allow",
  "Action": "iam:CreateRole",
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "iam:PermissionsBoundary": "arn:aws:iam::123:policy/DevBoundary"
    }
  }
}
```

**Cenário SAP:**
> "Devs precisam criar IAM roles para Lambda sem poder escalar privilégios" → **Permission Boundaries obrigatórios via condition**

---

## Session Policies

Policies passadas **no momento do AssumeRole** que restringem ainda mais as credenciais temporárias.

```
Effective = Role Policy ∩ Session Policy
```

**Quando usar:** uma role genérica que precisa ser restringida para diferentes chamadores.

---

## Cross-Account Access Chains

### Padrão: Role Chaining

```mermaid
graph LR
    U["👤 User<br/>Conta A"] -->|"AssumeRole"| R1["🎭 Role 1<br/>Conta B"]
    R1 -->|"AssumeRole"| R2["🎭 Role 2<br/>Conta C"]
    
    WARN["⚠️ Sessão máxima: 1 hora<br/>(não pode ser estendida em chain)"]
```

**Limitação:** em role chaining, a sessão máxima é **1 hora** (não importa o `MaxSessionDuration` da role).

### Padrão: Confused Deputy Problem

Quando um serviço intermediário pode ser enganado para acessar recursos de outro cliente.

**Solução:** usar `aws:SourceArn` e `aws:SourceAccount` na trust policy:

```json
{
  "Condition": {
    "StringEquals": { "aws:SourceAccount": "123456789012" },
    "ArnLike": { "aws:SourceArn": "arn:aws:s3:::my-bucket" }
  }
}
```

---

## AWS Directory Service — Detalhado

| Tipo | Descrição | Quando usar |
|---|---|---|
| **AWS Managed Microsoft AD** | AD completo gerenciado na AWS | Trust com AD on-prem, apps que precisam de AD |
| **AD Connector** | Proxy para AD on-premises (não armazena dados) | SSO para AWS usando AD existente |
| **Simple AD** | AD básico standalone (Samba) | Ambientes pequenos sem AD on-prem |

```mermaid
graph LR
    subgraph "On-Premises"
        AD_OP["🏢 Active Directory"]
    end
    
    subgraph "AWS"
        MSAD["AWS Managed AD"] <-->|"Two-way trust"| AD_OP
        ADC["AD Connector"] -->|"Proxy (LDAP)"| AD_OP
    end
    
    IC2["IAM Identity Center"] --> MSAD
    IC2 --> ADC
    EC2_W["🖥️ EC2 Windows<br/>(domain join)"] --> MSAD
    RDS3["🗄️ RDS SQL Server<br/>(Windows Auth)"] --> MSAD
```

**Cenário SAP:**
> "EC2 Windows e RDS SQL Server precisam de autenticação Windows com AD on-prem" → **AWS Managed AD com trust para AD on-prem**
> "Apenas SSO, sem resources que precisam de AD" → **AD Connector**

---

## Cenários clássicos SAP — Identidade

| Cenário | Solução |
|---|---|
| SSO para 200+ contas AWS | IAM Identity Center |
| Funcionários logam via Active Directory | Identity Center + AD Connector ou Managed AD |
| App mobile acessa S3 por usuário | Cognito Identity Pool + scoped IAM role |
| Devs criam roles sem escalar privilégios | Permission Boundaries |
| Role chaining entre 3 contas | Atenção: sessão max 1 hora |
| Prevenir confused deputy | Conditions aws:SourceArn + aws:SourceAccount |
| EC2 Windows domain-joined | AWS Managed Microsoft AD |
| Terceiros acessam recursos temporariamente | External ID + AssumeRole |
