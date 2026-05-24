# 09. Segurança Avançada

> **Base no Practitioner:** `../aws-practitioner/02-seguranca-e-identidade.md`
> Aqui: criptografia em profundidade, cross-account access, resource policies, STS, segurança de rede avançada.

---

## Criptografia — Em Repouso vs Em Trânsito

### Em Trânsito (In-Transit)

Protege dados enquanto trafegam pela rede.

- **TLS/SSL** — HTTPS para APIs, endpoints AWS, CloudFront
- **VPN** — criptografia IPsec entre on-premises e AWS
- **Direct Connect + MACsec** — criptografia na camada 2 para Direct Connect

### Em Repouso (At-Rest)

Protege dados armazenados.

| Serviço | Criptografia padrão | Opções |
|---|---|---|
| **S3** | SSE-S3 (ativada por padrão) | SSE-S3, SSE-KMS, SSE-C, client-side |
| **EBS** | Opt-in (pode forçar via conta) | KMS |
| **RDS** | Opt-in (na criação) | KMS |
| **DynamoDB** | Ativada por padrão | AWS owned, AWS managed, CMK |
| **EFS** | Opt-in | KMS |
| **Redshift** | Opt-in | KMS, CloudHSM |

**Ponto SAA importante:** EBS criptografado:
- Todos os snapshots do volume são criptografados
- Volumes criados a partir de snapshots criptografados são criptografados
- Criptografia é transparente (sem impacto perceptível na performance)
- **Não pode** transformar um volume não-criptografado em criptografado diretamente → precisa: snapshot → copiar snapshot com encryption → criar novo volume

---

## KMS — Detalhes para o SAA

### Tipos de chave

| Tipo | Quem gerencia | Rotação | Custo |
|---|---|---|---|
| **AWS Owned** | AWS (invisível ao cliente) | AWS decide | Gratuito |
| **AWS Managed** | AWS (visível, não editável) | Anual automática | Gratuito |
| **Customer Managed (CMK)** | Cliente | Configurável (anual) | $1/mês + uso |

### Políticas de chave (Key Policies)

- Toda chave KMS **deve** ter uma Key Policy (sem ela, ninguém acessa)
- **Default Key Policy** — dá acesso ao root da conta (que pode delegar via IAM)
- **Custom Key Policy** — define quem pode usar e administrar a chave
- Permite **cross-account access** (conta A cria a chave, conta B usa)

### Envelope Encryption

KMS não criptografa dados grandes diretamente (limite de 4 KB).

**Processo:**
1. KMS gera uma **Data Key** (plaintext + criptografada)
2. Dados são criptografados localmente com a Data Key plaintext
3. Data Key plaintext é descartada
4. Data Key criptografada é armazenada junto com os dados
5. Para descriptografar: KMS descriptografa a Data Key → usa para descriptografar os dados

```mermaid
sequenceDiagram
    participant App as 🖥️ Aplicação
    participant KMS as 🔑 KMS
    participant S3 as 📦 S3

    Note over App,S3: Envelope Encryption
    App->>KMS: GenerateDataKey
    KMS-->>App: Data Key (plaintext + encrypted)
    App->>App: Criptografa dados com Data Key plaintext
    App->>App: Descarta Data Key plaintext
    App->>S3: Envia: dados criptografados + Data Key encrypted

    Note over App,S3: Descriptografia
    App->>S3: Busca dados + Data Key encrypted
    App->>KMS: Decrypt(Data Key encrypted)
    KMS-->>App: Data Key plaintext
    App->>App: Descriptografa dados com Data Key
```

**Na prova:** "criptografar dados > 4 KB com KMS" → **Envelope Encryption** (GenerateDataKey API)

### KMS Multi-Region Keys

- Chaves replicadas entre Regiões com o **mesmo key material**
- Dados criptografados em uma Região podem ser descriptografados em outra
- Ideal para: DR cross-region, Global DynamoDB Tables criptografadas, Aurora Global Database

---

## Cross-Account Access

### Usando IAM Roles (STS AssumeRole)

```
Conta A (conta que confia)                    Conta B (conta que acessa)
┌────────────────────────┐                   ┌─────────────────────┐
│ Role: cross-account    │                   │ Usuário/Role em B   │
│ Trust: Conta B         │◄── AssumeRole ────│ com permissão para  │
│ Permissions: S3 access │                   │ sts:AssumeRole      │
└────────────────────────┘                   └─────────────────────┘
```

