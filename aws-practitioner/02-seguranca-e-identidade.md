# 2. Segurança e Identidade

## Identidade e Acesso

### AWS IAM (Identity and Access Management)

Serviço **gratuito** que controla quem pode acessar o quê na AWS.

**Componentes principais:**

- **Usuários (Users)** — representam pessoas ou aplicações. Cada usuário tem credenciais próprias
- **Grupos (Groups)** — coleções de usuários. Permissões atribuídas ao grupo se aplicam a todos os membros
- **Políticas (Policies)** — documentos JSON que definem permissões (Allow/Deny)
- **Roles (Funções)** — identidades temporárias assumidas por serviços, aplicações ou usuários de outra conta

**Pontos-chave para a prova:**

- O usuário **root** tem acesso total — deve ser protegido com MFA e usado apenas para tarefas administrativas específicas
- Sempre siga o **princípio do menor privilégio** — dê apenas as permissões necessárias
- IAM é **global** — não é por Região
- Credenciais de acesso programático = **Access Key + Secret Key** (não são senhas)

```mermaid
graph TD
    Root["👑 Root Account<br/>(proteger com MFA)"]
    Root --> G1["👥 Grupo: Devs"]
    Root --> G2["👥 Grupo: Admins"]
    G1 --> U1["👤 User A"]
    G1 --> U2["👤 User B"]
    G2 --> U3["👤 User C"]
    G1 -.->|"IAM Policy"| P1["📋 S3ReadOnly"]
    G2 -.->|"IAM Policy"| P2["📋 AdminAccess"]
    R1["🎭 Role: EC2-S3-Access"] -.->|"Assume Role"| EC2["🖥️ EC2"]
    R1 -.->|"IAM Policy"| P3["📋 S3FullAccess"]
```

### IAM Roles

Permitem que um serviço AWS assuma permissões temporárias sem precisar de credenciais fixas.

**Exemplos comuns:**

- EC2 assume uma Role para acessar S3
- Lambda assume uma Role para gravar no DynamoDB
- Usuário de outra conta assume uma Role para acesso cross-account

### IAM Policies

Documentos JSON que definem permissões. Dois tipos principais:

- **AWS Managed Policies** — criadas e mantidas pela AWS (ex.: `AmazonS3ReadOnlyAccess`)
- **Customer Managed Policies** — criadas pelo cliente
- **Inline Policies** — anexadas diretamente a um usuário, grupo ou role (não recomendado)

### IAM Identity Center (antigo AWS SSO)

Gerenciamento centralizado de acesso a **múltiplas contas AWS** e aplicações de negócio. Permite login único (SSO) para funcionários.

**Na prova:** quando a questão falar em "acesso centralizado a múltiplas contas" ou "single sign-on", pense no IAM Identity Center.

### Amazon Cognito

Gerenciamento de identidade para **aplicações web e mobile**. Permite:

- Sign-up e sign-in de usuários
- Login social (Google, Facebook, Apple)
- Login federado com SAML/OIDC

**Na prova:** Cognito = autenticação de **usuários de aplicação** (não funcionários da empresa).

```mermaid
graph LR
    subgraph "Identidade - Quem usa o quê?"
        Func["👔 Funcionários<br/>da empresa"] -->|SSO| IC["IAM Identity Center"]
        AppUser["📱 Usuários<br/>de app web/mobile"] -->|Sign-up/Login| COG["Amazon Cognito"]
        Serv["🖥️ Serviços AWS<br/>(EC2, Lambda)"] -->|AssumeRole| ROLE["IAM Roles"]
    end
```

### AWS Directory Service

Permite usar o **Microsoft Active Directory** na AWS. Útil para ambientes híbridos que já usam AD on-premises.

---

## Segurança

### Amazon Macie

Usa machine learning para descobrir, classificar e proteger **dados sensíveis no S3** (como PII, números de cartão de crédito).

**Na prova:** "descobrir dados sensíveis no S3" = Macie.

### AWS Shield

Proteção contra ataques **DDoS** (Distributed Denial of Service).

- **Shield Standard** — gratuito, ativado automaticamente para todos os clientes
- **Shield Advanced** — pago, proteção extra com equipe de resposta (DRT), proteção de custos, métricas avançadas

### AWS WAF (Web Application Firewall)

Firewall de aplicação web que protege contra ataques na **camada 7** (HTTP/HTTPS):

- SQL Injection
- Cross-Site Scripting (XSS)
- Filtragem por IP, geolocalização, tamanho de requisição

**Funciona com:** CloudFront, ALB, API Gateway.

**Na prova:** WAF = proteção na camada de aplicação. Shield = proteção contra DDoS.

### AWS CloudHSM

Hardware dedicado para gerenciamento de **chaves criptográficas**. O cliente tem controle total das chaves (diferente do KMS, onde a AWS gerencia o hardware).

**Na prova:** quando exigir controle total do hardware criptográfico = CloudHSM.

