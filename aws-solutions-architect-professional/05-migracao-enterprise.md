# 05. Migração Enterprise

> **Base SAA:** `../aws-solutions-architect/10-migracao-e-transferencia-avancada.md` — DMS, Snow Family, DataSync.
> Aqui: portfolio assessment, wave planning, migração em massa, coexistência híbrida de longo prazo, ferramentas de discovery.

---

## Framework de Migração Enterprise

### Fases da Migração (AWS Migration Framework)

```mermaid
graph LR
    ASSESS["📋 1. Assess<br/>Discovery<br/>Portfolio analysis"] --> MOBILIZE["🏗️ 2. Mobilize<br/>Landing Zone<br/>Migration plan"]
    MOBILIZE --> MIGRATE["🚀 3. Migrate & Modernize<br/>Wave execution<br/>Optimization"]
    
    ASSESS -.->|"Migration Evaluator<br/>Application Discovery"| ASSESS
    MOBILIZE -.->|"Control Tower<br/>Network setup"| MOBILIZE
    MIGRATE -.->|"MGN, DMS<br/>Refactoring"| MIGRATE
```

### Phase 1: Assessment — Ferramentas de Discovery

| Ferramenta | O que faz |
|---|---|
| **AWS Application Discovery Service** | Descobre servidores on-prem (agentless via VMware ou agent-based) |
| **AWS Migration Evaluator** (ex-TSO Logic) | Análise de custo: on-prem vs AWS (business case) |
| **AWS Migration Hub** | Painel centralizado de tracking de migração |
| **Migration Hub Strategy Recommendations** | Recomenda estratégia (6 Rs) por aplicação |

**Application Discovery Service — dois modos:**

| Modo | Como funciona | Coleta |
|---|---|---|
| **Agentless (VMware)** | Connector na vCenter | VMs, CPU, memória, disco, rede |
| **Agent-based** | Agent instalado em cada servidor | Processos, conexões de rede, dependências |

**Cenário SAP:**
> "Mapear dependências entre 500 servidores antes de migrar" → **Application Discovery Service (agent-based)**
> "Business case para migração (custo on-prem vs AWS)" → **Migration Evaluator**

---

## Wave Planning

Organizar a migração em **ondas (waves)** para minimizar risco e downtime.

```mermaid
graph TD
    subgraph "Wave 0 - Preparação"
        W0["Landing Zone<br/>Networking<br/>IAM baseline<br/>CI/CD pipeline"]
    end
    
    subgraph "Wave 1 - Low-risk apps"
        W1["Apps stateless simples<br/>Web servers<br/>Dev environments"]
    end
    
    subgraph "Wave 2 - Medium complexity"
        W2["Apps com banco de dados<br/>Dependências moderadas"]
    end
    
    subgraph "Wave 3 - Complex / Critical"
        W3["ERP, CRM<br/>Bancos grandes<br/>Apps com muitas dependências"]
    end
    
    W0 --> W1 --> W2 --> W3
    
    LEARN["📚 Cada wave aplica<br/>lições da anterior"]
    LEARN -.-> W1
    LEARN -.-> W2
    LEARN -.-> W3
```

### Critérios para agrupar aplicações em waves

- **Dependências** — apps que dependem uma da outra migram juntas
- **Complexidade** — apps simples primeiro (ganhar confiança)
- **Criticidade** — apps críticas por último (mais experiência)
- **Janela de manutenção** — alinhar com downtime aceitável

---

## 7 Rs da Migração (SAP expande para 7)

