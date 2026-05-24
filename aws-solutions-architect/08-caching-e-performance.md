# 08. Caching e Performance

> **Base no Practitioner:** `../aws-practitioner/05-rede.md` (CloudFront) e `../aws-practitioner/07-bancos-de-dados.md` (ElastiCache)
> Aqui: CloudFront avançado, estratégias de cache, otimização de performance, Global Accelerator vs CloudFront.

---

## CloudFront — Configuração Avançada

### Origins

| Origin | Quando usar |
|---|---|
| **S3 Bucket** | Conteúdo estático (HTML, CSS, JS, imagens) |
| **S3 Website Endpoint** | Site estático com redirecionamentos |
| **ALB / EC2** | Conteúdo dinâmico |
| **MediaStore / MediaPackage** | Streaming de vídeo |
| **Custom HTTP Origin** | Qualquer servidor HTTP externo |

### Origin Access Control (OAC) — substitui OAI

Permite que **apenas o CloudFront** acesse o bucket S3 (bloqueia acesso direto).

- **OAC** (recomendado) — suporta SSE-KMS, S3 em todas as Regiões
- **OAI** (legado) — Origin Access Identity, sendo substituído pelo OAC

**Configuração:**
1. Criar distribuição CloudFront com S3 origin
2. Criar OAC e associar à distribuição
3. Atualizar bucket policy para permitir apenas o OAC
4. Bloquear acesso público ao bucket

### Cache Behaviors

Regras que definem **como** CloudFront trata diferentes tipos de requisição.

- Baseado em **path pattern** (ex.: `/api/*`, `/images/*`, `*.js`)
- Cada behavior pode ter: origin diferente, TTL diferente, protocolo diferente
- **Default behavior** (`*`) — catch-all para requisições sem match

### Cache Policy vs Origin Request Policy

| Tipo | O que controla |
|---|---|
| **Cache Policy** | Quais headers/cookies/query strings fazem parte da **cache key** |
| **Origin Request Policy** | Quais headers/cookies/query strings são **encaminhados** para a origin |

**Regra:** quanto mais itens na cache key, menor o cache hit ratio.

### Invalidation

Forçar remoção de objetos do cache antes do TTL expirar.

- Pode invalidar por path: `/images/*`, `/index.html`
- **Custa por invalidação** — alternativa: usar **versionamento no nome** (`style-v2.css`)

### Signed URLs e Signed Cookies

Controle de acesso a conteúdo privado no CloudFront.

| Tipo | Quando usar |
|---|---|
| **Signed URL** | Acesso a **um arquivo** específico |
| **Signed Cookies** | Acesso a **múltiplos arquivos** (ex.: área de membros, vídeos) |

**Diferença de Presigned URL do S3:**
- **S3 Presigned URL** → acesso direto ao S3 (sem CDN)
- **CloudFront Signed URL** → acesso via CDN (com cache, performance global)

**Cenário SAA:**
> "Conteúdo pago acessível apenas para assinantes, com CDN" → **CloudFront Signed Cookies**
> "Link temporário para um arquivo via CDN" → **CloudFront Signed URL**

---

## CloudFront vs Global Accelerator

| Aspecto | CloudFront | Global Accelerator |
|---|---|---|
| Tipo | CDN (cache de conteúdo) | Rede (otimização de rota) |
| Cache | Sim | Não |
| Protocolo | HTTP/HTTPS | TCP/UDP qualquer |
| IPs | Domínio (d123.cloudfront.net) | 2 IPs estáticos anycast |
| Ideal para | Conteúdo estático/dinâmico HTTP | Apps TCP/UDP, gaming, IoT, VoIP |
| DDoS | Shield Standard incluso | Shield Standard incluso |

**Cenário SAA:**
> "Melhorar performance de site web global" → **CloudFront**
> "Melhorar performance de aplicação TCP (não HTTP) globalmente" → **Global Accelerator**
> "Preciso de IP estático global" → **Global Accelerator**
> "Failover rápido entre Regiões com health check" → **Global Accelerator**

---

## Estratégias de Cache — Onde Cachear

```
Usuário
  ↓
CloudFront (cache de conteúdo HTTP) ← TTL em segundos/horas
  ↓
API Gateway (cache de resposta API) ← TTL 0-3600s
  ↓
Application (in-process cache) ← variável
  ↓
ElastiCache / DAX (cache de dados) ← TTL configurável
  ↓
Banco de Dados (source of truth)
```

**Cada camada de cache reduz a carga na camada seguinte.**

