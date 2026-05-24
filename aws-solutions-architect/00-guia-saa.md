# AWS Certified Solutions Architect – Associate (SAA-C03)

## Sobre esta documentação

Este material **complementa** o estudo do Cloud Practitioner (`../aws-practitioner/`).
Aqui o foco é em **arquitetura, decisões de design, cenários de prova e configurações avançadas** que o SAA cobra além do nível básico.

**Pré-requisito:** leia primeiro os arquivos do Cloud Practitioner para entender o que cada serviço faz.

---

## Estrutura dos arquivos

| # | Arquivo | Tema |
|---|---|---|
| 01 | EC2 avançado | Placement Groups, ENI, EIP, AMI, Instance Store, Instance Metadata |
| 02 | VPC avançado | VPC Peering, Endpoints, PrivateLink, Flow Logs avançado, Bastion Host |
| 03 | S3 avançado | Presigned URLs, Event Notifications, Replication, Lifecycle, Lock, Access Points |
| 04 | Alta disponibilidade e disaster recovery | RPO/RTO, Multi-AZ vs Multi-Region, Pilot Light, Warm Standby, Active-Active |
| 05 | Arquiteturas desacopladas | Fan-out, CQRS, filas com DLQ, idempotência, backpressure |
| 06 | Serverless em profundidade | API Gateway, Lambda avançado, SAM, DynamoDB Streams, Step Functions |
| 07 | Bancos de dados — escolha arquitetural | Quando usar cada engine, Read Replicas cross-region, Aurora Global, Multi-AZ |
| 08 | Caching e performance | CloudFront avançado, ElastiCache patterns, DAX, connection pooling |
| 09 | Segurança avançada | Criptografia em repouso/trânsito, cross-account access, resource policies, VPC endpoints para segurança |
| 10 | Migração e transferência avançada | Snow Family detalhado, DMS em profundidade, estratégias híbridas |
| 11 | Armazenamento — decisões de arquitetura | EBS vs Instance Store, EFS vs FSx, S3 classes decision tree |
| 12 | Monitoramento e automação | CloudWatch avançado, EventBridge patterns, SSM automations, Config Rules |
| 13 | Padrões de arquitetura SAA | Well-Architected em profundidade, anti-patterns, cenários clássicos de prova |

---

## Dica de estudo

A prova SAA é baseada em **cenários**. Em vez de "o que é o serviço X", a pergunta será:
> "Uma empresa precisa de [requisito]. Qual arquitetura atende com menor custo/maior disponibilidade/melhor performance?"

Treine identificar **palavras-chave** que apontam para o serviço correto.
