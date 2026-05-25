# 15. Simulado — AWS Cloud Practitioner (CLF-C02)

> 65 questões no estilo da prova real. Cada questão tem 4 alternativas (A-D) e a resposta com explicação está colapsada abaixo.
> Na prova oficial: 65 questões, 90 minutos, ~70% para aprovação.

---

## Domínio 1 — Conceitos de Nuvem

### Questão 1

Uma empresa está considerando migrar para a AWS e quer entender as vantagens financeiras. Qual conceito ajuda a justificar a migração comparando custos on-premises versus nuvem?

A) AWS Pricing Calculator
B) Análise de TCO (Total Cost of Ownership)
C) AWS Cost Explorer
D) AWS Budgets

<details><summary>Ver resposta</summary>

**Resposta: B**

A **análise de TCO** compara o custo total de propriedade entre manter infraestrutura on-premises e usar a nuvem, incluindo custos diretos (servidores, licenças), indiretos (energia, refrigeração, espaço) e operacionais (equipe, manutenção). O Pricing Calculator estima custos na AWS, mas não compara com on-premises. Cost Explorer e Budgets são para gerenciar custos já na nuvem.

</details>

---

### Questão 2

Qual das opções abaixo é uma vantagem da computação em nuvem conforme definida pela AWS?

A) Controle total sobre o hardware físico
B) Aumento da velocidade e agilidade
C) Necessidade de prever capacidade com precisão
D) Custos fixos mensais garantidos

<details><summary>Ver resposta</summary>

**Resposta: B**

"Aumentar a velocidade e agilidade" é uma das 6 vantagens oficiais da nuvem AWS — provisionar recursos em minutos em vez de semanas. A opção A é uma característica de on-premises. A opção C é o oposto — na nuvem, você "para de adivinhar capacidade". A opção D é incorreta pois a nuvem usa modelo pay-as-you-go (variável).

</details>

---

### Questão 3

No Modelo de Responsabilidade Compartilhada da AWS, qual das seguintes é responsabilidade do **cliente**?

A) Manutenção do hardware dos data centers
B) Patching do hipervisor
C) Configuração de Security Groups
D) Segurança física das instalações

<details><summary>Ver resposta</summary>

**Resposta: C**

A configuração de Security Groups é responsabilidade do **cliente** (segurança **NA** nuvem). As opções A, B e D são responsabilidades da AWS (segurança **DA** nuvem — infraestrutura física e hipervisor).

</details>

---

### Questão 4

Qual pilar do AWS Well-Architected Framework se preocupa com a capacidade de um sistema se recuperar de falhas e atender à demanda?

A) Excelência Operacional
B) Segurança
C) Confiabilidade
D) Eficiência de Performance

<details><summary>Ver resposta</summary>

**Resposta: C**

O pilar de **Confiabilidade** trata da capacidade do sistema de se recuperar de falhas, escalar para atender demanda e mitigar interrupções. Excelência Operacional foca em automação e monitoramento. Segurança foca em proteção de dados. Eficiência de Performance foca no uso eficiente de recursos computacionais.

</details>

---

### Questão 5

Uma empresa quer executar serviços AWS dentro do seu próprio data center para atender requisitos de residência de dados. Qual serviço deve usar?

A) AWS Local Zones
B) AWS Wavelength
C) AWS Outposts
D) Amazon CloudFront

<details><summary>Ver resposta</summary>

**Resposta: C**

**AWS Outposts** é hardware AWS instalado fisicamente no data center do cliente, permitindo executar serviços AWS (EC2, S3, RDS) localmente. Local Zones são extensões da Região em cidades. Wavelength é para redes 5G. CloudFront é CDN.

</details>

---

### Questão 6

No AWS Cloud Adoption Framework (CAF), qual perspectiva é focada em treinamento e gestão de mudança organizacional?

A) Negócio (Business)
B) Pessoas (People)
C) Plataforma (Platform)
D) Operações (Operations)

<details><summary>Ver resposta</summary>

**Resposta: B**

A perspectiva de **Pessoas** do CAF foca em gestão de mudança, treinamento, estrutura organizacional e desenvolvimento de habilidades. Negócio foca no alinhamento TI-negócios. Plataforma foca em arquitetura e infraestrutura. Operações foca em monitoramento e gerenciamento de incidentes.

</details>

---

### Questão 7

Qual é a diferença entre **elasticidade** e **agilidade** na nuvem AWS?

A) São a mesma coisa
B) Elasticidade é escalar recursos com a demanda; agilidade é provisionar recursos rapidamente
C) Agilidade é escalar recursos; elasticidade é provisionar rapidamente
D) Elasticidade se refere a custo; agilidade se refere a segurança

<details><summary>Ver resposta</summary>

**Resposta: B**

**Elasticidade** é a capacidade de escalar recursos para cima ou para baixo conforme a demanda (ex.: Auto Scaling). **Agilidade** é a velocidade com que você pode provisionar novos recursos (minutos em vez de semanas). São conceitos diferentes cobrados frequentemente na prova.

</details>

---

## Domínio 2 — Segurança e Conformidade

### Questão 8

Uma empresa precisa garantir que a conta root da AWS esteja protegida. Quais são as duas melhores práticas recomendadas? (Escolha DUAS)

