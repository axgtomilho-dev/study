# 03. S3 Avançado

> **Base no Practitioner:** `../aws-practitioner/06-armazenamento.md`
> Aqui: Presigned URLs, replicação, event notifications, object lock, access points, performance e cenários de design.

---

## Presigned URLs

URLs temporárias que concedem acesso a um objeto S3 **sem precisar de credenciais AWS**.

- Geradas pelo dono do objeto com tempo de expiração configurável
- Quem acessar a URL herda as **permissões de quem gerou**
- Suporta upload (PUT) e download (GET)
- Padrão de expiração: até 12 horas (CLI) ou 7 dias (SDK)

```mermaid
sequenceDiagram
    participant U as 👤 Usuário
    participant APP as 🖥️ App Server
    participant S3 as 📦 S3

    Note over U,S3: Presigned URL (GET) - Download
    U->>APP: Solicita acesso ao arquivo
    APP->>S3: Gera Presigned URL (expira em 1h)
    S3-->>APP: URL assinada
    APP-->>U: Retorna URL
    U->>S3: GET direto no S3 (sem credenciais)
    S3-->>U: Arquivo

    Note over U,S3: Presigned URL (PUT) - Upload
    U->>APP: Solicita upload
    APP->>S3: Gera Presigned URL (PUT)
    S3-->>APP: URL assinada
    APP-->>U: Retorna URL
    U->>S3: PUT direto no S3 (sem passar pelo server)
```

**Cenário SAA:**
> "Permitir que usuário não-AWS baixe um arquivo privado do S3 por tempo limitado" → **Presigned URL (GET)**
> "Permitir upload direto para S3 sem passar pelo servidor" → **Presigned URL (PUT)**

---

## S3 Event Notifications

Dispara ações automaticamente quando **eventos** acontecem no bucket.

**Eventos suportados:** `s3:ObjectCreated:*`, `s3:ObjectRemoved:*`, `s3:ObjectRestore:*`, etc.

**Destinos:**

| Destino | Quando usar |
|---|---|
| **Lambda** | Processar o objeto (thumbnail, validação) |
| **SQS** | Enfileirar para processamento assíncrono |
| **SNS** | Notificar múltiplos consumidores |
| **EventBridge** | Roteamento avançado, filtros, múltiplos destinos |

**EventBridge como destino (recomendado):**
- Filtros avançados por metadados (tamanho, nome, prefixo)
- Fan-out para múltiplos destinos com regras diferentes
- Archive e replay de eventos

**Cenário SAA:**
> "Gerar thumbnail automaticamente quando imagem é enviada ao S3" → S3 Event → **Lambda**
> "Processar uploads de forma desacoplada" → S3 Event → **SQS** → processador

---

## S3 Replication

### Cross-Region Replication (CRR)

Replica objetos para um bucket em **outra Região**.

- **Quando usar:** compliance (dados em múltiplas geografias), disaster recovery, menor latência para usuários remotos

### Same-Region Replication (SRR)

Replica objetos para um bucket na **mesma Região**.

- **Quando usar:** agregar logs de múltiplas contas, replicação entre ambientes (prod/dev)

**Regras importantes para a prova:**

- **Versionamento** deve estar habilitado em source E destination
- Pode replicar entre contas diferentes
- Replicação é **assíncrona**
- **Não é retroativa** — somente objetos novos após ativar. Use **S3 Batch Replication** para existentes
- Delete markers **não são replicados** por padrão (pode habilitar)
- Não há replicação em cadeia (A→B→C: objetos de A **não** chegam em C)

---

## S3 Lifecycle Rules

Automatizam a transição e expiração de objetos entre classes de armazenamento.

**Tipos de ação:**

| Ação | Descrição |
|---|---|
| **Transition** | Mover para outra classe após N dias |
| **Expiration** | Deletar objetos após N dias |
| **NoncurrentVersion Transition** | Mover versões antigas |
| **NoncurrentVersion Expiration** | Deletar versões antigas |

**Restrições de transição (ordem):**

```
Standard → Standard-IA → Intelligent-Tiering → One Zone-IA
    ↓            ↓              ↓                    ↓
Glacier Instant → Glacier Flexible → Glacier Deep Archive
```

- Mínimo de **30 dias** em Standard antes de transição para IA
- Objetos menores que **128 KB** não são movidos para IA (overhead de custo)

```mermaid
graph LR
    subgraph "Lifecycle Rule: Logs"
        D0["📄 Upload<br/>Dia 0"] -->|"30 dias"| STD_IA["S3 Standard-IA"]
        STD_IA -->|"60 dias"| GLAC["Glacier Flexible"]
        GLAC -->|"275 dias"| DEL["🗑️ Expire<br/>Dia 365"]
    end

    style D0 fill:#4caf50,color:#fff
    style STD_IA fill:#ff9800,color:#fff
    style GLAC fill:#2196f3,color:#fff
    style DEL fill:#f44336,color:#fff
```

