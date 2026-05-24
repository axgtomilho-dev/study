# 05. Arquiteturas Desacopladas

> **Base no Practitioner:** `../aws-practitioner/09-integracao-e-mensageria.md`
> Aqui: padrões de desacoplamento, fan-out, DLQ, idempotência, backpressure e design patterns do SAA.

---

## Por que desacoplar?

Componentes **fortemente acoplados** (chamadas síncronas diretas) criam problemas:
- Se um componente falha, o sistema todo falha
- Não escalam independentemente
- Deploy de um componente afeta os outros

**Desacoplamento** permite que cada componente falhe, escale e evolua **independentemente**.

---

## Padrão: Fila de Processamento (SQS)

```mermaid
graph LR
    PROD["🖥️ Produtor<br/>(Web Server)"] -->|"SendMessage"| SQS["📬 SQS Queue"]
    SQS -->|"ReceiveMessage<br/>(polling)"| CONS["🖥️ Consumidor<br/>(ASG)"]
    SQS -.->|"Queue Depth"| CW["📊 CloudWatch<br/>ApproximateNumberOfMessages"]
    CW -.->|"Escala out/in"| CONS
    SQS -->|"Falhas > N"| DLQ["💀 Dead Letter Queue"]
```

**Como funciona:**
1. Produtor envia mensagens para a fila
2. Consumidores fazem polling e processam
3. Número de mensagens na fila aciona Auto Scaling do consumidor
4. Se o consumidor falha, a mensagem volta para a fila (visibility timeout)

**Visibility Timeout:**
- Período em que a mensagem fica invisível após ser lida
- Se o consumidor não deleta a mensagem antes do timeout, ela reaparece
- **Padrão:** 30 segundos. **Máximo:** 12 horas
- Se o processamento demora mais que o timeout → mensagem processada em duplicata

**Cenário SAA:**
> "Desacoplar frontend do processamento pesado" → **SQS entre os dois**
> "Escalar processamento com base na demanda" → **SQS + ASG baseado em queue depth**

---

## Dead Letter Queue (DLQ)

Fila especial que recebe mensagens que **falharam** repetidamente no processamento.

- Configurada com `maxReceiveCount` — após N tentativas, a mensagem vai para a DLQ
- Permite investigar e reprocessar mensagens com problema
- **Funciona com SQS e SNS**
- **DLQ Redrive** — permite reenviar mensagens da DLQ de volta para a fila original

**Cenário SAA:**
> "Mensagens falhando no processamento não devem ser perdidas" → **DLQ**
> "Investigar por que certas mensagens falham" → **Analisar mensagens na DLQ**

---

## Padrão: Fan-Out (SNS + SQS)

Distribui **um evento para múltiplos consumidores** independentes.

```
Evento (ex.: upload S3)
        ↓
     SNS Topic
    ┌───┼───┐
    ↓   ↓   ↓
   SQS  SQS SQS
   (A)  (B) (C)
    ↓    ↓   ↓
  Email  ML  Audit
```

```mermaid
graph TD
    S3["📦 S3 Upload"] -->|"Event"| SNS["📢 SNS Topic"]
    SNS --> Q1["📬 SQS<br/>Processar Imagem"]
    SNS --> Q2["📬 SQS<br/>Indexar OpenSearch"]
    SNS --> Q3["📬 SQS<br/>Auditoria"]
    Q1 --> L1["⚡ Lambda<br/>Thumbnail"]
    Q2 --> L2["⚡ Lambda<br/>Index"]
    Q3 --> L3["⚡ Lambda<br/>Log"]
    Q1 -.-> DLQ1["💀 DLQ"]
    Q2 -.-> DLQ2["💀 DLQ"]
```

**Por que não enviar direto para múltiplas filas?**
- SNS garante entrega para todos os assinantes
- Adicionar/remover consumidores sem alterar o produtor
- Cada fila SQS pode ter sua própria lógica de retry e DLQ

**Cenário SAA:**
> "Um upload no S3 precisa disparar processamento de imagem, notificação e log de auditoria" → **S3 Event → SNS → múltiplas filas SQS**

---

## Padrão: Request-Response Assíncrono

```
Cliente ──▶ API Gateway ──▶ Lambda ──▶ SQS (request)
                                          ↓
                                     Worker (processa)
                                          ↓
                                     SQS (response) ou callback
```

**Quando usar:** processamento que demora mais do que o timeout do API Gateway (29s) ou Lambda (15min).

---