A) Usar a conta root para tarefas diárias de administração
B) Habilitar MFA na conta root
C) Compartilhar credenciais root entre administradores
D) Não usar a conta root para tarefas diárias

<details><summary>Ver resposta</summary>

**Resposta: B e D**

As melhores práticas para proteger a conta root são: **habilitar MFA** e **não usá-la para tarefas diárias**. A conta root deve ser reservada apenas para tarefas que exigem root (como alterar o plano de suporte ou encerrar a conta). Nunca compartilhe credenciais e nunca use root no dia-a-dia.

</details>

---

### Questão 9

Qual serviço AWS detecta automaticamente ameaças e comportamento anômalo analisando logs de CloudTrail, VPC Flow Logs e DNS?

A) Amazon Inspector
B) Amazon Macie
C) Amazon GuardDuty
D) AWS Shield

<details><summary>Ver resposta</summary>

**Resposta: C**

**Amazon GuardDuty** usa machine learning para detectar ameaças analisando CloudTrail, VPC Flow Logs e DNS. Inspector faz scan de vulnerabilidades em EC2/containers. Macie descobre dados sensíveis no S3. Shield protege contra DDoS.

</details>

---

### Questão 10

Uma equipe de segurança precisa investigar a **causa raiz** de um incidente de segurança detectado pelo GuardDuty. Qual serviço deve usar?

A) Amazon Inspector
B) AWS Detective
C) Amazon Macie
D) AWS Config

<details><summary>Ver resposta</summary>

**Resposta: B**

**AWS Detective** ajuda a investigar a causa raiz de problemas de segurança, coletando logs e criando visualizações para análise. Lembre-se: GuardDuty **detecta**, Detective **investiga**. Inspector escaneia vulnerabilidades. Macie descobre dados sensíveis. Config monitora conformidade de configuração.

</details>

---

### Questão 11

Qual é a diferença principal entre AWS Shield Standard e AWS Shield Advanced?

A) Shield Standard é pago e Shield Advanced é gratuito
B) Shield Standard protege contra DDoS na camada 7 e Shield Advanced na camada 4
C) Shield Standard é gratuito e automático; Shield Advanced é pago com proteção extra e equipe de resposta (DRT)
D) Shield Standard é para EC2 e Shield Advanced é para S3

<details><summary>Ver resposta</summary>

**Resposta: C**

**Shield Standard** é gratuito e ativado automaticamente para todos os clientes, protegendo contra ataques DDoS comuns. **Shield Advanced** é pago e oferece proteção adicional com equipe de resposta (DRT), proteção de custos contra picos causados por DDoS e métricas avançadas.

</details>

---

### Questão 12

Uma empresa precisa criptografar dados armazenados em S3 e RDS usando chaves gerenciadas. Qual serviço deve usar?

A) AWS CloudHSM
B) AWS KMS
C) AWS Secrets Manager
D) AWS Certificate Manager

<details><summary>Ver resposta</summary>

**Resposta: B**

**AWS KMS** (Key Management Service) é o serviço gerenciado para criar e controlar chaves de criptografia, integrando-se nativamente com S3, RDS, EBS e outros. CloudHSM é para quem precisa de **controle total do hardware criptográfico**. Secrets Manager armazena segredos (senhas, tokens). ACM gerencia certificados SSL/TLS.

</details>

---

### Questão 13

Qual serviço permite acessar relatórios de conformidade da AWS, como SOC, PCI DSS e certificações ISO?

A) AWS Config
B) AWS Audit Manager
C) AWS Artifact
D) AWS CloudTrail

<details><summary>Ver resposta</summary>

**Resposta: C**

**AWS Artifact** é o portal de autoatendimento para acessar relatórios de conformidade e segurança da AWS (SOC, PCI, ISO, FedRAMP, HIPAA) e gerenciar acordos. Config monitora conformidade de recursos. Audit Manager automatiza coleta de evidências para auditoria. CloudTrail registra chamadas de API.

</details>

---

### Questão 14

Um auditor precisa saber "quem fez o quê e quando" na conta AWS. Qual serviço fornece esse histórico?

A) Amazon CloudWatch
B) AWS CloudTrail
C) AWS Config
D) VPC Flow Logs

<details><summary>Ver resposta</summary>

**Resposta: B**

**AWS CloudTrail** registra todas as chamadas de API feitas na conta AWS — quem fez, o quê, quando e de onde. CloudWatch monitora métricas e logs de recursos. Config monitora configurações de recursos ao longo do tempo. VPC Flow Logs capturam tráfego de rede.

</details>

---

### Questão 15

Uma empresa quer verificar se algum bucket S3 está acessível publicamente de forma não intencional. Qual serviço deve usar?

A) Amazon Macie
B) IAM Access Analyzer
C) AWS Inspector
D) AWS GuardDuty

<details><summary>Ver resposta</summary>

**Resposta: B**

**IAM Access Analyzer** identifica recursos compartilhados externamente, como buckets S3 públicos ou IAM Roles que podem ser assumidas por outra conta. Macie descobre dados sensíveis dentro dos objetos S3 (PII, cartões de crédito), mas não analisa permissões de acesso. Inspector escaneia vulnerabilidades em EC2. GuardDuty detecta ameaças.

</details>

---

### Questão 16