```mermaid
graph TD
    USER["👤 Usuário"] --> CF["☁️ CloudFront<br/>Cache HTTP na Edge"]
    CF --> APIGW["🔀 API Gateway<br/>Cache de resposta API"]
    APIGW --> APP["🖥️ Aplicação"]
    APP --> EC["💨 ElastiCache / DAX<br/>Cache de dados"]
    EC --> DB["🗄️ Banco de Dados<br/>Source of truth"]

    CF -.->|"Cache HIT = não chega aqui"| APIGW
    APIGW -.->|"Cache HIT = não chega aqui"| APP
    EC -.->|"Cache HIT = não chega aqui"| DB

    style CF fill:#e8f5e9
    style EC fill:#e8f5e9
```

### Quando cachear onde

| Camada | O que cachear | Serviço |
|---|---|---|
| Edge (CDN) | Assets estáticos, respostas HTTP | CloudFront |
| API | Respostas de API que não mudam frequentemente | API Gateway Cache |
| Dados | Queries frequentes ao banco | ElastiCache |
| DynamoDB | Leituras hot-key | DAX |
| DNS | Resolução DNS | Route 53 TTL |

---

## ElastiCache — Redis vs Memcached

| Aspecto | Redis | Memcached |
|---|---|---|
| Persistência | Sim (AOF, RDB) | Não |
| Replicação | Sim (Read Replicas) | Não |
| Multi-AZ | Sim (failover automático) | Não |
| Tipos de dados | Strings, hashes, lists, sets, sorted sets | Strings apenas |
| Pub/Sub | Sim | Não |
| Lua scripting | Sim | Não |
| Multi-threaded | Não (single-threaded) | Sim |
| Partitioning | Cluster Mode | Sim (auto-discovery) |

**Regra simples:**
- **Redis** — se precisa de qualquer funcionalidade avançada (HA, persistência, tipos de dados)
- **Memcached** — se precisa apenas de cache simples com multi-threading

**Cenário SAA:**
> "Cache de sessão com alta disponibilidade" → **ElastiCache Redis Multi-AZ**
> "Leaderboard em tempo real" → **ElastiCache Redis Sorted Sets**
> "Cache simples distribuído" → **Memcached**

---

## S3 Performance (revisão arquitetural)

| Técnica | Quando usar |
|---|---|
| **Multi-Part Upload** | Arquivos > 100 MB |
| **S3 Transfer Acceleration** | Upload cross-continent |
| **Byte-Range Fetches** | Download paralelo / parcial |
| **Prefixos distribuídos** | Alto throughput (3.500 PUT / 5.500 GET por prefixo/s) |
| **CloudFront na frente do S3** | Leitura global com cache |
| **S3 Bucket Keys** | Reduzir throttling de KMS |

---

## RDS Proxy

Proxy totalmente gerenciado para **connection pooling** de bancos RDS e Aurora.

**Problema que resolve:** muitas conexões simultâneas (ex.: Lambda → RDS) esgotam as conexões do banco.

**Benefícios:**
- Pool de conexões — reutiliza conexões ao banco
- Reduz failover time em até **66%** (mantém conexões ativas durante failover)
- Impõe **IAM Authentication** para o banco
- Suporta: MySQL, PostgreSQL, MariaDB, SQL Server

```mermaid
graph LR
    subgraph "Sem RDS Proxy ❌"
        L1["⚡ Lambda 1"] --> RDS1["🗄️ RDS"]
        L2["⚡ Lambda 2"] --> RDS1
        L3["⚡ Lambda 3"] --> RDS1
        L4["⚡ Lambda N..."] --> RDS1
        BOOM["💥 Connection Exhaustion!"]
    end

    subgraph "Com RDS Proxy ✅"
        LA["⚡ Lambda 1"] --> PROXY["🔀 RDS Proxy<br/>Connection Pool"]
        LB["⚡ Lambda 2"] --> PROXY
        LC["⚡ Lambda 3"] --> PROXY
        LD["⚡ Lambda N..."] --> PROXY
        PROXY -->|"Poucas conexões<br/>reutilizadas"| RDS2["🗄️ RDS"]
    end
```

**Cenário SAA:**
> "Muitas funções Lambda abrindo conexões ao RDS" → **RDS Proxy**
> "Reduzir tempo de failover do RDS" → **RDS Proxy**

---

## Cenários clássicos SAA — Performance

| Cenário | Solução |
|---|---|
| Site global com conteúdo estático | CloudFront + S3 + OAC |
| API com respostas cacheáveis | API Gateway Cache |
| Reduzir carga de leitura no RDS | ElastiCache Redis |
| Reduzir latência DynamoDB para μs | DAX |
| Muitas Lambdas → RDS (connection exhaustion) | RDS Proxy |
| App TCP/UDP global com IP fixo | Global Accelerator |
| Conteúdo pago via CDN | CloudFront Signed Cookies |
| Upload grande cross-continent | S3 Transfer Acceleration |
| Cache de sessão com HA | ElastiCache Redis Multi-AZ |