## SQS FIFO — Cenários Avançados

**Message Group ID:**
- Mensagens com o mesmo Group ID são processadas **em ordem**
- Mensagens com Group IDs diferentes são processadas **em paralelo**
- Permite paralelismo controlado dentro de uma fila FIFO

**Deduplication:**
- **Content-based** — usa hash SHA-256 do corpo da mensagem
- **Message Deduplication ID** — ID explícito fornecido pelo produtor
- Janela de deduplicação: **5 minutos**

**Cenário SAA:**
> "Processar pedidos de cada cliente na ordem, mas clientes em paralelo" → **SQS FIFO com Message Group ID = customer_id**

---

## Padrão: Event-Driven com EventBridge

```
Fontes de eventos
├── AWS Services (EC2 state change, S3, etc.)
├── SaaS (Zendesk, Auth0, Shopify)
└── Custom Apps
        ↓
    EventBridge Bus
        ↓ (Rules + Filters)
    ┌───┼───┬───┐
    ↓   ↓   ↓   ↓
  Lambda SQS Step  SNS
              Fn
```

**Vantagens sobre S3 Events direto:**
- Filtros avançados por qualquer campo do evento (JSON pattern matching)
- Archive e Replay de eventos
- Schema Registry para documentar estrutura dos eventos
- Múltiplos destinos por regra
- Dead Letter Queue por destino

**Cenário SAA:**
> "Reagir a eventos de múltiplas fontes AWS e SaaS com roteamento complexo" → **EventBridge**

---

## Padrão: Orquestração vs Coreografia

### Orquestração (Step Functions)

Um **coordenador central** controla o fluxo.

```
Step Functions
├── Step 1: Validar pedido (Lambda)
├── Step 2: Cobrar (Lambda)
├── Choice: Pagamento aprovado?
│   ├── Sim → Step 3: Reservar estoque (Lambda)
│   └── Não → Step 4: Notificar erro (SNS)
└── Step 5: Enviar confirmação (SES)
```

**Quando usar:** fluxos com decisões, retry, paralelismo e tratamento de erro complexo.

### Coreografia (EventBridge/SNS)

Cada componente reage a **eventos** sem coordenador central.

```
Pedido criado (evento)
├── Serviço de pagamento (reage ao evento)
├── Serviço de estoque (reage ao evento)
└── Serviço de notificação (reage ao evento)
```

**Quando usar:** componentes altamente independentes, sem fluxo sequencial rígido.

**Cenário SAA:**
> "Workflow com decisões e tratamento de erro" → **Step Functions** (orquestração)
> "Serviços independentes reagindo a eventos" → **EventBridge** (coreografia)

---

## Backpressure e Throttling

**Backpressure** acontece quando o consumidor não consegue acompanhar o produtor.

**Soluções:**

| Estratégia | Como |
|---|---|
| **SQS como buffer** | Fila absorve picos, consumidor processa no ritmo dele |
| **API Gateway throttling** | Limita requisições/segundo na entrada |
| **Lambda concurrency limits** | Limita execuções simultâneas |
| **Auto Scaling do consumidor** | Escala consumidores com base no tamanho da fila |

**Cenário SAA:**
> "Picos de tráfego sobrecarregam o banco de dados" → **API Gateway → SQS → Lambda/EC2 processando no ritmo do banco**

---

## Idempotência

Garantir que processar a mesma mensagem **múltiplas vezes** produz o mesmo resultado.

**Por que é importante:** SQS Standard entrega **at-least-once** — mensagens podem ser processadas mais de uma vez.

**Estratégias:**
- Usar um **ID único** por operação e verificar se já foi processado (ex.: DynamoDB conditional write)
- Usar **SQS FIFO** com deduplicação (exatamente uma vez)
- Operações naturalmente idempotentes (ex.: SET em vez de INCREMENT)

---

## Cenários clássicos SAA — Desacoplamento

| Cenário | Solução |
|---|---|
| Desacoplar frontend do backend | SQS entre os dois |
| Um evento → múltiplos processamentos | SNS + SQS (fan-out) |
| Processamento que falha repetidamente | DLQ + alarme |
| Ordem de processamento por grupo | SQS FIFO + Message Group ID |
| Workflow com decisões e retry | Step Functions |
| Picos de tráfego → proteger banco | SQS como buffer |
| Eventos de múltiplas fontes + roteamento | EventBridge |
| Processamento > 15 min | SQS + EC2/ECS (não Lambda) |