Qual serviço AWS permite login único (SSO) para funcionários acessarem múltiplas contas AWS e aplicações de negócio?

A) Amazon Cognito
B) IAM Identity Center
C) AWS Directory Service
D) AWS IAM

<details><summary>Ver resposta</summary>

**Resposta: B**

**IAM Identity Center** (antigo AWS SSO) gerencia acesso centralizado a múltiplas contas AWS e aplicações com login único para funcionários. Cognito é para usuários de aplicações web/mobile (não funcionários). Directory Service integra com Active Directory. IAM gerencia permissões dentro de uma única conta.

</details>

---

### Questão 17

Qual tipo de política IAM **restringe** o que contas podem fazer dentro de uma organização, mas **não concede** permissões?

A) IAM Policy
B) Bucket Policy
C) SCP (Service Control Policy)
D) Resource Policy

<details><summary>Ver resposta</summary>

**Resposta: C**

**SCPs** definem as permissões máximas para contas ou OUs dentro de uma organização. Elas apenas restringem — nunca concedem permissões. A permissão efetiva é a interseção entre a SCP e as IAM Policies. IAM Policies, Bucket Policies e Resource Policies podem conceder permissões.

</details>

---

## Domínio 3 — Tecnologia e Serviços da Nuvem

### Questão 18

Uma empresa precisa executar código em resposta a eventos (como upload no S3) sem gerenciar servidores. Qual serviço deve usar?

A) Amazon EC2
B) AWS Lambda
C) AWS Elastic Beanstalk
D) Amazon ECS

<details><summary>Ver resposta</summary>

**Resposta: B**

**AWS Lambda** é o serviço serverless que executa código em resposta a eventos, sem servidores para gerenciar. EC2 é IaaS (você gerencia os servidores). Elastic Beanstalk é PaaS (deploy fácil, mas usa EC2 por baixo). ECS é para orquestração de containers.

</details>

---

### Questão 19

Qual é o tempo máximo de execução de uma função AWS Lambda?

A) 5 minutos
B) 15 minutos
C) 30 minutos
D) 60 minutos

<details><summary>Ver resposta</summary>

**Resposta: B**

O tempo máximo de execução de uma função Lambda é de **15 minutos** por invocação. Se o processamento levar mais que 15 minutos, considere usar ECS/Fargate, EC2 ou Step Functions para orquestrar múltiplas invocações.

</details>

---

### Questão 20

Uma startup quer fazer deploy de uma aplicação web rapidamente sem gerenciar a infraestrutura subjacente, mas ainda quer ter acesso aos recursos (EC2, ELB) se precisar. Qual serviço é mais adequado?

A) AWS Lambda
B) Amazon Lightsail
C) AWS Elastic Beanstalk
D) Amazon EC2

<details><summary>Ver resposta</summary>

**Resposta: C**

**Elastic Beanstalk** é um serviço PaaS que cuida do provisionamento (EC2, ELB, Auto Scaling) automaticamente, mas ainda permite acesso aos recursos subjacentes. Lambda é serverless sem acesso a servidores. Lightsail é VPS simples. EC2 é IaaS com controle total, mas você gerencia tudo.

</details>

---

### Questão 21

Uma empresa roda uma aplicação de banco de dados de produção com carga previsível e constante, 24/7. Qual modelo de precificação EC2 oferece o maior desconto?

A) On-Demand
B) Spot Instances
C) Reserved Instances
D) Dedicated Hosts

<details><summary>Ver resposta</summary>

**Resposta: C**

**Reserved Instances** oferecem até 72% de desconto para compromissos de 1 ou 3 anos, ideais para cargas previsíveis e constantes. On-Demand não tem desconto. Spot Instances são mais baratas mas podem ser interrompidas (não recomendado para banco de dados). Dedicated Hosts são os mais caros.

</details>

---

### Questão 22

Qual modelo de precificação EC2 permite até 90% de desconto, mas a instância pode ser interrompida pela AWS a qualquer momento?

A) On-Demand
B) Reserved Instances
C) Spot Instances
D) Savings Plans

<details><summary>Ver resposta</summary>

**Resposta: C**

**Spot Instances** usam capacidade ociosa da AWS com até 90% de desconto, mas podem ser interrompidas com 2 minutos de aviso. Ideais para processamento em lote, análise de dados e workloads tolerantes a interrupção. Nunca use para bancos de dados ou aplicações críticas.

</details>

---

### Questão 23

Qual é a diferença entre Savings Plans e Reserved Instances?

A) Savings Plans são mais caros que Reserved Instances
B) Savings Plans são mais flexíveis e se aplicam a EC2, Lambda e Fargate
C) Reserved Instances são mais flexíveis que Savings Plans
D) Savings Plans não oferecem desconto

<details><summary>Ver resposta</summary>

**Resposta: B**

**Savings Plans** oferecem desconto similar às Reserved Instances, mas com mais flexibilidade — aplicam-se a EC2, Lambda e Fargate, e o compromisso é de gasto por hora (não tipo de instância específico). Reserved Instances têm compromisso com tipo/família de instância específico.

</details>

---

### Questão 24

Qual serviço da AWS é um VPS simplificado com preço fixo mensal, ideal para blogs e sites simples?

