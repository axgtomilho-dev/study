# 06. Serverless em Profundidade

> **Base no Practitioner:** `../aws-practitioner/03-computacao.md` (Lambda) e `../aws-practitioner/09-integracao-e-mensageria.md` (Step Functions)
> Aqui: API Gateway, Lambda avançado, DynamoDB Streams, SAM, padrões serverless para o SAA.

---

## Amazon API Gateway

Serviço totalmente gerenciado para criar, publicar e gerenciar **APIs** (REST, HTTP, WebSocket).

### Tipos de API

| Tipo | Descrição | Quando usar |
|---|---|---|
| **REST API** | Funcionalidades completas (caching, throttling, WAF, API keys) | APIs corporativas |
| **HTTP API** | Mais simples e barato (~70% mais barato), menor latência | APIs simples, proxy para Lambda |
| **WebSocket API** | Comunicação bidirecional em tempo real | Chat, dashboards live, gaming |

### Funcionalidades importantes

- **Throttling** — limita requisições (padrão: 10.000 req/s por conta por Região)
- **Caching** — cache de respostas no API Gateway (0.5 a 237 GB, TTL configurável)
- **Stages** — ambientes (dev, staging, prod) com configurações independentes
- **Usage Plans + API Keys** — controle de acesso e quotas por cliente
- **Request/Response Transformation** — modificar payload antes de encaminhar
- **Authorizers:**
  - **Lambda Authorizer** — função Lambda customizada para validar tokens
  - **Cognito User Pools** — autenticação integrada com Cognito
  - **IAM** — para chamadas internas AWS (SigV4)

### Integrações

| Tipo | Descrição |
|---|---|
| **Lambda Proxy** | Encaminha tudo para Lambda (mais comum) |
| **Lambda Custom** | Transforma request/response antes da Lambda |
| **HTTP Proxy** | Encaminha para endpoint HTTP externo |
| **AWS Service** | Integração direta com serviços AWS (SQS, Step Functions, DynamoDB) |
| **Mock** | Resposta fixa sem backend |

**Cenário SAA:**
> "API REST com autenticação e rate limiting" → **API Gateway REST API**
> "API simples e barata como frontend para Lambda" → **API Gateway HTTP API**
> "Enviar mensagem para SQS sem Lambda no meio" → **API Gateway → AWS Service Integration → SQS**

---

## Lambda Avançado

### Limites importantes

| Limite | Valor |
|---|---|
| Timeout máximo | **15 minutos** |
| Memória | 128 MB a **10 GB** |
| Concorrência padrão por conta | **1.000** (pode solicitar aumento) |
| Tamanho do pacote (zip) | 50 MB (upload direto) / 250 MB (descompactado) |
| `/tmp` storage | **10 GB** |
| Variáveis de ambiente | 4 KB total |

### Concorrência

- **Unreserved** — compartilhada entre todas as funções da conta
- **Reserved Concurrency** — reserva N execuções para uma função específica (também funciona como limite)
- **Provisioned Concurrency** — mantém N instâncias "aquecidas" (elimina cold start)

### Cold Start

Quando Lambda cria uma nova instância de execução (download do código, init do runtime).

- Impacta principalmente: Java, .NET (runtimes pesados)
- **Mitigações:** Provisioned Concurrency, usar runtimes leves (Python, Node.js), manter pacotes pequenos

### Lambda Layers

Pacotes de código/dependências compartilháveis entre funções.

- Até **5 layers** por função
- Cada layer até 250 MB (descompactado)
- Ideal para: bibliotecas comuns, SDKs customizados

### Lambda@Edge e CloudFront Functions

| Aspecto | Lambda@Edge | CloudFront Functions |
|---|---|---|
| Executa em | Edge Locations | Edge Locations |
| Runtime | Node.js, Python | JavaScript apenas |
| Tempo máximo | 5-30 segundos | < 1 ms |
| Memória | Até 10 GB | 2 MB |
| Custo | Mais caro | Muito barato |
| Quando usar | Transformações complexas | Manipulações simples de header/URL |

