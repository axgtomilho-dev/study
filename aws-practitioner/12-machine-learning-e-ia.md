# 12. Machine Learning e IA

## Serviços de IA Prontos para Uso

Serviços que oferecem funcionalidades de IA/ML **sem necessidade de conhecimento em machine learning**. Basta chamar uma API.

### Amazon Rekognition

Análise de **imagens e vídeos** usando deep learning.

**Funcionalidades:**

- Detecção de objetos e cenas
- Reconhecimento facial (comparação e busca)
- Análise de sentimento facial (feliz, triste, surpreso)
- Detecção de conteúdo impróprio
- Detecção de texto em imagens
- Detecção de equipamentos de proteção (PPE)

**Na prova:** "analisar imagens/vídeos" ou "detecção facial" = Rekognition.

### Amazon Transcribe

Converte **áudio em texto** (speech-to-text) automaticamente.

**Funcionalidades:**

- Transcrição em tempo real e em lote
- Identificação de falantes
- Vocabulário customizado
- Redação automática de PII (informações pessoais)

**Na prova:** "converter áudio em texto" ou "transcrever chamadas" = Transcribe.

### Amazon Textract

Extrai **texto, tabelas e formulários** de documentos escaneados (PDFs, imagens).

**Diferente de OCR simples:**

- Entende a estrutura do documento (tabelas, formulários com campos)
- Extrai pares chave-valor de formulários
- Processa faturas, recibos, documentos de identidade

**Na prova:** "extrair texto de documentos/PDFs" = Textract. "OCR inteligente" = Textract.

### Amazon Comprehend

Serviço de **processamento de linguagem natural (NLP)** que analisa texto.

**Funcionalidades:**

- Análise de sentimento (positivo, negativo, neutro, misto)
- Extração de entidades (nomes, datas, locais)
- Detecção de idioma
- Detecção de tópicos
- Classificação customizada de documentos

**Na prova:** "análise de sentimento" ou "entender o significado de texto" = Comprehend.

### Amazon Personalize

Serviço de **recomendações personalizadas** em tempo real, usando a mesma tecnologia da Amazon.com.

**Casos de uso:**

- Recomendação de produtos
- Personalização de conteúdo
- Re-ranking de resultados de busca

**Na prova:** "sistema de recomendação personalizado" = Personalize.

### Amazon Forecast

Serviço de **previsão de séries temporais** usando machine learning.

**Casos de uso:**

- Previsão de demanda de produtos
- Planejamento de capacidade de recursos
- Previsão financeira

**Na prova:** "prever demanda" ou "forecast de séries temporais" = Forecast.

### Amazon Polly

Converte **texto em fala** (text-to-speech) com vozes naturais.

**Funcionalidades:**

- Múltiplos idiomas e vozes
- Vozes neurais (mais naturais)
- SSML para controlar pronúncia, velocidade, tom
- Gera arquivos de áudio (MP3, OGG)

**Na prova:** "converter texto em áudio/fala" = Polly. (Polly = fala, Transcribe = texto)

### Amazon Lex

Serviço para construir **chatbots e assistentes virtuais** com voz e texto. Mesma tecnologia usada pela **Alexa**.

**Funcionalidades:**

- Reconhecimento de intenção (intents)
- Extração de informações (slots)
- Integra-se com Lambda para lógica de negócio
- Suporta voz e texto

**Na prova:** "criar chatbot" ou "assistente virtual conversacional" = Lex.

### Amazon Translate

Serviço de **tradução de idiomas** por machine learning. Traduz texto entre dezenas de idiomas em tempo real.

**Na prova:** "traduzir texto entre idiomas" = Translate.

### Amazon Kendra

Serviço de **busca inteligente** (enterprise search) que usa NLP para encontrar respostas em documentos internos (S3, SharePoint, bases de conhecimento).

**Na prova:** "busca inteligente em documentos da empresa" = Kendra.

---

## IA Generativa

### Amazon Bedrock

Serviço **totalmente gerenciado** para acessar **modelos de fundação** (foundation models) de IA generativa de empresas como Anthropic (Claude), Meta (Llama), Stability AI, Amazon (Titan) e outros.

- Serverless — sem infraestrutura para gerenciar
- Permite customizar modelos com seus dados (fine-tuning)
- Integra-se com RAG (Retrieval-Augmented Generation) usando Knowledge Bases
- Guardrails para controlar saídas dos modelos

**Na prova:** "IA generativa gerenciada" ou "acessar modelos de fundação" = Bedrock.

### Amazon Q

Assistente de IA generativa da AWS para **empresas e desenvolvedores**.

- **Amazon Q Business** — responde perguntas com base nos dados da empresa (documentos, wikis, etc.)
- **Amazon Q Developer** — assistente de código para desenvolvimento (sugestões, debugging, transformação de código)

**Na prova:** "assistente de IA para desenvolvedores" = Amazon Q Developer. "Assistente de IA para perguntas sobre dados da empresa" = Amazon Q Business.

---

## Plataforma de Machine Learning

### Amazon SageMaker

Plataforma **completa** para desenvolvedores e cientistas de dados construírem, treinarem e implantarem modelos de ML.

**Funcionalidades:**

- **SageMaker Studio** — IDE completa para ML
- **SageMaker Notebooks** — Jupyter notebooks gerenciados
- **Built-in Algorithms** — algoritmos prontos otimizados
- **Training** — treinamento distribuído em escala
- **Hosting** — deploy de modelos com endpoints auto-scaling
- **SageMaker Autopilot** — AutoML (cria modelos automaticamente)
- **SageMaker Ground Truth** — rotulação de dados assistida por ML

**Na prova:** "construir/treinar/implantar modelos ML customizados" = SageMaker. Para IA pronta sem precisar treinar modelos, use os serviços específicos acima.

---

## Como escolher o serviço certo

```mermaid
graph TD
    Q["🤖 Preciso de IA/ML?"] --> TRAIN{"Preciso treinar<br/>meu próprio modelo?"}

    TRAIN -->|"SIM"| SM["🧪 SageMaker<br/>Plataforma ML completa"]

    TRAIN -->|"NÃO - usar IA pronta"| TASK{"Qual tipo de tarefa?"}

    TASK -->|"Imagens/Vídeos"| REK["👁️ Rekognition"]
    TASK -->|"Áudio → Texto"| TRS["🎤 Transcribe"]
    TASK -->|"Texto → Áudio"| POL["🔊 Polly"]
    TASK -->|"OCR / Documentos"| TXT["📄 Textract"]
    TASK -->|"Sentimento / NLP"| CMP["📝 Comprehend"]
    TASK -->|"Chatbot"| LEX["💬 Lex"]
    TASK -->|"Recomendações"| PER["⭐ Personalize"]
    TASK -->|"Previsão temporal"| FOR["📈 Forecast"]
```

---

## Resumo rápido para a prova

| Pergunta | Serviço |
|---|---|
| Analisar imagens e vídeos | Rekognition |
| Converter áudio em texto | Transcribe |
| Converter texto em áudio | Polly |
| Extrair texto de documentos/PDFs | Textract |
| Análise de sentimento de texto | Comprehend |
| Criar chatbot/assistente virtual | Lex |
| Recomendações personalizadas | Personalize |
| Previsão de demanda/séries temporais | Forecast |
| Construir/treinar modelos ML | SageMaker |
| AutoML sem conhecimento profundo | SageMaker Autopilot |
| Traduzir texto entre idiomas | Translate |
| Busca inteligente em documentos internos | Kendra |
| IA generativa (modelos de fundação) | Bedrock |
| Assistente de IA para desenvolvedores | Amazon Q Developer |
