# 04. Alta Disponibilidade e Disaster Recovery

> Este é um dos tópicos **mais cobrados** no SAA. Entender RPO, RTO e as estratégias de DR é essencial.

---

## Conceitos Fundamentais

### RPO (Recovery Point Objective)

**Quanto de dados posso perder?** É o intervalo máximo aceitável entre o último backup e o desastre.

- RPO de 1 hora = aceito perder até 1 hora de dados
- RPO de 0 (zero) = não aceito perder nenhum dado → replicação síncrona

### RTO (Recovery Time Objective)

**Quanto tempo posso ficar fora do ar?** É o tempo máximo para restaurar o serviço após o desastre.

- RTO de 4 horas = o sistema precisa voltar em até 4 horas
- RTO de 0 (zero) = zero downtime → multi-site ativo/ativo

```mermaid
graph LR
    subgraph "RPO vs RTO"
        direction LR
        BACKUP["💾 Último Backup"] -->|"RPO<br/>Dados perdidos"| DESASTRE["💥 DESASTRE"]
        DESASTRE -->|"RTO<br/>Tempo para recuperar"| RECOVER["✅ Serviço Restaurado"]
    end
```

**Regra geral:** menor RPO/RTO = maior custo.

---

## Estratégias de Disaster Recovery

### 1. Backup & Restore

**RPO:** horas | **RTO:** horas | **Custo:** mais baixo

- Backups regulares para S3/Glacier
- Em caso de desastre, restaurar a partir dos backups
- Sem infraestrutura rodando na região DR

**Componentes:**
- EBS Snapshots, RDS Snapshots, S3 Cross-Region Replication
- AMIs copiadas para outra Região
- CloudFormation templates prontos para provisionar

**Cenário SAA:**
> "Menor custo de DR, aceito horas de RTO" → **Backup & Restore**

### 2. Pilot Light

**RPO:** minutos | **RTO:** dezenas de minutos | **Custo:** baixo

- **Componentes essenciais** (core) rodando na Região DR em escala mínima
- Tipicamente: banco de dados com replicação contínua
- Servidores de aplicação **desligados** — ligados sob demanda quando necessário
- Mais rápido que Backup & Restore porque o banco já está sincronizado

**Componentes:**
- RDS Multi-AZ cross-region read replica (sempre sincronizada)
- AMIs prontas para lançar EC2
- Route 53 para failover DNS

**Cenário SAA:**
> "Banco sempre sincronizado, app desligada, custo reduzido" → **Pilot Light**

### 3. Warm Standby

**RPO:** minutos | **RTO:** minutos | **Custo:** médio

- Versão **reduzida** do ambiente completo rodando na Região DR
- Todos os serviços ativos, mas em **escala menor** (ex.: 1 instância em vez de 10)
- Em caso de desastre, escalar rapidamente (Auto Scaling)

**Diferença do Pilot Light:** no Warm Standby, a **aplicação já está rodando** (não só o banco).

**Cenário SAA:**
> "Todos os componentes rodando em escala menor, failover em minutos" → **Warm Standby**

### 4. Multi-Site / Active-Active

**RPO:** tempo real (zero) | **RTO:** tempo real (zero) | **Custo:** mais alto

- Ambiente **completo e em escala total** em 2+ Regiões
- Tráfego distribuído entre Regiões (Route 53 weighted/latency routing)
- Em caso de falha de uma Região, a outra absorve todo o tráfego

**Componentes:**
- Aurora Global Database (replicação < 1 segundo)
- DynamoDB Global Tables
- Route 53 health checks + failover
- CloudFront com múltiplas origens

**Cenário SAA:**
> "Zero downtime, zero data loss, custo não é prioridade" → **Multi-Site Active-Active**

---

## Comparação das Estratégias

| Estratégia | RPO | RTO | Custo | Complexidade |
|---|---|---|---|---|
| Backup & Restore | Horas | Horas | $ | Baixa |
| Pilot Light | Minutos | 10s de min | $$ | Média |
| Warm Standby | Minutos | Minutos | $$$ | Média-Alta |
| Multi-Site Active-Active | ~Zero | ~Zero | $$$$ | Alta |