**Cenário SAA:**
> "Adicionar header de segurança em todas as respostas CloudFront" → **CloudFront Functions**
> "Redirecionar usuário baseado em geolocalização com lógica complexa" → **Lambda@Edge**

### Lambda Destinations

Encaminham resultado (sucesso ou falha) da invocação assíncrona para outro serviço.

- **On Success:** SQS, SNS, Lambda, EventBridge
- **On Failure:** SQS, SNS, Lambda, EventBridge (alternativa moderna à DLQ)

---

## DynamoDB Streams

Captura de mudanças (CDC) na tabela DynamoDB em **tempo real**.

**Como funciona:**
- Cada insert, update ou delete gera um registro no stream
- Registros ficam disponíveis por **24 horas**
- Pode conter: apenas keys, nova imagem, imagem antiga, ou ambas

**Integrações:**
- **Lambda Trigger** — processa cada mudança automaticamente
- **Kinesis Data Streams** — para processamento em larga escala

**Cenário SAA:**
> "Quando um item é inserido no DynamoDB, enviar notificação" → **DynamoDB Streams → Lambda → SNS**
> "Replicar mudanças do DynamoDB para ElasticSearch" → **DynamoDB Streams → Lambda → OpenSearch**

---

## Arquitetura Serverless Típica (SAA)

```mermaid
graph TD
    CLIENT["👤 Cliente<br/>Browser/Mobile"] --> CF["☁️ CloudFront"]
    CF --> S3SPA["📦 S3<br/>SPA (React/Angular)"]
    CF --> APIGW["🔀 API Gateway<br/>REST/HTTP"]
    APIGW --> COG["🔐 Cognito<br/>Autenticação"]
    APIGW --> LAM["⚡ Lambda<br/>Lógica de negócio"]
    LAM --> DDB["⚡ DynamoDB"]
    LAM --> S3F["📦 S3 (files)"]
    LAM --> SQS["📬 SQS (async)"]
    SQS --> LAM2["⚡ Lambda Worker"]
    DDB -->|"Streams"| LAM3["⚡ Lambda<br/>Reagir a mudanças"]
    LAM3 --> SNS2["📢 SNS → Email"]

    style CLIENT fill:#e3f2fd
    style LAM fill:#fff3e0
    style LAM2 fill:#fff3e0
    style LAM3 fill:#fff3e0
```

**Componentes tipicamente serverless:**

| Camada | Serviço Serverless |
|---|---|
| CDN / Frontend | CloudFront + S3 |
| API | API Gateway |
| Autenticação | Cognito |
| Compute | Lambda |
| Banco | DynamoDB / Aurora Serverless |
| Mensageria | SQS, SNS, EventBridge |
| Orquestração | Step Functions |
| Armazenamento | S3 |

---

## AWS SAM (Serverless Application Model)

Framework para definir e deployar aplicações serverless usando CloudFormation estendido.

- Template YAML simplificado (`AWS::Serverless::Function`, `AWS::Serverless::Api`)
- CLI para build, test local e deploy (`sam build`, `sam local invoke`, `sam deploy`)
- Gera templates CloudFormation por baixo

**Na prova:** SAM aparece como opção para "framework de deploy serverless". Não é cobrado em profundidade no SAA.

---

## Cenários clássicos SAA — Serverless

| Cenário | Solução |
|---|---|
| API REST com autenticação | API Gateway + Cognito + Lambda |
| SPA com backend serverless | CloudFront + S3 + API Gateway + Lambda |
| Eliminar cold start | Provisioned Concurrency |
| Processamento > 15 min | Não usar Lambda → ECS Fargate ou Step Functions com múltiplas Lambdas |
| Reagir a mudanças no DynamoDB | DynamoDB Streams + Lambda |
| Manipular headers no CloudFront | CloudFront Functions (simples) ou Lambda@Edge (complexo) |
| API Gateway → SQS sem Lambda | AWS Service Integration |
| Limitar tráfego na API | API Gateway throttling + Usage Plans |
| Upload de arquivo grande via API | Presigned URL para S3 (não passar pela Lambda) |
