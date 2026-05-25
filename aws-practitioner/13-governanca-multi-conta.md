# 13. Governança Multi-conta

## Serviços de Governança

### AWS Organizations

Serviço para **gerenciar múltiplas contas AWS** de forma centralizada. Essencial para empresas com várias contas.

**Conceitos fundamentais:**

- **Management Account (conta de gerenciamento)** — conta raiz que cria e gerencia a organização
- **Member Accounts** — contas que fazem parte da organização
- **Organizational Units (OUs)** — agrupamentos lógicos de contas (ex.: OU de Produção, OU de Desenvolvimento, OU de Segurança)
- **Consolidated Billing** — fatura única para todas as contas, com **descontos por volume**

**Estrutura hierárquica:**

```mermaid
graph TD
    ROOT["🏛️ Root<br/>Management Account"] --> OU_PROD["📁 OU: Produção"]
    ROOT --> OU_DEV["📁 OU: Desenvolvimento"]
    ROOT --> OU_SEC["📁 OU: Segurança"]

    OU_PROD --> ACC1["☁️ App-Prod"]
    OU_PROD --> ACC2["☁️ DB-Prod"]

    OU_DEV --> ACC3["☁️ App-Dev"]
    OU_DEV --> ACC4["☁️ DB-Dev"]

    OU_SEC --> ACC5["🔒 Security-Audit"]

    SCP["🚫 SCP: Negar ec2:* > t3.large"] -.->|"Aplicada na OU"| OU_DEV
    BILL["💰 Consolidated Billing"] -.->|"Fatura única"| ROOT
```

**Benefícios para a prova:**

- **Consolidated Billing** — uma fatura, descontos por uso agregado (ex.: EC2, S3)
- **Isolamento** — cada conta é um limite de segurança natural
- **Governança centralizada** — aplicar políticas em todas as contas
- **Criação automatizada de contas** — API para provisionar novas contas

**Na prova:** "gerenciar múltiplas contas AWS" ou "fatura consolidada" = AWS Organizations.

### SCPs (Service Control Policies)

**Políticas de controle de serviço** que definem as permissões máximas para contas ou OUs dentro de uma organização.

**Pontos-chave para a prova:**

- Aplicadas no nível da **OU** ou da **conta**
- **NÃO concedem permissões** — apenas **restringem** o que é permitido
- A interseção entre SCP e IAM Policy determina o acesso efetivo
- Não afetam a **Management Account** (conta raiz)
- Podem usar Allow list (explicitamente permitir) ou Deny list (explicitamente negar)

**Exemplo:** Uma SCP pode impedir que qualquer conta na OU "Desenvolvimento" use instâncias EC2 maiores que `t3.large`, independentemente das permissões IAM do usuário.

**Na prova:** "restringir o que contas podem fazer" ou "limitar serviços/regiões por conta" = SCPs.

**Diferença IAM Policy vs SCP:**

| Aspecto | IAM Policy | SCP |
|---|---|---|
| Escopo | Usuário/Role/Grupo | Conta/OU inteira |
| Concede permissão? | Sim | Não (apenas restringe) |
| Onde se aplica | Dentro de uma conta | Dentro de uma organização |
| Afeta a conta root? | Sim | Não (Management Account) |

### AWS Control Tower

Serviço para configurar e governar um ambiente AWS **multi-conta seguro** com base em boas práticas. Automatiza o setup que você faria manualmente com Organizations.

**Funcionalidades:**

- **Landing Zone** — ambiente multi-conta pré-configurado com boas práticas
- **Guardrails (controles)** — regras automáticas de governança:
  - **Preventive** — impede ações (usa SCPs)
  - **Detective** — detecta não-conformidade (usa AWS Config)
- **Account Factory** — provisiona novas contas padronizadas automaticamente
- **Dashboard** — visão centralizada de conformidade

**Na prova:** "configurar ambiente multi-conta com boas práticas automaticamente" = Control Tower. "Já tem Organizations e quer governança avançada" = Control Tower.

### AWS Resource Access Manager (RAM)

Permite **compartilhar recursos AWS** entre contas dentro ou fora de uma organização.

**Recursos compartilháveis:**

- Subnets VPC
- Transit Gateways
- Route 53 Resolver rules
- License Manager configurations
- Aurora DB clusters

**Na prova:** "compartilhar recursos entre contas AWS" = RAM.

### AWS Service Catalog

Permite criar e gerenciar um **catálogo de produtos de TI aprovados** (templates CloudFormation) para que equipes possam provisionar recursos com governança.

- Administradores definem portfólios com produtos pré-aprovados
- Usuários fazem self-service sem precisar de permissões amplas
- Garante conformidade e padronização

**Na prova:** "self-service de infraestrutura com governança" ou "catálogo de produtos aprovados" = Service Catalog.

### AWS License Manager

Gerencia **licenças de software** (Microsoft, Oracle, SAP etc.) na AWS e on-premises.

- Rastreia uso de licenças
- Define regras para evitar violações de licenciamento
- Integra-se com Organizations para visão multi-conta

**Na prova:** "gerenciar licenças de software" = License Manager.

---

## Como os serviços se complementam

```mermaid
graph TD
    CT["🏗️ Control Tower<br/>Setup automatizado<br/>Landing Zone + Guardrails"] --> ORG["🏛️ AWS Organizations<br/>Gerenciamento de contas"]

    ORG --> OUS["📁 OUs<br/>Agrupamento lógico"]
    ORG --> SCPS["🚫 SCPs<br/>Restrições de serviço"]
    ORG --> BILL["💰 Consolidated Billing<br/>Descontos por volume"]

    OUS --> CONTAS["☁️ Contas"]
    CONTAS <-->|"Compartilhar recursos"| RAM["🔗 RAM<br/>Resource Access Manager"]

    CT -->|"Account Factory"| CONTAS
```

---

## Resumo rápido para a prova

| Pergunta | Serviço |
|---|---|
| Gerenciar múltiplas contas AWS | AWS Organizations |
| Fatura consolidada com descontos por volume | AWS Organizations (Consolidated Billing) |
| Restringir serviços/ações por conta ou OU | SCPs |
| Setup automatizado multi-conta com boas práticas | AWS Control Tower |
| Provisionar contas novas padronizadas | Control Tower Account Factory |
| Compartilhar recursos entre contas | AWS RAM |
| Agrupar contas logicamente | Organizational Units (OUs) |
| Self-service de infra com governança | Service Catalog |
| Gerenciar licenças de software | License Manager |