A) Amazon EC2
B) AWS Elastic Beanstalk
C) Amazon Lightsail
D) AWS Lambda

<details><summary>Ver resposta</summary>

**Resposta: C**

**Amazon Lightsail** é um VPS simplificado com preço fixo mensal que inclui servidor, SSD, transferência de dados e IP estático. Ideal para WordPress, blogs e aplicações pequenas. EC2 é mais flexível mas complexo. Beanstalk é PaaS. Lambda é serverless.

</details>

---

### Questão 25

Qual serviço AWS armazena imagens Docker para uso com ECS e EKS?

A) Amazon S3
B) Amazon ECR
C) AWS CodeArtifact
D) AWS CodeCommit

<details><summary>Ver resposta</summary>

**Resposta: B**

**Amazon ECR** (Elastic Container Registry) é o registro de imagens Docker da AWS, integrando-se nativamente com ECS e EKS. S3 é armazenamento de objetos genérico. CodeArtifact armazena pacotes de software (npm, Maven). CodeCommit é repositório Git.

</details>

---

### Questão 26

Uma empresa quer rodar containers Docker sem gerenciar servidores. Qual opção deve usar?

A) ECS com EC2 Launch Type
B) ECS com Fargate
C) EC2 com Docker instalado
D) Amazon Lightsail

<details><summary>Ver resposta</summary>

**Resposta: B**

**ECS com Fargate** é a opção serverless para containers — você define CPU/memória e o Fargate gerencia os servidores. ECS com EC2 Launch Type requer gerenciamento das instâncias. EC2 com Docker dá controle total mas é mais trabalho. Lightsail não é otimizado para containers.

</details>

---

### Questão 27

Qual é a diferença entre um Security Group e uma Network ACL?

A) Security Groups são stateless e NACLs são stateful
B) Security Groups operam no nível da subnet e NACLs no nível da instância
C) Security Groups são stateful e suportam apenas Allow; NACLs são stateless e suportam Allow e Deny
D) Não há diferença, são sinônimos

<details><summary>Ver resposta</summary>

**Resposta: C**

**Security Groups** são stateful (tráfego de retorno automático) e suportam apenas regras de Allow, operando no nível da instância. **NACLs** são stateless (precisa de regra para entrada E saída), suportam Allow e Deny, e operam no nível da subnet. As regras de NACLs são processadas em ordem numérica.

</details>

---

### Questão 28

Uma instância EC2 em uma subnet privada precisa baixar atualizações da internet, mas não deve ser acessível da internet. Qual componente é necessário?

A) Internet Gateway
B) NAT Gateway
C) VPN Gateway
D) Direct Connect

<details><summary>Ver resposta</summary>

**Resposta: B**

O **NAT Gateway** permite que recursos em subnets privadas acessem a internet (saída) para downloads e updates, mas impede que a internet inicie conexões com eles (entrada). O NAT Gateway fica em uma subnet pública e é gerenciado pela AWS.

</details>

---

### Questão 29

Uma empresa precisa de uma conexão de rede privada e dedicada entre seu data center e a AWS, sem passar pela internet. Qual serviço deve usar?

A) AWS VPN (Site-to-Site)
B) AWS Direct Connect
C) AWS Transit Gateway
D) VPC Peering

<details><summary>Ver resposta</summary>

**Resposta: B**

**AWS Direct Connect** fornece uma conexão de rede dedicada e privada entre o data center do cliente e a AWS, sem passar pela internet. VPN usa a internet com criptografia. Transit Gateway conecta múltiplas VPCs. VPC Peering conecta duas VPCs.

</details>

---

### Questão 30

Qual serviço distribui conteúdo globalmente usando Edge Locations para reduzir latência?

A) Amazon Route 53
B) Amazon CloudFront
C) AWS Global Accelerator
D) Elastic Load Balancing

<details><summary>Ver resposta</summary>

**Resposta: B**

**Amazon CloudFront** é o CDN da AWS que usa Edge Locations para cachear conteúdo perto dos usuários, reduzindo latência. Route 53 é DNS. Global Accelerator otimiza a rede (não faz cache). ELB distribui tráfego dentro de uma Região.

</details>

---

### Questão 31

Qual classe de armazenamento S3 tem o menor custo e requer 12-48 horas para recuperação de dados?

A) S3 Standard-IA
B) S3 Glacier Flexible Retrieval
C) S3 Glacier Deep Archive
D) S3 One Zone-IA

<details><summary>Ver resposta</summary>

**Resposta: C**

**S3 Glacier Deep Archive** é a classe mais barata de todas, com recuperação em 12-48 horas. Ideal para dados de arquivamento de longo prazo acessados raramente (ex.: conformidade regulatória). Glacier Flexible Retrieval é mais caro e permite recuperação em minutos a horas.

</details>

---

### Questão 32

Uma empresa não sabe o padrão de acesso dos seus dados no S3. Qual classe de armazenamento move objetos automaticamente entre tiers com base no uso?

A) S3 Standard
B) S3 Standard-IA
C) S3 Intelligent-Tiering
D) S3 Glacier Instant Retrieval

<details><summary>Ver resposta</summary>

**Resposta: C**

**S3 Intelligent-Tiering** move objetos automaticamente entre tiers de acesso frequente e infrequente com base no padrão real de acesso, sem impacto na performance. Cobra uma pequena taxa de monitoramento por objeto.

