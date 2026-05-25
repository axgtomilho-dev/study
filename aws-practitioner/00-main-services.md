# Mapa de Serviços AWS

Mapa completo dos serviços AWS organizados por categoria, com foco nos mais cobrados em certificações (Cloud Practitioner, SAA, Developer e SysOps).

# 1. Cloud Concepts

Infraestrutura:

* Região
* Zonas de Disponibilidade
* Edge Locations
* Local Zones

Modelos:

* AWS Shared Responsibility Model
* AWS Well-Architected Framework
* AWS Well-Architected Tool

---

# 2. Segurança e Identidade

Identidade e acesso:

* AWS IAM
* IAM Roles
* IAM Policies
* IAM Identity Center (antigo AWS SSO)
* Amazon Cognito
* AWS Directory Service

Segurança:

* Amazon Macie
* AWS Shield
* AWS WAF
* AWS CloudHSM
* AWS KMS
* AWS Secrets Manager
* AWS Security Hub
* AWS Certificate Manager (ACM)
* Amazon GuardDuty
* Amazon Inspector
* AWS Detective
* AWS Artifact

Auditoria:

* AWS CloudTrail
* AWS Config
* VPC Flow Logs

---

# 3. Computação

Servidores:

* Amazon EC2
* AWS Elastic Beanstalk
* AWS App Runner
* AWS Fargate
* AWS Lambda
* AWS Auto Scaling
* AWS Batch
* AWS Outposts

Tipos EC2:

* On-demand
* Spot Instances
* Reserved Instances
* Savings Plans
* Dedicated Hosts
* Dedicated Instances

---

# 4. Containers

* Amazon Elastic Container Registry (ECR)
* Amazon Elastic Container Service (ECS)
* Amazon Elastic Kubernetes Service (EKS)

---

# 5. Rede

Balanceamento:

* Elastic Load Balancing (ELB)
* Application Load Balancer (ALB)
* Network Load Balancer (NLB)
* Gateway Load Balancer

Rede privada:

* Amazon VPC
* Subnets públicas
* Subnets privadas
* Internet Gateway
* NAT Gateway
* Route Tables
* Security Groups
* ACLs de sub-rede VPC
* AWS Direct Connect
* AWS VPN
* AWS Transit Gateway
* AWS Global Accelerator

DNS e CDN:

* Amazon Route 53
* Amazon CloudFront

APIs:

* Amazon API Gateway

---

# 6. Armazenamento

Objetos:

* Amazon S3
* Amazon S3 Glacier
* Amazon S3 Glacier Deep Archive
* Amazon S3 Intelligent-Tiering
* Amazon S3 Select

Arquivos:

* Amazon EFS
* Amazon FSx

Blocos:

* Amazon EBS

Híbrido:

* AWS Storage Gateway
* AWS DataSync

---

# 7. Bancos de Dados

Relacionais:

* Amazon RDS
* Amazon Aurora

NoSQL:

* Amazon DynamoDB
* Amazon DocumentDB

Grafos:

* Amazon Neptune

Data warehouse:

* Amazon Redshift

Cache:

* Amazon ElastiCache

---

# 8. Analytics e Big Data

* Amazon EMR
* AWS Glue
* Amazon Athena
* Amazon Kinesis
* AWS Lake Formation
* Amazon OpenSearch Service
* Amazon QuickSight

---

# 9. Integração e Mensageria

Mensageria:

* Amazon SQS
* Amazon SNS
* Amazon MQ

Integração:

* AWS Step Functions
* Amazon EventBridge
* Amazon SES

---

# 10. DevOps e Desenvolvimento

Infraestrutura:

* AWS CloudFormation
* AWS CDK

Pipeline:

* AWS CodeCommit
* AWS CodeBuild
* AWS CodeDeploy
* AWS CodePipeline
* AWS CodeStar

Operações:

* AWS Systems Manager
* AWS CloudShell

Frontend:

* AWS Amplify

Monitoramento:

* Amazon CloudWatch
* AWS X-Ray

---

# 11. Migração

* AWS Application Migration Service (MGN)
* AWS Server Migration Service (SMS)
* AWS Database Migration Service (DMS)
* AWS DataSync

---

# 12. Machine Learning e IA

IA pronta:

