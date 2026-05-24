# 04. Segurança e Compliance em Escala

> **Base SAA:** `../aws-solutions-architect/09-seguranca-avancada.md` — criptografia, cross-account, VPC endpoints.
> Aqui: centralized logging, data residency, compliance frameworks, encryption at org scale, incident response.

---

## Centralized Logging Architecture

```mermaid
graph TD
    subgraph "Contas Member"
        CT1["📝 CloudTrail"] 
        CFG1["⚙️ Config"]
        FL1["📊 VPC Flow Logs"]
        CW1["📝 CloudWatch Logs"]
        GD1["🔍 GuardDuty"]
    end

    subgraph "Log Archive Account (centralizada)"
        S3LOG["📦 S3 Log Bucket<br/>Lifecycle → Glacier<br/>Object Lock"]
        CWLOG["📝 CloudWatch Logs<br/>(aggregated)"]
    end

    subgraph "Security Tooling Account"
        SECHUB["🛡️ Security Hub<br/>(aggregator)"]
        DETECT["🔍 Detective"]
        MACIE2["📊 Macie"]
    end

    CT1 -->|"Organization Trail"| S3LOG
    CFG1 -->|"Aggregator"| SECHUB
    FL1 --> S3LOG
    CW1 -->|"Cross-account<br/>Subscription"| CWLOG
    GD1 -->|"Delegated Admin"| SECHUB
    
    S3LOG -.->|"Object Lock<br/>Compliance Mode"| IMMUTABLE["🔒 Imutável<br/>(compliance)"]
```

### Organization Trail (CloudTrail)

- Um único trail na Management Account que captura **todas as contas** da organização
- Logs centralizados no S3 da Log Archive account
- Integrity validation habilitado
- **Não pode ser desabilitado** por member accounts (se configurado como org trail)

### Config Aggregator

- Agrega dados do AWS Config de **todas as contas e Regiões**
- Visão centralizada de conformidade
- Pode ser **delegado** para Security account

### Security Hub — Aggregator

- **Cross-Region aggregation** — consolida findings de todas as Regiões em uma Região central
- **Cross-Account** — via Organizations, coleta findings de todas as contas
- Standards: CIS AWS Foundations, PCI DSS, AWS Foundational Security Best Practices

**Cenário SAP:**
> "Visão centralizada de segurança de 100 contas em 5 Regiões" → **Security Hub com cross-region/cross-account aggregation**

---

## Data Residency e Compliance

### Controlar onde os dados ficam

| Mecanismo | O que controla |
|---|---|
| **SCP restringindo Regiões** | Impedir criação de recursos fora das Regiões aprovadas |
| **S3 Bucket Policy com condition** | `aws:RequestedRegion` para garantir acesso apenas de Regiões específicas |
| **VPC Endpoints** | Garantir que dados não saiam da rede AWS |
| **KMS key policy** | Restringir uso da chave a Regiões/contas específicas |
| **Macie** | Detectar PII fora de localização aprovada |

### Compliance Frameworks na AWS

| Framework | Serviços relevantes |
|---|---|
| **HIPAA** | RDS encryption, S3 encryption, CloudTrail, BAA agreement |
| **PCI DSS** | WAF, Shield, KMS, CloudTrail, Config, network segmentation |
| **SOC 2** | CloudTrail, Config, GuardDuty, Security Hub |
| **GDPR / LGPD** | Macie (PII detection), S3 Object Lock, data residency SCPs |

**Cenário SAP:**
> "Dados de clientes europeus não podem sair da UE" → **SCP restrict Regions + S3 in eu-* + KMS key in eu-***

---

## Encryption at Organization Scale

### KMS Multi-Account Strategy

```mermaid
graph TD
    subgraph "Key Management Account"
        CMK["🔑 CMK<br/>Customer Managed Key"]
        KP["📋 Key Policy:<br/>Allow Conta Prod<br/>Allow Conta Dev<br/>Deny Conta Sandbox"]
    end

    subgraph "Conta Prod"
        S3P["📦 S3 (SSE-KMS)"]
        EBSP["💾 EBS (encrypted)"]
    end

    subgraph "Conta Dev"
        S3D["📦 S3 (SSE-KMS)"]
    end

    CMK -->|"Cross-account<br/>key sharing"| S3P
    CMK --> EBSP
    CMK --> S3D
```