**Cenário SAA:**
> "Logs acessados nos primeiros 30 dias, raramente depois, deletar após 1 ano" →
> Standard (0-30d) → Standard-IA (30-90d) → Glacier (90-365d) → Expire (365d)

---

## S3 Object Lock e Glacier Vault Lock

### S3 Object Lock

Impede que objetos sejam **deletados ou sobrescritos** por um período definido. Modelo WORM (Write Once Read Many).

**Modos:**

| Modo | Descrição |
|---|---|
| **Governance** | Usuários com permissão especial podem remover o lock |
| **Compliance** | **Ninguém** pode remover o lock (nem o root), até expirar |

**Tipos de retenção:**

- **Retention Period** — protege por N dias/anos
- **Legal Hold** — protege indefinidamente até ser removido (sem prazo)

### Glacier Vault Lock

Equivalente ao Object Lock, mas para **Glacier Vaults**. Uma vez definida, a política **não pode ser alterada**.

**Cenário SAA:**
> "Requisito regulatório: dados não podem ser alterados/deletados por 7 anos" → **S3 Object Lock (Compliance Mode)**
> "Impedir exclusão durante investigação legal" → **Legal Hold**

---

## S3 Access Points

Simplificam o gerenciamento de acesso para buckets compartilhados com **múltiplos casos de uso**.

- Cada Access Point tem seu próprio **ARN, DNS e política de acesso**
- Pode restringir acesso por **VPC** (VPC-only Access Point)
- Evita bucket policies gigantes e complexas

**Exemplo:**
```
Bucket "data-lake"
├── Access Point "finance" → /finance/* (apenas equipe financeira)
├── Access Point "analytics" → /raw/* (apenas time de dados)
└── Access Point "vpc-only" → restringe acesso à VPC específica
```

**Cenário SAA:**
> "Bucket compartilhado entre múltiplos times com políticas diferentes" → **S3 Access Points**

---

## S3 Performance

### Baseline

- **3.500 PUT/POST/DELETE** e **5.500 GET** por segundo **por prefixo**
- Distribuir objetos entre prefixos aumenta throughput linearmente

### Multi-Part Upload

- **Obrigatório** para objetos acima de **5 GB**
- **Recomendado** acima de **100 MB**
- Upload paralelo de partes — mais rápido e resiliente

### S3 Transfer Acceleration

- Usa **Edge Locations** para acelerar uploads de longa distância
- Cliente envia para Edge Location mais próxima → AWS backbone → Região do bucket

### S3 Byte-Range Fetches

- Download paralelo de partes específicas do arquivo
- Pode baixar apenas os primeiros bytes (ex.: header de um arquivo)

**Cenário SAA:**
> "Upload de arquivos grandes de outro continente" → **S3 Transfer Acceleration + Multi-Part Upload**
> "Melhorar throughput de leitura do S3" → distribuir por prefixos + Byte-Range Fetches

---

## S3 Encryption (detalhado)

| Tipo | Chave gerenciada por | Cabeçalho |
|---|---|---|
| **SSE-S3** | AWS (padrão) | `x-amz-server-side-encryption: AES256` |
| **SSE-KMS** | AWS KMS (auditável, controle de acesso à chave) | `x-amz-server-side-encryption: aws:kms` |
| **SSE-C** | Cliente (envia a chave em cada request) | Chave no header HTTPS |
| **Client-Side** | Cliente criptografa antes do upload | N/A |

**SSE-KMS:** cuidado com **throttling** — cada operação consome quota do KMS (5.500-30.000 req/s por Região). Se o throughput for alto, considere **S3 Bucket Keys** para reduzir chamadas ao KMS.

**Cenário SAA:**
> "Criptografia com auditoria de uso da chave" → **SSE-KMS**
> "Criptografia sem preocupação de gerenciamento" → **SSE-S3** (padrão)
> "Cliente controla a chave e ela nunca é armazenada na AWS" → **SSE-C**

---

## Cenários clássicos SAA — S3

| Cenário | Solução |
|---|---|
| Compartilhar arquivo privado temporariamente | Presigned URL |
| Processar upload automaticamente | S3 Event → Lambda |
| DR com dados em outra Região | Cross-Region Replication |
| Dados imutáveis por requisito legal | Object Lock (Compliance) |
| Bucket compartilhado entre times | S3 Access Points |
| Upload grande de outro continente | Transfer Acceleration + Multi-Part |
| Criptografia com auditoria | SSE-KMS |
| KMS throttling em alto throughput | S3 Bucket Keys |