```mermaid
graph TB
    subgraph "1. Backup & Restore 💰$"
        BR_P["🟢 Região Primária<br/>Tudo rodando"] -->|"Snapshots / S3 CRR"| BR_D["⚪ Região DR<br/>Nada rodando<br/>Restaurar do backup"]
    end

    subgraph "2. Pilot Light 💰$$"
        PL_P["🟢 Região Primária<br/>Tudo rodando"] -->|"Replicação contínua"| PL_D["🟡 Região DR<br/>Apenas DB rodando<br/>App desligada"]
    end

    subgraph "3. Warm Standby 💰$$$"
        WS_P["🟢 Região Primária<br/>Escala total"] -->|"Replicação"| WS_D["🟠 Região DR<br/>Tudo rodando<br/>Escala reduzida"]
    end

    subgraph "4. Active-Active 💰$$$$"
        AA_P["🟢 Região 1<br/>Escala total"] <-->|"Replicação bidirecional"| AA_D["🟢 Região 2<br/>Escala total"]
    end
```

---

## Serviços AWS para Alta Disponibilidade

### Multi-AZ (dentro de uma Região)

| Serviço | Como funciona Multi-AZ |
|---|---|
| **EC2 + ALB** | Auto Scaling Group em múltiplas AZs + ALB distribui tráfego |
| **RDS Multi-AZ** | Réplica standby síncrona em outra AZ, failover automático |
| **Aurora** | 6 cópias em 3 AZs, failover em < 30 segundos |
| **EFS** | Multi-AZ por padrão |
| **S3** | Multi-AZ por padrão (exceto One Zone-IA) |
| **DynamoDB** | Multi-AZ por padrão (3 AZs) |
| **ElastiCache** | Multi-AZ com replica (Redis) |

### Multi-Region (entre Regiões)

| Serviço | Recurso Multi-Region |
|---|---|
| **Aurora Global Database** | Replicação cross-region < 1s, failover < 1 min |
| **DynamoDB Global Tables** | Replicação active-active entre Regiões |
| **S3 Cross-Region Replication** | Replicação assíncrona para outra Região |
| **RDS Cross-Region Read Replicas** | Read Replica em outra Região (pode ser promovida) |
| **Route 53** | Failover DNS entre Regiões |
| **CloudFront** | CDN global com múltiplas origens |
| **Global Accelerator** | Rede anycast com failover entre Regiões |

---

## Route 53 para Failover

### Health Checks

Route 53 monitora endpoints e roteia tráfego apenas para recursos **saudáveis**.

**Tipos:**
- **Endpoint** — monitora IP/domínio (HTTP, HTTPS, TCP)
- **Calculated** — combina resultados de múltiplos health checks (AND/OR)
- **CloudWatch Alarm** — baseia o health check em um alarme do CloudWatch

### Failover Routing Policy

```mermaid
graph TD
    USER["👤 Usuário"] --> R53["🌐 Route 53"]
    R53 -->|"Health Check ✅"| PRIMARY["🟢 Primário<br/>us-east-1<br/>ALB + ASG + Aurora"]
    R53 -->|"Failover<br/>(quando primário ❌)"| SECONDARY["🟡 Secundário<br/>eu-west-1<br/>Aurora Global + ASG"]
    HC["❤️ Health Check"] -->|"Monitora"| PRIMARY
```

**Cenário SAA:**
> "Failover automático entre Regiões" → Route 53 Failover Routing + Health Checks

---

## Cenários clássicos SAA — HA/DR

| Cenário | Solução |
|---|---|
| DR mais barato possível | Backup & Restore |
| Banco sincronizado, app desligada em DR | Pilot Light |
| Tudo rodando em escala menor em DR | Warm Standby |
| Zero downtime entre Regiões | Multi-Site Active-Active |
| Failover automático de DNS | Route 53 Failover + Health Checks |
| Banco relacional multi-region | Aurora Global Database |
| NoSQL active-active multi-region | DynamoDB Global Tables |
| RTO < 30s para banco relacional | Aurora Multi-AZ |
| App web HA em uma Região | ALB + ASG multi-AZ + RDS Multi-AZ |