* Amazon Rekognition
* Amazon Transcribe
* Amazon Textract
* Amazon Comprehend
* Amazon Personalize
* Amazon Forecast
* Amazon Polly
* Amazon Lex

Plataforma ML:

* Amazon SageMaker

---

# 13. Governança Multi-conta

* AWS Organizations
* SCPs
* AWS Control Tower
* AWS Resource Access Manager (RAM)

---

# 14. Custos e Suporte

Custos:

* AWS Cost Explorer
* AWS Budgets
* AWS Pricing Calculator
* AWS Compute Optimizer

Suporte:

* AWS Health Dashboard
* AWS Trusted Advisor
* AWS Support Plans

---

# Prioridade muito alta para certificações

Se tivesse que reduzir tudo para os serviços mais cobrados:

**Fundação**

* IAM
* EC2
* S3
* VPC
* RDS
* DynamoDB
* Route53
* CloudFront
* Lambda
* CloudFormation

**Integração**

* SQS
* SNS
* EventBridge

**Segurança**

* KMS
* CloudTrail
* Shield
* WAF
* Secrets Manager

**Containers**

* ECS
* EKS
* Fargate

**Custos**

* Cost Explorer
* Budgets
* Trusted Advisor

**Arquitetura**

* Auto Scaling
* ELB
* Aurora
* CloudWatch

Essa lista cobre grande parte do que aparece repetidamente em Cloud Practitioner e Solutions Architect Associate.

> **Na prova:** O exame CLF-C02 cobra frequentemente a identificação do serviço correto para um cenário. Decore a função principal de cada serviço acima.

```mermaid
mindmap
  root((AWS))

    Cloud_Concepts
      Regiões
      Availability_Zones
      Edge_Locations
      Local_Zones
      Shared_Responsibility_Model
      Well_Architected_Framework
      Well_Architected_Tool

    Segurança_e_Identidade
      IAM
        Users
        Roles
        Policies
        Identity_Center
      Cognito
      Directory_Service
      KMS
      Secrets_Manager
      Macie
      Shield
      WAF
      GuardDuty
      Inspector
      Security_Hub
      CloudHSM
      ACM
      Artifact
      CloudTrail
      Config
      VPC_Flow_Logs

    Computação
      EC2
        On_Demand
        Spot
        Reserved
        Dedicated
        Savings_Plans
      Lambda
      Elastic_Beanstalk
      App_Runner
      Fargate
      Auto_Scaling
      Batch
      Outposts

    Containers
      ECS
      EKS
      ECR

    Rede
      VPC
        Public_Subnet
        Private_Subnet
        Route_Tables
        Security_Groups
        ACLs
        NAT_Gateway
        Internet_Gateway
      Direct_Connect
      Transit_Gateway
      VPN
      Global_Accelerator
      API_Gateway

      Load_Balancers
        ELB
        ALB
        NLB
        Gateway_Load_Balancer

      DNS_CDN
        Route53
        CloudFront

    Armazenamento
      S3
        Intelligent_Tiering
        Select
        Glacier
        Glacier_Deep_Archive
      EBS
      EFS
      FSx
      Storage_Gateway
      DataSync

    Banco_de_Dados
      RDS
      Aurora
      DynamoDB
      DocumentDB
      Neptune
      ElastiCache
      Redshift

    Analytics
      Athena
      Glue
      EMR
      Kinesis
      OpenSearch
      Lake_Formation
      QuickSight

    Integração
      SQS
      SNS
      SES
      EventBridge
      Step_Functions
      MQ

    DevOps
      CloudFormation
      CDK
      CodeCommit
      CodeBuild
      CodeDeploy
      CodePipeline
      CodeStar
      Systems_Manager
      CloudShell
      Amplify
      CloudWatch
      XRay

    Migração
      Application_Migration_Service
      SMS
      DMS
      DataSync

    Machine_Learning
      SageMaker
      Rekognition
      Textract
      Transcribe
      Comprehend
      Forecast
      Personalize
      Polly
      Lex

    Governança
      Organizations
      SCPs
      Control_Tower
      RAM

    Custos
      Cost_Explorer
      Budgets
      Pricing_Calculator
      Compute_Optimizer
      Trusted_Advisor
      Health_Dashboard
      Support_Plans
```