**Processo:**
1. Conta A cria Role com **Trust Policy** permitindo Conta B
2. Conta B assume a Role usando `sts:AssumeRole`
3. STS retorna **credenciais temporárias** (Access Key + Secret Key + Session Token)
4. Conta B usa as credenciais para acessar recursos na Conta A

### Usando Resource-Based Policies

Alguns serviços permitem políticas diretamente no recurso (sem precisar de Role).

| Serviço | Resource Policy |
|---|---|
| **S3** | Bucket Policy |
| **SQS** | Queue Policy |
| **SNS** | Topic Policy |
| **Lambda** | Function Policy |
| **KMS** | Key Policy |
| **ECR** | Repository Policy |

**Diferença importante:**
- **IAM Role (AssumeRole)** — o usuário **abandona** suas permissões originais e assume as da Role
- **Resource Policy** — o usuário **mantém** suas permissões + ganha acesso ao recurso

```mermaid
graph LR
    subgraph "Conta A"
        ROLE["🎭 IAM Role<br/>Trust: Conta B"]
        S3A["📦 S3 Bucket<br/>Bucket Policy: Allow Conta B"]
    end

    subgraph "Conta B"
        USER["👤 Usuário / Role"]
    end

    USER -->|"sts:AssumeRole<br/>Credenciais temporárias"| ROLE
    USER -->|"Acesso direto<br/>(Resource Policy)"| S3A
```

**Cenário SAA:**
> "Conta B precisa acessar S3 na Conta A" → **Bucket Policy permitindo Conta B** (mais simples) ou **Cross-Account Role**
> "Lambda na Conta A precisa acessar DynamoDB na Conta B e recursos na Conta A" → **Resource Policy** (mantém permissões originais)

---

## AWS STS (Security Token Service)

Emite **credenciais temporárias** para acesso à AWS.

**APIs principais:**

| API | Quando usar |
|---|---|
| **AssumeRole** | Cross-account access, delegar permissões |
| **AssumeRoleWithSAML** | Login federado via SAML (AD, Okta) |
| **AssumeRoleWithWebIdentity** | Login federado via IdP (Google, Facebook) — usar Cognito em vez disso |
| **GetSessionToken** | MFA para usuário IAM |

**Cenário SAA:**
> "Funcionário faz login via Active Directory e acessa AWS" → **AssumeRoleWithSAML** ou **IAM Identity Center**

---

## VPC Endpoints para Segurança

Usar VPC Endpoints garante que o tráfego entre seus recursos e serviços AWS **nunca saia da rede AWS**.

**Padrão de segurança:**
1. EC2 em subnet privada (sem internet)
2. Gateway Endpoint para S3/DynamoDB
3. Interface Endpoints para outros serviços (SQS, KMS, CloudWatch)
4. Sem NAT Gateway (reduz custo e superfície de ataque)

**Endpoint Policies:** políticas que controlam quais ações/recursos podem ser acessados pelo endpoint.

```json
{
  "Statement": [{
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::my-bucket/*"
  }]
}
```

**Cenário SAA:**
> "Dados sensíveis não podem trafegar pela internet" → **VPC Endpoints** para todos os serviços

---

## AWS Firewall Manager

Gerenciamento centralizado de regras de segurança para **múltiplas contas** (via AWS Organizations).

- Gerencia: WAF rules, Shield Advanced, Security Groups, Network Firewall, Route 53 DNS Firewall
- Aplica políticas automaticamente em novas contas/recursos

**Cenário SAA:**
> "Aplicar WAF rules em todas as contas da organização" → **Firewall Manager**

---

## Cenários clássicos SAA — Segurança

| Cenário | Solução |
|---|---|
| Criptografar EBS volume existente | Snapshot → Copy com encryption → Novo volume |
| Cross-account S3 access | Bucket Policy ou Cross-Account Role |
| Dados > 4 KB com KMS | Envelope Encryption (GenerateDataKey) |
| Tráfego não pode sair da rede AWS | VPC Endpoints |
| Criptografia com auditoria CloudTrail | SSE-KMS |
| Login via Active Directory | IAM Identity Center ou STS AssumeRoleWithSAML |
| WAF em todas as contas | Firewall Manager |
| DR cross-region com mesma chave KMS | KMS Multi-Region Keys |
| Lambda precisa de acesso a recursos em 2 contas | Resource-Based Policy (não Role) |