</details>

---

### Questão 33

Qual serviço permite montar um sistema de arquivos compartilhado entre múltiplas instâncias EC2 Linux?

A) Amazon EBS
B) Amazon S3
C) Amazon EFS
D) Amazon FSx for Windows

<details><summary>Ver resposta</summary>

**Resposta: C**

**Amazon EFS** (Elastic File System) é um sistema de arquivos NFS gerenciado que pode ser montado por múltiplas instâncias EC2 simultaneamente. EBS é anexado a uma instância por vez. S3 é armazenamento de objetos (via API, não montável). FSx for Windows usa SMB, não Linux.

</details>

---

### Questão 34

Qual banco de dados AWS é NoSQL, serverless e oferece latência de milissegundos em qualquer escala?

A) Amazon RDS
B) Amazon Aurora
C) Amazon DynamoDB
D) Amazon Redshift

<details><summary>Ver resposta</summary>

**Resposta: C**

**Amazon DynamoDB** é o banco NoSQL serverless da AWS com latência de milissegundos de um dígito em qualquer escala. RDS e Aurora são relacionais. Redshift é data warehouse (OLAP).

</details>

---

### Questão 35

Uma empresa quer migrar um banco de dados MongoDB para a AWS. Qual serviço é compatível com MongoDB?

A) Amazon DynamoDB
B) Amazon DocumentDB
C) Amazon Neptune
D) Amazon Aurora

<details><summary>Ver resposta</summary>

**Resposta: B**

**Amazon DocumentDB** é o banco de dados de documentos compatível com MongoDB. DynamoDB é NoSQL chave-valor. Neptune é banco de grafos. Aurora é relacional (MySQL/PostgreSQL).

</details>

---

### Questão 36

Qual serviço AWS permite consultar dados diretamente no S3 usando SQL, sem precisar carregar em um banco de dados?

A) Amazon Redshift
B) Amazon Athena
C) Amazon EMR
D) AWS Glue

<details><summary>Ver resposta</summary>

**Resposta: B**

**Amazon Athena** permite consultas SQL interativas diretamente no S3, sem necessidade de infraestrutura (serverless). Paga apenas pelos dados escaneados. Redshift é data warehouse que requer carregamento de dados. EMR usa Hadoop/Spark. Glue é ETL serverless.

</details>

---

### Questão 37

Qual serviço AWS é usado para processar dados em tempo real (streaming)?

A) Amazon Athena
B) AWS Glue
C) Amazon Kinesis
D) Amazon Redshift

<details><summary>Ver resposta</summary>

**Resposta: C**

**Amazon Kinesis** é a plataforma para coletar, processar e analisar dados em tempo real (streaming). Athena é SQL ad-hoc no S3. Glue é ETL em batch. Redshift é data warehouse.

</details>

---

### Questão 38

Uma empresa precisa desacoplar os componentes de sua aplicação usando uma fila de mensagens. Qual serviço deve usar?

A) Amazon SNS
B) Amazon SQS
C) Amazon EventBridge
D) AWS Step Functions

<details><summary>Ver resposta</summary>

**Resposta: B**

**Amazon SQS** é o serviço de filas de mensagens que desacopla componentes usando o modelo pull. SNS é pub/sub (push). EventBridge é barramento de eventos. Step Functions orquestra workflows.

</details>

---

### Questão 39

Qual é a diferença fundamental entre SQS e SNS?

A) SQS é push e SNS é pull
B) SQS é pull com 1 consumidor por mensagem; SNS é push com múltiplos assinantes
C) SQS é para e-mails e SNS é para filas
D) Não há diferença

<details><summary>Ver resposta</summary>

**Resposta: B**

**SQS** usa modelo pull — o consumidor busca as mensagens, com 1 consumidor processando cada mensagem. **SNS** usa modelo push — publica mensagens para um tópico e todos os assinantes recebem automaticamente. Juntos (fan-out pattern), SNS distribui para múltiplas filas SQS.

</details>

---

### Questão 40

Qual serviço AWS permite definir infraestrutura como código usando templates YAML ou JSON?

A) AWS CDK
B) AWS CloudFormation
C) AWS Elastic Beanstalk
D) AWS CodePipeline

<details><summary>Ver resposta</summary>

**Resposta: B**

**AWS CloudFormation** usa templates YAML/JSON para definir e provisionar infraestrutura como código. CDK permite IaC usando linguagens de programação (TypeScript, Python) mas gera CloudFormation por baixo. Beanstalk é PaaS. CodePipeline é CI/CD.

</details>

---

### Questão 41

Uma empresa precisa de um pipeline CI/CD completo que integre source, build, test e deploy. Qual serviço orquestra todo esse fluxo?

A) AWS CodeBuild
B) AWS CodeDeploy
C) AWS CodePipeline
D) AWS CodeCommit

<details><summary>Ver resposta</summary>

**Resposta: C**

**AWS CodePipeline** orquestra o pipeline CI/CD completo, integrando source (CodeCommit/GitHub), build (CodeBuild), teste e deploy (CodeDeploy). CodeBuild é apenas build/teste. CodeDeploy é apenas deploy. CodeCommit é apenas repositório.

</details>

---

### Questão 42