### AWS KMS (Key Management Service)

Serviço gerenciado para criar e controlar **chaves de criptografia**. Integra-se com a maioria dos serviços AWS (S3, EBS, RDS etc.).

- **CMK (Customer Master Key)** — chaves gerenciadas pelo cliente ou pela AWS
- Suporta rotação automática de chaves
- Criptografia server-side e client-side

**Na prova:** KMS = criptografia gerenciada. CloudHSM = controle total do hardware.

### AWS Secrets Manager

Armazena e rotaciona automaticamente **segredos** como senhas de banco de dados, chaves de API e tokens.

**Na prova:** armazenar credenciais de banco com rotação automática = Secrets Manager.

### AWS Security Hub

Visão centralizada de **alertas de segurança** e conformidade de vários serviços AWS (GuardDuty, Inspector, Macie, Firewall Manager).

### AWS Certificate Manager (ACM)

Provisiona, gerencia e implanta certificados **SSL/TLS** gratuitamente para uso com serviços AWS (CloudFront, ALB, API Gateway).

### Amazon GuardDuty

Detecção de ameaças inteligente que monitora **logs** (CloudTrail, VPC Flow Logs, DNS) usando machine learning para identificar atividade maliciosa.

**Na prova:** detecção automática de ameaças e comportamento anômalo = GuardDuty.

### Amazon Inspector

Avaliação automatizada de **vulnerabilidades** em instâncias EC2 e imagens de container no ECR. Verifica:

- Vulnerabilidades de software (CVEs)
- Exposição de rede indesejada
- Boas práticas de segurança

**Na prova:** scan de vulnerabilidades em EC2/containers = Inspector.

### AWS Detective

Ajuda a **investigar** a causa raiz de problemas de segurança. Coleta logs automaticamente e cria visualizações para análise.

**Na prova:** GuardDuty **detecta**, Detective **investiga**.

---

## Auditoria e Conformidade

### AWS CloudTrail

Registra **todas as chamadas de API** feitas na conta AWS. Essencial para auditoria e conformidade.

- Quem fez o quê, quando e de onde
- Habilitado por padrão (últimos 90 dias)
- Pode enviar logs para S3 para retenção longa

**Na prova:** "quem fez essa ação?" ou "auditoria de API" = CloudTrail.

### AWS Config

Monitora e registra as **configurações dos recursos** AWS ao longo do tempo. Permite:

- Ver o histórico de alterações de configuração
- Definir regras de conformidade (ex.: "todo S3 deve ter criptografia ativa")
- Avaliar conformidade em tempo real

**Na prova:** "verificar se os recursos estão em conformidade" ou "histórico de configuração" = AWS Config.

### VPC Flow Logs

Capturam informações sobre o **tráfego de rede** nas interfaces de rede da VPC.

- Registram IP de origem/destino, porta, protocolo, ação (aceitar/rejeitar)
- Úteis para troubleshooting de conectividade e análise de segurança
- Podem ser enviados para CloudWatch Logs ou S3

**Na prova:** "analisar tráfego de rede na VPC" = VPC Flow Logs.

```mermaid
graph LR
    subgraph "Segurança AWS - Fluxo de proteção"
        Internet["🌐 Internet"] -->|"DDoS"| Shield["🛡️ Shield"]
        Shield -->|"HTTP Attacks"| WAF["🔥 WAF"]
        WAF --> App["🖥️ Aplicação"]
        App -->|"Criptografia"| KMS["🔑 KMS"]
        App -->|"Senhas/Tokens"| SM["🔐 Secrets Manager"]
    end

    subgraph "Detecção e Auditoria"
        CT["📝 CloudTrail<br/>API calls"] --> GD["🔍 GuardDuty<br/>Detecta ameaças"]
        GD --> DET["🕵️ Detective<br/>Investiga"]
        CFG["⚙️ Config<br/>Conformidade"]
        INS["🔬 Inspector<br/>Vulnerabilidades"]
        MAC["📊 Macie<br/>Dados sensíveis S3"]
    end
```

---

## Resumo rápido para a prova

| Pergunta | Serviço |
|---|---|
| Controle de acesso (usuários/permissões) | IAM |
| Login de usuários de app (web/mobile) | Cognito |
| SSO para múltiplas contas | IAM Identity Center |
| Criptografia gerenciada | KMS |
| Controle total de hardware cripto | CloudHSM |
| Proteção DDoS | Shield |
| Firewall camada 7 (HTTP) | WAF |
| Dados sensíveis no S3 | Macie |
| Detecção de ameaças | GuardDuty |
| Investigação de incidentes | Detective |
| Scan de vulnerabilidades | Inspector |
| Armazenar senhas com rotação | Secrets Manager |
| Auditoria de chamadas de API | CloudTrail |
| Conformidade de configuração | Config |
| Tráfego de rede | VPC Flow Logs |
| Certificados SSL/TLS | ACM |
