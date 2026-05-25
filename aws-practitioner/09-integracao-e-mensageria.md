# 9. Integração e Mensageria

## Mensageria

### Amazon SQS (Simple Queue Service)

Serviço de **filas de mensagens** totalmente gerenciado. Desacopla componentes de aplicações distribuídas.

**Pontos-chave para a prova:**

- **Modelo pull** — o consumidor busca (poll) as mensagens na fila
- Mensagens ficam na fila até serem processadas e deletadas
- **Escala automaticamente** — de 1 a bilhões de mensagens
- Garante que a mensagem seja entregue **pelo menos uma vez**

**Dois tipos de fila:**

| Tipo | Característica | Quando usar |
|---|---|---|
| **Standard** | Entrega pelo menos uma vez, ordem não garantida, throughput ilimitado | Maioria dos casos |
| **FIFO** | Entrega exatamente uma vez, ordem garantida, até 300 msg/s | Quando a ordem importa |

**Conceitos importantes:**

- **Visibility Timeout** — período em que a mensagem fica "invisível" após ser lida (evita processamento duplicado)
- **Dead Letter Queue (DLQ)** — fila para mensagens que falharam múltiplas vezes
- **Long Polling** — reduz custos esperando até a mensagem chegar (vs. polling vazio)

**Na prova:** "desacoplar componentes" ou "fila de mensagens" = SQS.

### Amazon SNS (Simple Notification Service)

Serviço de **notificações pub/sub** (publish/subscribe). Um publicador envia mensagem para um tópico, e todos os assinantes recebem.

**Pontos-chave para a prova:**

- **Modelo push** — a mensagem é enviada automaticamente aos assinantes
- Um tópico pode ter **múltiplos assinantes** de tipos diferentes
- Assinantes possíveis: SQS, Lambda, HTTP/HTTPS, e-mail, SMS

**Na prova:** "enviar notificação para múltiplos destinos" ou "pub/sub" = SNS.

### SQS vs SNS — diferença fundamental

| Aspecto | SQS | SNS |
|---|---|---|
| Modelo | Pull (consumidor busca) | Push (envia aos assinantes) |
| Destinos | 1 consumidor por mensagem | Múltiplos assinantes |
| Padrão | Fila (queue) | Pub/Sub (tópico) |
| Persistência | Mensagem fica na fila | Entrega imediata |

**Padrão comum:** SNS + SQS juntos (fan-out) — SNS distribui para múltiplas filas SQS, cada uma processada por um serviço diferente.

```mermaid
graph LR
    subgraph "SQS - Fila (Pull)"
        P1["Produtor"] -->|"Envia"| Q["📬 SQS Queue"]
        Q -->|"Poll"| C1["Consumidor"]
    end

    subgraph "SNS - Pub/Sub (Push)"
        P2["Publicador"] -->|"Publica"| T["📢 SNS Topic"]
        T -->|"Push"| S1["📧 Email"]
        T -->|"Push"| S2["⚡ Lambda"]
        T -->|"Push"| S3["📬 SQS"]
    end
```

```mermaid
graph TD
    subgraph "Fan-Out Pattern: SNS + SQS"
        EVT["📦 S3 Upload"] --> SNS["📢 SNS Topic"]
        SNS --> Q1["📬 SQS: Processar imagem"]
        SNS --> Q2["📬 SQS: Indexar"]
        SNS --> Q3["📬 SQS: Notificar"]
        Q1 --> L1["⚡ Lambda"]
        Q2 --> L2["⚡ Lambda"]
        Q3 --> L3["⚡ Lambda"]
    end
```

### Amazon MQ

Serviço gerenciado de **message broker** compatível com **Apache ActiveMQ e RabbitMQ**.

**Na prova:** "migrar aplicação que usa ActiveMQ/RabbitMQ" = Amazon MQ. Para novas aplicações, prefira SQS/SNS.

---

## Integração

### AWS Step Functions

Serviço para orquestrar **workflows** (fluxos de trabalho) como máquinas de estado visuais. Coordena múltiplos serviços AWS em sequência ou em paralelo.

**Pontos-chave para a prova:**

- Define workflows com estados: Task, Choice, Parallel, Wait, Succeed, Fail
- Integra-se com Lambda, ECS, SNS, SQS, DynamoDB e mais
- Tratamento de erros e retries automáticos
- Visualização gráfica do fluxo

**Na prova:** "orquestrar múltiplas funções Lambda" ou "workflow com decisões" = Step Functions.

### Amazon EventBridge

Barramento de **eventos serverless** que conecta aplicações usando eventos. Antigo CloudWatch Events.

**Pontos-chave para a prova:**

- **Event Bus** — recebe eventos de fontes AWS, SaaS e aplicações customizadas
- **Regras** — filtram eventos e direcionam para destinos (Lambda, SQS, Step Functions etc.)
- **Schemas** — define a estrutura dos eventos
- Ideal para: arquiteturas orientadas a eventos, integração com SaaS

**Na prova:** "reagir a eventos" ou "arquitetura orientada a eventos" = EventBridge.

### Amazon SES (Simple Email Service)

Serviço de **envio de e-mails** em escala. Para e-mails transacionais, marketing e notificações.

**Pontos-chave para a prova:**

- Envio e recebimento de e-mails
- Escala para bilhões de e-mails
- Integra-se com Lambda para processar e-mails recebidos

**Na prova:** "enviar e-mails em escala" = SES. Diferente do SNS que envia notificações (SMS, push, e-mail simples).

### Amazon AppFlow

Serviço de **integração de dados** entre aplicações SaaS (Salesforce, SAP, Slack, ServiceNow, Google Analytics) e serviços AWS (S3, Redshift, EventBridge).

- Transferência segura sem código
- Fluxos agendados ou orientados a eventos
- Transformações básicas de dados

**Na prova:** "integrar dados entre SaaS e AWS" = AppFlow.

### AWS AppSync

Serviço gerenciado para criar APIs **GraphQL** e Pub/Sub em tempo real.

- Integra-se com DynamoDB, Lambda, Aurora e outras fontes
- Sincronização de dados em tempo real para apps mobile/web
- Suporta acesso offline com sincronização automática

**Na prova:** "API GraphQL gerenciada" = AppSync.

---

## Como os serviços se complementam

```mermaid
graph TD
    EVT["📦 Evento<br/>(upload S3, mudança EC2)"] --> EB["🔀 EventBridge<br/>Detecta e roteia"]
    EB --> SF["🔄 Step Functions<br/>Orquestra workflow"]
    SF --> L["⚡ Lambda<br/>Processa"]
    SF --> SQS["📬 SQS<br/>Enfileira"]
    SF --> SNS["📢 SNS<br/>Notifica"]
    SQS --> L2["⚡ Lambda Worker"]
    SNS --> EMAIL["📧 Email"]
    SNS --> SMS["📱 SMS"]
```

---

## Resumo rápido para a prova

| Pergunta | Serviço |
|---|---|
| Fila de mensagens (pull, desacoplamento) | SQS |
| Notificação pub/sub (push, múltiplos destinos) | SNS |
| Migrar app que usa ActiveMQ/RabbitMQ | Amazon MQ |
| Orquestrar workflows / coordenar serviços | Step Functions |
| Barramento de eventos serverless | EventBridge |
| Envio de e-mails em escala | SES |
| Fan-out (1 evento → múltiplas filas) | SNS + SQS |
| Integrar dados entre SaaS e AWS | AppFlow |
| API GraphQL gerenciada | AppSync |