Qual serviço permite acessar instâncias EC2 remotamente **sem abrir portas SSH** e sem bastion host?

A) AWS CloudShell
B) AWS Systems Manager Session Manager
C) AWS Direct Connect
D) Amazon Connect

<details><summary>Ver resposta</summary>

**Resposta: B**

**Systems Manager Session Manager** permite acesso SSH/RDP a instâncias sem abrir portas, sem chaves SSH e sem bastion hosts. CloudShell é terminal no browser para CLI. Direct Connect é conexão de rede dedicada. Amazon Connect é call center.

</details>

---

### Questão 43

Qual serviço de monitoramento AWS permite criar alarmes baseados em métricas e acionar Auto Scaling?

A) AWS CloudTrail
B) Amazon CloudWatch
C) AWS X-Ray
D) AWS Config

<details><summary>Ver resposta</summary>

**Resposta: B**

**Amazon CloudWatch** coleta métricas, cria alarmes e dashboards. Alarmes podem acionar Auto Scaling, SNS e Lambda (ex.: CPU > 80% → scale out). CloudTrail registra chamadas de API. X-Ray rastreia requisições em microsserviços. Config monitora conformidade de configuração.

</details>

---

### Questão 44

A métrica de **uso de memória RAM** de uma instância EC2 aparece por padrão no CloudWatch?

A) Sim, é uma métrica padrão
B) Não, é necessário instalar o CloudWatch Agent e criar uma custom metric
C) Sim, mas apenas para instâncias Linux
D) Não, essa métrica não pode ser monitorada

<details><summary>Ver resposta</summary>

**Resposta: B**

O uso de **memória RAM** não é uma métrica padrão do CloudWatch. Métricas padrão incluem CPU, rede e disco. Para monitorar RAM, é preciso instalar o **CloudWatch Agent** na instância e enviar como custom metric. Esse é um ponto muito cobrado na prova.

</details>

---

### Questão 45

Qual serviço AWS é usado para migrar servidores on-premises para a AWS usando a abordagem lift-and-shift?

A) AWS DMS
B) AWS DataSync
C) AWS MGN (Application Migration Service)
D) AWS Snow Family

<details><summary>Ver resposta</summary>

**Resposta: C**

**AWS MGN** é o serviço principal para migração lift-and-shift de servidores, automatizando replicação e conversão para EC2. DMS migra bancos de dados. DataSync transfere dados para S3/EFS. Snow Family transfere dados em massa offline.

</details>

---

### Questão 46

Uma empresa precisa transferir 50 TB de dados para a AWS, mas sua conexão de internet é muito lenta. Qual serviço deve usar?

A) AWS DataSync
B) AWS Direct Connect
C) AWS Snowball Edge
D) Amazon S3 Transfer Acceleration

<details><summary>Ver resposta</summary>

**Resposta: C**

**AWS Snowball Edge** é um dispositivo físico com 80 TB de capacidade para transferir grandes volumes de dados offline quando a rede não é viável. DataSync usa a rede (seria lento). Direct Connect leva semanas para configurar. Transfer Acceleration melhora uploads mas ainda usa a rede.

</details>

---

### Questão 47

Qual serviço de IA da AWS converte áudio em texto (speech-to-text)?

A) Amazon Polly
B) Amazon Transcribe
C) Amazon Comprehend
D) Amazon Lex

<details><summary>Ver resposta</summary>

**Resposta: B**

**Amazon Transcribe** converte áudio em texto (speech-to-text). Polly faz o inverso: texto em áudio (text-to-speech). Comprehend analisa texto (NLP/sentimento). Lex cria chatbots.

</details>

---

### Questão 48

Uma empresa quer criar um chatbot para atendimento ao cliente. Qual serviço AWS é mais adequado?

A) Amazon Comprehend
B) Amazon Lex
C) Amazon Polly
D) Amazon Personalize

<details><summary>Ver resposta</summary>

**Resposta: B**

**Amazon Lex** é o serviço para criar chatbots e assistentes virtuais com voz e texto, usando a mesma tecnologia da Alexa. Comprehend analisa texto. Polly converte texto em fala. Personalize cria sistemas de recomendação.

</details>

---

### Questão 49

Qual serviço AWS oferece acesso a modelos de fundação de IA generativa de múltiplos provedores (Anthropic, Meta, Amazon)?

A) Amazon SageMaker
B) Amazon Bedrock
C) Amazon Comprehend
D) Amazon Kendra

<details><summary>Ver resposta</summary>

**Resposta: B**

**Amazon Bedrock** é o serviço gerenciado para acessar modelos de fundação (foundation models) de IA generativa de múltiplos provedores. SageMaker é para construir e treinar modelos ML customizados. Comprehend é NLP. Kendra é busca inteligente em documentos.

</details>

---

### Questão 50

Qual serviço AWS gerencia múltiplas contas AWS de forma centralizada com fatura consolidada?

A) AWS Control Tower
B) AWS Organizations
C) AWS RAM
D) IAM Identity Center

<details><summary>Ver resposta</summary>

**Resposta: B**

**AWS Organizations** gerencia múltiplas contas com fatura consolidada (consolidated billing), OUs para agrupamento e SCPs para governança. Control Tower automatiza o setup multi-conta com boas práticas (usa Organizations por baixo). RAM compartilha recursos entre contas. IAM Identity Center é SSO.

