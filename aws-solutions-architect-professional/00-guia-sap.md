# AWS Certified Solutions Architect – Professional (SAP-C02)

## Sobre esta documentação

Este material **complementa** os estudos anteriores:
- `../aws-practitioner/` — fundamentos de cada serviço
- `../aws-solutions-architect/` — configurações avançadas e decisões de arquitetura (Associate)

Aqui o foco é **complexidade organizacional, escala empresarial, cenários multi-conta/multi-região e trade-offs arquiteturais profundos** que o SAP cobra além do nível Associate.

**Pré-requisito:** dominar todo o conteúdo de Practitioner + SAA antes de estudar este material.

---

## Diferença SAA → SAP

| Aspecto | SAA (Associate) | SAP (Professional) |
|---|---|---|
| Foco | Projetar **uma** solução | Projetar soluções para **organizações complexas** |
| Escopo | Uma conta, uma Região | Multi-conta, multi-Região, híbrido |
| Perguntas | "Qual serviço usar?" | "Qual combinação de serviços resolve com menor custo, risco e esforço?" |
| Profundidade | Configuração de serviços | Trade-offs, migração em escala, compliance |
| Cenários | Diretos | Longos, 3-4 parágrafos, múltiplas restrições |

---

## Estrutura dos arquivos

| # | Arquivo | Tema |
|---|---|---|
| 01 | Complexidade organizacional | Multi-account strategies, landing zones, SCPs avançados, delegated admin |
| 02 | Redes empresariais | Transit Gateway avançado, DNS híbrido, multi-VPC design, PrivateLink at scale |
| 03 | Identidade e federação enterprise | SAML/OIDC, identity broker, cross-account chains, permission boundaries |
| 04 | Segurança e compliance em escala | Centralized logging, data residency, compliance frameworks, encryption at scale |
| 05 | Migração enterprise | Portfolio assessment, wave planning, migração em massa, coexistência híbrida |
| 06 | Otimização de custos em escala | Chargeback/showback, tagging enforcement, RI/SP strategy, right-sizing org-wide |
| 07 | Multi-Region architectures | Active-active global, data consistency, routing avançado, conflict resolution |
| 08 | Armazenamento e dados em escala | Data mesh, cross-account data sharing, lake house, streaming avançado |
| 09 | Compute e deploy avançado | Multi-region deploy, immutable infra, blue/green at scale, GitOps |
| 10 | Business continuity enterprise | DR multi-região complexo, chaos engineering, runbooks, RTO/RPO enterprise |
| 11 | Hybrid e edge computing | Outposts, Wavelength, Local Zones, Snow Edge, VMware Cloud on AWS |
| 12 | Padrões e estratégias de prova SAP | Como abordar questões, anti-patterns enterprise, trade-off framework |

---

## Dica de estudo SAP

As questões SAP são **longas** (3-4 parágrafos) com **múltiplas restrições** simultâneas. A estratégia é:

1. **Identifique o requisito principal** — o que PRECISA funcionar
2. **Identifique as restrições** — custo, compliance, latência, downtime, escala
3. **Elimine respostas incorretas** — geralmente 2 são claramente erradas
4. **Compare as 2 restantes** — qual atende MELHOR todas as restrições
5. **Cuidado com "over-engineering"** — a resposta mais simples que atende tudo é geralmente a correta
