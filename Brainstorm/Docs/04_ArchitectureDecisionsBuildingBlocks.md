# Architecture Decisions & Building Blocks
## Governança Arquitetural e Estruturação da Plataforma Financeira

---

# 1. Objetivo do Documento

Este documento apresenta as decisões arquiteturais estruturantes da transformação da plataforma financeira do banco, consolidando os principais direcionamentos de governança, reutilização de capacidades, modularização da arquitetura e definição dos building blocks corporativos.

Enquanto os documentos anteriores abordaram:

- o cenário organizacional e capacidades de negócio;
- a visão arquitetural AS-IS e TO-BE;
- a decomposição de domínios;
- as arquiteturas intermediárias;
- e o roadmap evolutivo;

este documento foca especificamente em:

- decisões arquiteturais estratégicas;
- critérios de transformação;
- reutilização de capacidades corporativas;
- definição de Architecture Building Blocks (ABB);
- definição de Solution Building Blocks (SBB);
- separação entre capacidades estratégicas e commodity;
- diretrizes para evolução incremental da plataforma.

O objetivo central é garantir que a transformação arquitetural preserve:

- desacoplamento entre domínios;
- interoperabilidade corporativa;
- reutilização de capacidades;
- governança de serviços;
- evolução incremental do legado;
- e sustentabilidade operacional da plataforma financeira.

---

# 2. Architecture Decision Records (ADR)

## 2.1 Objetivo dos ADRs

Os Architecture Decision Records (ADR) consolidam as principais decisões arquiteturais da transformação proposta, registrando:

- contexto;
- problema;
- alternativas avaliadas;
- decisão adotada;
- impactos arquiteturais;
- consequências organizacionais.

Os ADRs garantem rastreabilidade arquitetural e evitam decisões implícitas ou inconsistentes durante a evolução da plataforma.

---

# ADR-001 — Payments Account vs Cashback

## Contexto

O banco busca aumentar engajamento, recorrência de uso e acelerar a evolução do portfólio digital.

As alternativas avaliadas foram:

- implementação de Cashback com parceiros;
- implementação de Payments Account como plataforma transacional.

## Problema

Cashback gera retenção e recorrência, porém depende de capacidades transacionais, integração com parceiros, dados de cliente e processamento de eventos.

Payments Account, por outro lado, estabelece capacidades estruturantes reutilizáveis para evolução do ecossistema financeiro.

## Decisão

Priorizar Payments Account como fundação da transformação arquitetural e evoluir Cashback como capacidade complementar de engajamento.

## Justificativa

Payments Account:

- reduz fragmentação arquitetural;
- habilita capacidades reutilizáveis;
- cria relacionamento financeiro contínuo;
- melhora interoperabilidade entre domínios;
- acelera expansão futura do portfólio.

## Impactos

### Positivos

- Criação de plataforma transacional corporativa;
- Reutilização de capacidades;
- Evolução incremental do ecossistema;
- Melhor integração entre produtos.

### Riscos

- Maior complexidade inicial;
- Necessidade de coexistência com legado;
- Ampliação de requisitos regulatórios.

---

# ADR-002 — Core Banking Strategy

## Contexto

O cenário atual possui forte dependência de produtos orientados a crédito, com capacidades distribuídas em múltiplos domínios.

## Problema

Substituição completa do core existente representa alto risco operacional, regulatório e financeiro.

## Decisão

Adotar estratégia de coexistência arquitetural e evolução incremental baseada em capacidades reutilizáveis.

## Justificativa

A transformação deve:

- preservar continuidade operacional;
- evitar big bang replacement;
- reduzir risco de ruptura;
- permitir adoção progressiva da nova plataforma.

## Direcionamento

A nova plataforma transacional deve coexistir inicialmente com:

- produtos de crédito atuais;
- integrações existentes;
- fluxos operacionais legados.

---

# ADR-003 — Architectural Coexistence Strategy

## Contexto

Os domínios atuais possuem forte acoplamento funcional e operacional.

## Problema

Transformações abruptas aumentam:

- risco operacional;
- risco regulatório;
- dependência de sincronização organizacional;
- complexidade de rollout.

## Decisão

Adotar arquitetura intermediária evolutiva baseada em:

- bounded contexts;
- capability isolation;
- event-driven integration;
- progressive decoupling.

## Justificativa

A coexistência permite:

- migração gradual;
- redução de risco;
- validação incremental;
- preservação de capacidades críticas existentes.