</details>

---

### Questão 51

Qual serviço configura automaticamente um ambiente AWS multi-conta seguro com Landing Zone e Guardrails?

A) AWS Organizations
B) AWS Control Tower
C) AWS CloudFormation
D) AWS Service Catalog

<details><summary>Ver resposta</summary>

**Resposta: B**

**AWS Control Tower** automatiza a configuração de um ambiente multi-conta com Landing Zone (boas práticas), Guardrails (preventive via SCPs, detective via Config) e Account Factory. Organizations é o serviço base que o Control Tower usa. CloudFormation é IaC. Service Catalog é catálogo de produtos aprovados.

</details>

---

### Questão 52

Uma empresa quer que instâncias EC2 em uma subnet privada acessem o S3 **sem tráfego passar pela internet**. Qual é a solução mais eficiente e econômica?

A) NAT Gateway
B) VPC Gateway Endpoint
C) VPC Interface Endpoint
D) AWS Direct Connect

<details><summary>Ver resposta</summary>

**Resposta: B**

**VPC Gateway Endpoint** é gratuito e permite acesso ao S3 (e DynamoDB) diretamente pela rede privada da AWS, sem passar pela internet. NAT Gateway é pago e roteia via internet. Interface Endpoint é pago (para outros serviços). Direct Connect é uma conexão física dedicada.

</details>

---

### Questão 53

Qual política de roteamento do Route 53 direciona o tráfego para a Região com menor latência para o usuário?

A) Simple
B) Weighted
C) Latency
D) Failover

<details><summary>Ver resposta</summary>

**Resposta: C**

A política **Latency** do Route 53 direciona o tráfego para a Região com menor latência para o usuário. Simple é um registro simples. Weighted distribui % do tráfego. Failover redireciona para backup se o primário falhar.

</details>

---

### Questão 54

Qual serviço armazena credenciais de banco de dados com rotação automática?

A) AWS KMS
B) AWS Systems Manager Parameter Store
C) AWS Secrets Manager
D) AWS CloudHSM

<details><summary>Ver resposta</summary>

**Resposta: C**

**AWS Secrets Manager** armazena e rotaciona automaticamente segredos como senhas de banco de dados, chaves de API e tokens. Parameter Store também armazena configurações, mas a rotação automática é nativa do Secrets Manager. KMS gerencia chaves de criptografia. CloudHSM é hardware criptográfico dedicado.

</details>

---

### Questão 55

O que acontece com os dados armazenados em um Instance Store quando a instância EC2 é parada ou terminada?

A) Os dados são mantidos no Instance Store
B) Os dados são automaticamente salvos no S3
C) Os dados são perdidos
D) Os dados são movidos para EBS

<details><summary>Ver resposta</summary>

**Resposta: C**

Dados em **Instance Store são perdidos** quando a instância é parada ou terminada — é armazenamento **efêmero**. Instance Store usa discos físicos do host com alta performance, ideal para cache e dados temporários. Para dados persistentes, use EBS.

</details>

---

## Domínio 4 — Cobrança, Preços e Suporte

### Questão 56

Qual ferramenta AWS permite estimar custos de uma arquitetura **antes** de usar?

A) AWS Cost Explorer
B) AWS Budgets
C) AWS Pricing Calculator
D) AWS Trusted Advisor

<details><summary>Ver resposta</summary>

**Resposta: C**

**AWS Pricing Calculator** (calculator.aws) permite estimar custos de serviços e arquiteturas antes de usar. Cost Explorer analisa custos passados e prevê futuros. Budgets define limites e alertas. Trusted Advisor dá recomendações de otimização.

</details>

---

### Questão 57

Uma empresa quer receber um alerta quando os gastos na AWS ultrapassarem $1.000 no mês. Qual serviço deve usar?

A) AWS Cost Explorer
B) AWS Budgets
C) AWS Pricing Calculator
D) AWS Trusted Advisor

<details><summary>Ver resposta</summary>

**Resposta: B**

**AWS Budgets** permite definir orçamentos e receber alertas (e-mail, SNS) quando custos reais ou previstos ultrapassarem limites definidos. Também pode executar ações automáticas (ex.: SCP para bloquear novos recursos). Cost Explorer analisa mas não alerta.

</details>

---

### Questão 58

Qual plano de suporte AWS oferece um **Technical Account Manager (TAM)** dedicado?

A) Basic
B) Developer
C) Business
D) Enterprise

<details><summary>Ver resposta</summary>

**Resposta: D**

Apenas o plano **Enterprise** oferece um TAM dedicado. Enterprise On-Ramp oferece um pool de TAMs (não dedicado). Business oferece suporte 24/7 por chat/telefone mas sem TAM. Developer oferece suporte por e-mail. Basic não tem suporte técnico.

</details>

---

### Questão 59

A partir de qual plano de suporte TODAS as verificações do AWS Trusted Advisor ficam disponíveis?

A) Basic
B) Developer
C) Business
D) Enterprise

<details><summary>Ver resposta</summary>

**Resposta: C**

A partir do plano **Business**, todas as verificações do Trusted Advisor ficam disponíveis (incluindo acesso via API). Os planos Basic e Developer têm apenas 7 verificações básicas (como S3 público e MFA no root).

