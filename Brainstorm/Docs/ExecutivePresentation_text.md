Slide 1 — Capa
Evolução Arquitetural para Expansão de Produtos Digitais
Conta de Pagamentos e Cashback

Case Técnico — Arquitetura Corporativa
Arquiteto Corporativo Sênior

Márcio Spinetti

Slide 2 — Objetivo do Trabalho
Objetivo

Apresentar uma visão arquitetural corporativa para suportar:

expansão do ecossistema digital;
aumento de engajamento dos clientes;
aceleração de novos produtos financeiros;
reutilização de capacidades existentes;
redução de acoplamento e silos organizacionais.

Slide 3 — Contexto Atual
Cenário Atual

A organização possui:

ecossistema baseado em microsserviços;
múltiplas capacidades distribuídas;
produtos digitais desacoplados parcialmente;
crescimento acelerado de iniciativas digitais;
desafios de reutilização e governança corporativa.
Problemas identificados
capacidades redundantes;
silos funcionais;
integrações ponto-a-ponto;
baixa reutilização de serviços;
aumento da complexidade operacional;
dificuldade de evolução acelerada.

Slide 4 — Drivers Estratégicos
Drivers de Negócio
Objetivos corporativos
aumentar engajamento;
elevar frequência transacional;
acelerar lançamento de produtos;
melhorar retenção de clientes;
ampliar monetização digital;
fortalecer ecossistema financeiro.
Drivers tecnológicos
escalabilidade;
interoperabilidade;
governança;
reuso;
flexibilidade arquitetural;
redução de dependência do legado.

Slide 5 — Visão Executiva do Problema
Problema Central

O desafio não está apenas na criação de novos produtos.

O principal desafio é:

“Como transformar capacidades fragmentadas em uma plataforma financeira reutilizável e escalável?”

Slide 6 — Avaliação Estratégica das Iniciativas
Opções Avaliadas
Iniciativa	Benefícios	Limitações
Cashback	Engajamento e retenção	Não resolve fragmentação estrutural
Conta de Pagamentos	Plataforma contínua de relacionamento	Exige maior evolução arquitetural


Slide 7 — Recomendação Estratégica
Recomendação
Priorizar Conta de Pagamentos

Evoluindo Cashback como capability integrada da plataforma.

Justificativas

A Conta Digital:

centraliza relacionamento financeiro;
aumenta recorrência transacional;
habilita novos produtos;
suporta embedded finance;
melhora captura de dados;
reduz fragmentação operacional;
acelera inovação futura.


Slide 8 — Arquitetura Corporativa AS-IS
Cenário Atual (AS-IS)
Características observadas
múltiplos domínios isolados;
capacidades duplicadas;
integração descentralizada;
baixa padronização de contratos;
governança limitada entre domínios.
Impactos
aumento de custo operacional;
maior tempo para entrega;
dificuldade de evolução;
baixa reutilização;
dependência excessiva de integrações específicas.

Slide 9 — Capacidades Corporativas
Capacidades Existentes
Core Business
Customer Management
Lending
Collections
Payments
CRM
Loyalty
Supporting Capabilities
KYC
Anti-fraud
Notifications
IAM
Observability

Slide 10 — Value Stream
Fluxo de Valor — Conta Digital
Jornada do Cliente
Onboarding
Validação/KYC
Criação da Conta
Funding
Transações
Cashback
Engajamento
Cross-sell financeiro

Slide 11 — Domain Driven Design (DDD)
Decomposição por Domínio
Tipo	Domínio
Core Domain	Conta Digital
Core Domain	Pagamentos
Core Domain	Cashback
Supporting	Anti-fraude
Supporting	KYC
Supporting	Customer Profile
Generic	Notificações
Generic	IAM

Slide 12 — Princípios Arquiteturais
Princípios Propostos
Business Driven Architecture

Arquitetura alinhada aos objetivos corporativos.

API First

Capacidades expostas por contratos padronizados.

Domain-Oriented Architecture

Separação clara de domínios.

Event-Driven Architecture

Comunicação desacoplada e escalável.

Reuse Before Buy

Priorizar reutilização antes de substituição.

Incremental Modernization

Modernização evolutiva e não disruptiva.

Slide 13 — Decisão sobre Core Bancário
Avaliação da Aquisição de Novo Core
Conclusão

Não é recomendada uma substituição integral do core no curto prazo.

Justificativas

Uma troca completa:

aumenta risco operacional;
amplia dependência de fornecedores;
eleva custo de transformação;
gera alta complexidade migratória;
compromete velocidade inicial.

Slide 14 — Estratégia Recomendada
Estratégia de Modernização Progressiva
Proposta

Evoluir gradualmente a plataforma atual utilizando:

extração de capabilities;
APIs padronizadas;
arquitetura orientada a eventos;
decomposição de domínios;
strangler pattern;
governança corporativa.

Slide 15 — Arquitetura TO-BE
Arquitetura Alvo
Camada de Experiência
Mobile
Web
Parceiros
Open Finance

↓

Experience APIs

↓

Domínios de Negócio
Accounts
Payments
Cashback
Customer
Lending
Collections
Risk

↓

Shared Services
IAM
KYC
Anti-fraud
Notifications
Observability
Ledger

↓

Sistemas Legados/Core Atual


Slide 16 — Integração Orientada a Eventos
Event-Driven Architecture
Objetivos
desacoplamento;
escalabilidade;
rastreabilidade;
redução de dependências síncronas.
Eventos esperados
AccountCreated
PaymentProcessed
CashbackGranted
CustomerValidated
FraudDetected


Slide 17 — Building Blocks
Architecture Building Blocks (ABB)
ABB	Objetivo
Customer Identity	Identidade única
Payment Processing	Processamento financeiro
Loyalty Engine	Cashback
Risk Engine	Gestão de risco
Event Streaming	Integração corporativa
Solution Building Blocks (SBB)
SBB	Exemplo
API Gateway	Kong / Apigee
Event Broker	Kafka
IAM	Keycloak
Observability	Datadog
CI/CD	Azure DevOps


Slide 18 — Roadmap Evolutivo
Roadmap Proposto
Fase 1 — Foundation
Governança
APIs
Eventos
IAM centralizado
Fase 2 — Conta Digital
onboarding
wallet
pagamentos
ledger
Fase 3 — Cashback
engine de benefícios
campanhas
fidelização
Fase 4 — Ecossistema
parceiros
embedded finance
open finance


Slide 19 — Benefícios Esperados
Benefícios Corporativos
Negócio
aumento de engajamento;
crescimento da recorrência;
aceleração de produtos;
melhora de retenção.
Tecnologia
redução de acoplamento;
maior reutilização;
governança arquitetural;
escalabilidade operacional.
Organização
alinhamento entre áreas;
redução de silos;
maior previsibilidade evolutiva.


Slide 20 — Riscos e Mitigações
Principais Riscos
Risco	Mitigação
Complexidade de integração	APIs padronizadas
Dependência legado	Strangler Pattern
Crescimento desordenado	Governança EA
Duplicidade funcional	Capability Map
Escalabilidade operacional	Event-Driven


Slide 21 — Conclusão
Conclusão

A recomendação proposta:

preserva investimentos existentes;
reduz riscos de transformação;
acelera evolução digital;
cria uma plataforma reutilizável;
habilita crescimento sustentável.
Resultado Esperado

Transformar capacidades isoladas em um ecossistema financeiro corporativo escalável, modular e orientado ao negócio.

Slide 22 — Encerramento
Obrigado

Márcio Spinetti
Arquiteto Corporativo Sênior