```mermaid
graph TD
    APP["📱 Aplicação"] --> EVAL{"Avaliação"}
    
    EVAL -->|"Mover como está"| REHOST["🏗️ Rehost<br/>Lift & Shift<br/>MGN → EC2"]
    EVAL -->|"Otimizar levemente"| REPLATFORM["🔧 Replatform<br/>DB → RDS<br/>App → Beanstalk"]
    EVAL -->|"Comprar SaaS"| REPURCHASE["🛒 Repurchase<br/>CRM → Salesforce<br/>Email → SES"]
    EVAL -->|"Reescrever cloud-native"| REFACTOR["♻️ Refactor<br/>Monolith → Microservices<br/>→ Lambda / ECS"]
    EVAL -->|"Não mexer agora"| RETAIN["⏸️ Retain<br/>Manter on-prem"]
    EVAL -->|"Aposentar"| RETIRE["🗑️ Retire<br/>Desligar"]
    EVAL -->|"Mover para outra Região/conta"| RELOCATE["📦 Relocate<br/>VMware Cloud on AWS"]
```

**Relocate (7º R):** mover para VMware Cloud on AWS sem alterar nada (VM-level migration).

---

## Migração em Larga Escala

### AWS MGN (Application Migration Service) — at Scale

- Replicação contínua de centenas de servidores simultaneamente
- **Wave management** integrado
- **Post-launch actions** — scripts após migração (instalar agent, configurar)
- **Launch templates** — EC2 instance type, subnet, SG predefinidos

### Migração de Banco em Larga Escala

```mermaid
graph LR
    subgraph "Padrão de migração de DB"
        ORA["🗄️ Oracle<br/>On-Prem"] -->|"1. SCT<br/>Converter schema"| AUR["🗄️ Aurora<br/>PostgreSQL"]
        ORA -->|"2. DMS Full Load<br/>Cópia inicial"| AUR
        ORA -->|"3. DMS CDC<br/>Replicação contínua"| AUR
        AUR -->|"4. Cutover<br/>Redirecionar app"| DONE["✅"]
    end
    
    NOTE3["App continua no Oracle<br/>até o cutover final"]
    NOTE3 -.-> ORA
```

**Large-scale DMS:**
- **DMS Fleet Advisor** — analisa databases e recomenda targets
- Múltiplas replication instances para paralelizar
- **DMS Serverless** — auto-scaling da replication instance

---

## Coexistência Híbrida de Longo Prazo

Nem todas as migrações são "tudo para a nuvem". Padrões de coexistência:

### Strangler Fig Pattern

Migrar **incrementalmente** substituindo funcionalidades do monolito por serviços na nuvem.

```mermaid
graph TD
    LB["⚖️ Load Balancer<br/>/ API Gateway"] 
    LB -->|"/api/legacy/*"| MONO["🏢 Monolito On-Prem"]
    LB -->|"/api/users/*"| SVC1["☁️ Microservice 1<br/>(AWS)"]
    LB -->|"/api/orders/*"| SVC2["☁️ Microservice 2<br/>(AWS)"]
    LB -->|"/api/payments/*"| MONO
    
    FUTURE["Futuro: migrar cada rota<br/>até monolito ficar vazio"] -.-> MONO
```

### Database per Service (Split)

Quando migrar, separar o banco monolítico em bancos por serviço.

- **DMS** para replicar tabelas específicas para bancos diferentes
- **Event-driven sync** para manter consistência entre bancos

---

## Cenários clássicos SAP — Migração

| Cenário | Solução |
|---|---|
| Mapear dependências de 500 servidores | Application Discovery Service (agent-based) |
| Business case on-prem vs AWS | Migration Evaluator |
| Migrar 200 servidores lift-and-shift | MGN com wave management |
| Oracle → Aurora com zero downtime | SCT + DMS (Full Load + CDC) |
| Migrar app incrementalmente | Strangler Fig pattern |
| VMware on-prem → AWS sem alterar VMs | Relocate → VMware Cloud on AWS |
| Rastrear progresso de migrações | Migration Hub |
| 50 TB de dados, rede lenta | Snowball Edge |
| Migrar AD-dependent apps para AWS | AWS Managed AD com trust |
| Migrar first wave | Apps simples, stateless, não-críticas |