</details>

---

### Questão 60

Qual dos seguintes serviços AWS é **sempre gratuito** (não apenas Free Tier)?

A) Amazon EC2
B) AWS IAM
C) Amazon S3
D) Amazon RDS

<details><summary>Ver resposta</summary>

**Resposta: B**

**AWS IAM** é sempre gratuito — sem custos para criar usuários, grupos, roles ou policies. EC2, S3 e RDS têm Free Tier limitado (12 meses ou por uso), mas são serviços pagos. Outros serviços gratuitos: VPC (o serviço), CloudFormation, Elastic Beanstalk, Auto Scaling (pagam-se os recursos provisionados).

</details>

---

### Questão 61

Qual é o modelo de cobrança para dados que **entram** na AWS (ingress)?

A) Cobrado por GB
B) Cobrado por hora
C) Gratuito
D) Cobrado apenas em algumas Regiões

<details><summary>Ver resposta</summary>

**Resposta: C**

**Tráfego de entrada (ingress)** é gratuito na AWS. Tráfego de **saída (egress)** é cobrado. Esse é um princípio fundamental de precificação da AWS muito cobrado na prova.

</details>

---

### Questão 62

Uma equipe de TI quer saber se suas instâncias EC2 estão superdimensionadas. Qual serviço recomenda o tipo e tamanho ideal?

A) AWS Cost Explorer
B) AWS Compute Optimizer
C) AWS Trusted Advisor
D) AWS Budgets

<details><summary>Ver resposta</summary>

**Resposta: B**

**AWS Compute Optimizer** usa machine learning para recomendar recursos computacionais otimizados (tipo/tamanho de EC2, Auto Scaling, EBS, Lambda) com base no uso real. Cost Explorer analisa custos. Trusted Advisor dá recomendações gerais em 5 categorias. Budgets define limites.

</details>

---

### Questão 63

Qual serviço fornece um painel personalizado sobre eventos AWS que afetam **seus recursos específicos**?

A) AWS CloudWatch
B) AWS Trusted Advisor
C) AWS Personal Health Dashboard
D) AWS Service Health Dashboard

<details><summary>Ver resposta</summary>

**Resposta: C**

O **Personal Health Dashboard** mostra alertas personalizados sobre eventos que afetam seus recursos específicos. O Service Health Dashboard mostra o status geral de todos os serviços (público). CloudWatch monitora métricas. Trusted Advisor dá recomendações.

</details>

---

### Questão 64

Qual serviço detecta automaticamente gastos anômalos na conta AWS usando machine learning?

A) AWS Budgets
B) AWS Cost Explorer
C) AWS Cost Anomaly Detection
D) AWS Trusted Advisor

<details><summary>Ver resposta</summary>

**Resposta: C**

**AWS Cost Anomaly Detection** usa ML para detectar automaticamente padrões incomuns de gasto e enviar alertas. Budgets alerta quando limites pré-definidos são atingidos (não detecta anomalias). Cost Explorer visualiza custos. Trusted Advisor dá recomendações gerais.

</details>

---

### Questão 65

Qual das seguintes opções é a Região AWS localizada no Brasil?

A) us-east-1
B) eu-west-1
C) sa-east-1
D) ap-southeast-1

<details><summary>Ver resposta</summary>

**Resposta: C**

**sa-east-1** é a Região de São Paulo, Brasil. us-east-1 é Virgínia (EUA). eu-west-1 é Irlanda (Europa). ap-southeast-1 é Singapura (Ásia-Pacífico). Conhecer os códigos das principais Regiões pode ajudar na prova.

</details>

---

## Gabarito rápido

| Q | R | Q | R | Q | R | Q | R | Q | R |
|---|---|---|---|---|---|---|---|---|---|
| 1 | B | 14 | B | 27 | C | 40 | B | 53 | C |
| 2 | B | 15 | B | 28 | B | 41 | C | 54 | C |
| 3 | C | 16 | B | 29 | B | 42 | B | 55 | C |
| 4 | C | 17 | C | 30 | B | 43 | B | 56 | C |
| 5 | C | 18 | B | 31 | C | 44 | B | 57 | B |
| 6 | B | 19 | B | 32 | C | 45 | C | 58 | D |
| 7 | B | 20 | C | 33 | C | 46 | C | 59 | C |
| 8 | B,D | 21 | C | 34 | C | 47 | B | 60 | B |
| 9 | C | 22 | C | 35 | B | 48 | B | 61 | C |
| 10 | B | 23 | B | 36 | B | 49 | B | 62 | B |
| 11 | C | 24 | C | 37 | C | 50 | B | 63 | C |
| 12 | B | 25 | B | 38 | B | 51 | B | 64 | C |
| 13 | C | 26 | B | 39 | B | 52 | B | 65 | C |

---

## Distribuicao por dominio

| Dominio | Questoes | Peso na prova |
|---|---|---|
| 1 - Conceitos de Nuvem | 1-7 (7q) | ~24% |
| 2 - Seguranca e Conformidade | 8-17 (10q) | ~30% |
| 3 - Tecnologia e Servicos | 18-55 (38q) | ~34% |
| 4 - Cobranca e Suporte | 56-65 (10q) | ~12% |