### Padrões de criptografia SAP

| Padrão | Quando usar |
|---|---|
| **SSE-S3** | Default, sem auditoria de chave |
| **SSE-KMS (AWS managed)** | Auditoria de uso, sem gerenciar chave |
| **SSE-KMS (CMK)** | Controle total, rotação, cross-account, políticas |
| **SSE-KMS (CMK external)** | Importar key material de HSM externo |
| **CloudHSM** | FIPS 140-2 Level 3, controle total do hardware |
| **Client-side encryption** | Dados criptografados antes de sair do cliente |

### AWS CloudHSM — Quando usar no SAP

- Requisito de **FIPS 140-2 Level 3** (KMS é Level 2)
- Cliente precisa de **single-tenant HSM**
- Integração com **Oracle TDE**, **Microsoft SignTool**
- Customer managed keys com material que **nunca sai do HSM**

---

## Incident Response

### Padrão de resposta a comprometimento de conta

```mermaid
graph TD
    DETECT2["🔍 GuardDuty detecta<br/>atividade suspeita"] --> ALERT["🔔 EventBridge → SNS<br/>Alerta equipe"]
    ALERT --> ISOLATE["🔒 Isolamento"]
    
    ISOLATE --> SCP_DENY["1. Mover conta para<br/>Suspended OU (SCP Deny *)"]
    ISOLATE --> REVOKE["2. Revogar sessões ativas<br/>(IAM: inline deny policy)"]
    ISOLATE --> ROTATE["3. Rotacionar credenciais<br/>Access Keys, passwords"]
    
    SCP_DENY --> INVESTIGATE["🕵️ Investigação"]
    REVOKE --> INVESTIGATE
    ROTATE --> INVESTIGATE
    
    INVESTIGATE --> CT_LOGS["CloudTrail: o que foi feito?"]
    INVESTIGATE --> VPC_FL["VPC Flow Logs: que tráfego?"]
    INVESTIGATE --> DET2["Detective: correlação"]
    
    INVESTIGATE --> REMEDIATE["🔧 Remediação"]
    REMEDIATE --> RECOVER["✅ Recuperação"]
```

### Comprometimento de instância EC2

1. **Preservar evidências:** criar snapshot do EBS, capturar metadata
2. **Isolar:** Security Group sem regras de saída (preserva a instância)
3. **Investigar:** memory dump, disk forensics
4. **Terminar** a instância comprometida (após evidências coletadas)

### Comprometimento de credenciais IAM

1. **Desativar** access keys comprometidas
2. **Revogar sessões** ativas (inline deny `*` com condition `DateLessThan`)
3. **Analisar** CloudTrail para identificar ações realizadas
4. **Rotacionar** credenciais
5. **Remediar** recursos afetados

---

## AWS Artifact

Portal de **documentos de compliance** e acordos AWS.

- Download de relatórios SOC, PCI, ISO, HIPAA
- Aceitar agreements (BAA para HIPAA, etc.)
- Disponível por conta ou pela Organization

**Cenário SAP:**
> "Auditor precisa de relatório SOC 2 da AWS" → **AWS Artifact**

---

## Cenários clássicos SAP — Segurança

| Cenário | Solução |
|---|---|
| Logs imutáveis de todas as contas | Organization CloudTrail → S3 Object Lock |
| Visão de segurança de 100 contas | Security Hub cross-account + cross-region aggregation |
| Dados não podem sair da UE | SCP restrict Regions + S3 + KMS na UE |
| FIPS 140-2 Level 3 | CloudHSM |
| Conta comprometida — isolar rápido | Mover para Suspended OU (SCP Deny *) |
| Detectar PII no S3 | Macie |
| Criptografia cross-account | KMS CMK com key policy cross-account |
| EC2 comprometida — preservar evidências | Snapshot EBS + SG isolation (não terminar) |
| Auto-remediar config non-compliant | Config Rule → SSM Automation |