## Diretrizes

- Novas capacidades devem nascer desacopladas;
- Legado deve ser encapsulado progressivamente;
- Integrações ponto-a-ponto devem ser reduzidas;
- Eventos corporativos devem se tornar o backbone de interoperabilidade.

---

# ADR-004 — Integration & Events Strategy

## Contexto

O cenário atual apresenta integrações distribuídas e dependência de fluxos síncronos entre domínios.

## Problema

Integrações fortemente acopladas reduzem:

- escalabilidade;
- resiliência;
- autonomia de times;
- velocidade de evolução.

## Decisão

Adotar arquitetura híbrida baseada em:

- APIs para operações síncronas;
- eventos corporativos para interoperabilidade assíncrona.

## Justificativa

Eventos corporativos permitem:

- desacoplamento entre domínios;
- rastreabilidade;
- expansão do ecossistema;
- integração escalável com parceiros;
- evolução independente de capacidades.

---

# ADR-005 — Capability Reuse Strategy

## Contexto

O cenário atual possui capacidades duplicadas distribuídas entre produtos.

## Problema

Duplicidade funcional aumenta:

- custo operacional;
- inconsistência;
- complexidade de evolução;
- dependência organizacional.

## Decisão

Estruturar capacidades corporativas reutilizáveis orientadas a domínio.

## Capacidades prioritárias para reutilização

- Customer Management;
- Risk & Compliance;
- Fraud Prevention;
- Account Management;
- Payment Processing;
- Ledger & Balance Management;
- Enterprise Events Platform;
- Customer Engagement;
- Identity & Access Management.

---

# 3. Architecture Building Blocks (ABB)

## 3.1 Objetivo dos ABBs

Architecture Building Blocks representam capacidades arquiteturais corporativas reutilizáveis, independentes de implementação tecnológica específica.

Os ABBs definem:

- responsabilidades arquiteturais;
- fronteiras funcionais;
- ownership;
- interoperabilidade;
- contratos corporativos.

---

# 3.2 Customer Domain

## Responsabilidades

- Gestão de cliente;
- Identidade;
- Cadastro;
- Perfil;
- Relacionamento;
- Customer 360.

## Capacidades Associadas

- Customer Management;
- Identity Management;
- Customer Analytics.

---

# 3.3 Account Domain

## Responsabilidades

- Conta digital;
- Saldo;
- Extrato;
- Lifecycle da conta;
- Gestão transacional.

## Capacidades Associadas

- Account Management;
- Balance Management;
- Account Lifecycle.

---

# 3.4 Payments Domain

## Responsabilidades

- Processamento de pagamentos;
- Transferências;
- Eventos transacionais;
- Conciliação transacional.

## Capacidades Associadas

- Payment Processing;
- Transaction Processing;
- Payment Events.

---

# 3.5 Ledger Domain

## Responsabilidades

- Ledger financeiro;
- Rastreamento de saldo;
- Conciliação;
- Auditoria transacional.

## Capacidades Associadas

- Ledger Management;
- Financial Traceability;
- Reconciliation.

---

# 3.6 Partner Integration

## Responsabilidades

- Integração de parceiros;
- APIs externas;
- Gestão de campanhas;
- Benefícios e ecossistema.

## Capacidades Associadas

- Partner Management;
- Partner APIs;
- Campaign Integration.

---

# 3.7 Rewards & Engagement

## Responsabilidades

- Cashback;
- Campanhas;
- Personalização;
- Recorrência;
- Fidelização.

## Capacidades Associadas

- Rewards Management;
- Customer Engagement;
- Personalization.

---

# 3.8 Identity & Security

## Responsabilidades

- IAM;
- Autenticação;
- Autorização;
- Segurança transacional;
- Compliance.

## Capacidades Associadas

- Identity & Access Management;
- Authentication;
- Authorization;
- Fraud Prevention.

---

# 3.9 Event Platform

## Responsabilidades

- Backbone de interoperabilidade;
- Distribuição de eventos;
- Observabilidade;
- Streaming corporativo.

## Capacidades Associadas

- Enterprise Events Platform;
- Event Streaming;
- Event Distribution.

---

## Artefatos

[ABB_Map]

Deve representar os Architecture Building Blocks corporativos, seus relacionamentos, responsabilidades arquiteturais e pontos de interoperabilidade entre domínios reutilizáveis da plataforma financeira.
