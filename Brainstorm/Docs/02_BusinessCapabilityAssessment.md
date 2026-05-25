# Business & Capability Assessment
## Visão Organizacional, Capacidades e Cadeia de Valor

---

# 1. Objetivo do Documento

Este documento apresenta a análise de negócio e capacidades do banco, considerando o cenário de expansão do portfólio digital, aumento de engajamento e necessidade de acelerar o lançamento de novos produtos.

A análise parte dos problemas de negócio, subdomínios, capacidades top level, requisitos, fluxos de valor e cadeia funcional para sustentar a recomendação estratégica apresentada no documento `01_EAPositioning.md`.

O objetivo central é demonstrar que o desafio do banco não está apenas na escolha entre Conta de Pagamentos e Cashback, mas na fragmentação estrutural das capacidades que sustentam seus produtos atuais. Essa dispersão reduz reaproveitamento, dificulta interoperabilidade entre domínios e limita a velocidade de evolução do portfólio.

---

# 2. Entendimento do Cenário Atual

## 2.1 Contexto Organizacional

O banco possui atuação consolidada em produtos de crédito e empréstimos, com portfólio baseado em Crédito Direto ao Consumidor, Cartão de Crédito, Crédito Pessoal, Consignado e Empréstimos com Garantia.

Apesar da maturidade desses produtos, as capacidades que os suportam foram construídas historicamente em silos. Como consequência, cada linha de produto tende a possuir suas próprias regras, integrações, jornadas, dados, processos e mecanismos operacionais.

Esse cenário não impede a operação atual, mas reduz a capacidade da organização de lançar novos produtos digitais com velocidade, consistência e reaproveitamento.

## 2.2 Portfólio Atual de Produtos

O portfólio atual é fortemente orientado a crédito. Essa característica gera profundidade operacional em concessão, cobrança, risco e relacionamento de crédito, mas não estabelece necessariamente uma plataforma transacional contínua de relacionamento financeiro.

Os produtos avaliados no case possuem naturezas distintas:

| Produto | Natureza | Impacto Principal |
|---|---|---|
| Cashback com parcerias | Engajamento e fidelização | Aumenta recorrência e incentiva uso, mas depende de capacidades transacionais e de parceiros |
| Conta de Pagamentos | Plataforma financeira transacional | Cria capacidades estruturantes para relacionamento contínuo, pagamentos, saldo, extrato, parceiros e novos produtos |

Cashback resolve engajamento como produto. Conta de Pagamentos resolve engajamento e, adicionalmente, cria capacidades estruturantes para evolução do portfólio, interoperabilidade entre domínios e aceleração do lançamento de novos produtos.

## 2.3 Problemas Estruturais Identificados

Os principais problemas observados são:

- Capacidades duplicadas entre produtos de crédito;
- Baixo reaproveitamento de componentes de negócio;
- Jornadas de cliente pouco integradas;
- Integrações orientadas a necessidades locais de cada produto;
- Dados de cliente e transações distribuídos de forma pouco integrada;
- Dificuldade para criar produtos que dependam de múltiplos domínios;
- Dependência elevada de conhecimento específico de cada silo;
- Baixa fluidez na cadeia de valor para lançamento de novos produtos.

A decisão arquitetural deve, portanto, priorizar a iniciativa que melhor endereça esses problemas estruturais, e não apenas a alternativa com menor esforço inicial.

---

# 3. Business Problem & Subdomain Mapping

## 3.1 Problemas Organizacionais Identificados

| Problema de Negócio | Impacto na Organização | Subdomínios Afetados |
|---|---|---|
| Capacidades de produto construídas em silos | Aumenta custo de evolução e reduz reaproveitamento | Credit Products, Customer & Relationship, Operations |
| Baixa interoperabilidade entre domínios | Dificulta jornadas integradas e produtos combinados | Payments & Accounts, Credit Products, Data |
| Visão dispersa do cliente | Reduz personalização, engajamento e cross-sell | Customer & Relationship, Data & Customer Intelligence |
| Ausência de plataforma transacional contínua | Limita recorrência de uso e relacionamento financeiro diário | Payments & Accounts, Customer Engagement |
| Dificuldade de integrar parceiros | Reduz potencial de ecossistema e programas de benefícios | Partner Ecosystem, Loyalty & Engagement |
| Complexidade regulatória e operacional distribuída | Aumenta risco e esforço de governança | Risk, Compliance & Fraud, Operations |

## 3.2 Subdomínios de Negócio

| Subdomínio | Classificação | Papel no Cenário |
|---|---|---|
| Customer & Relationship | Supporting | Mantém identificação, relacionamento e visão consolidada do cliente |
| Credit Products | Core atual | Sustenta o portfólio atual de empréstimos e cartões |
| Payments & Accounts | Core futuro | Habilita Conta de Pagamentos, saldo, extrato, transações e relacionamento recorrente |
| Loyalty & Engagement | Supporting estratégico | Suporta Cashback, campanhas, benefícios e retenção |
| Partner Ecosystem | Supporting estratégico | Viabiliza parcerias comerciais, benefícios e expansão do ecossistema |
| Risk, Compliance & Fraud | Supporting crítico | Sustenta segurança, conformidade, prevenção a fraude e controles regulatórios |
| Data & Customer Intelligence | Supporting estratégico | Permite inteligência de cliente, personalização e decisões orientadas por dados |
| Operations & Servicing | Generic / Supporting | Sustenta atendimento, backoffice, resolução de problemas e operação contínua |

## 3.3 Relação entre Domínios e Capacidades

Os silos atuais estão concentrados principalmente nos domínios de produtos de crédito. A evolução para Conta de Pagamentos exige capacidades mais transversais, como gestão de conta, processamento de pagamentos, ledger, antifraude transacional, integração com parceiros e inteligência de cliente.

Essa mudança desloca a organização de uma lógica centrada em produtos isolados para uma lógica de capacidades compartilhadas, reutilizáveis e governadas por domínios de negócio.

## Artefatos

[Diagrama_Subdomains]  
Deve representar os subdomínios de negócio, suas classificações e dependências principais, destacando `Payments & Accounts` como core futuro e `Loyalty & Engagement` como capacidade complementar de engajamento.

[Mapa_ProblemasNegocio]  
Deve relacionar problemas de negócio, impactos organizacionais e subdomínios afetados, demonstrando como os silos operacionais impactam a evolução do portfólio.

---

# 4. Business Capability Map

## 4.1 Capacidades Atuais

O banco já possui capacidades relevantes para operação financeira, principalmente em crédito, risco, relacionamento e canais. Entretanto, essas capacidades não estão necessariamente estruturadas para reuso corporativo.

A oportunidade está em evoluir de capacidades locais por produto para capacidades top level compartilhadas, com ownership claro, contratos definidos e integração mais fluida entre domínios.

## 4.2 Classificação das Capacidades

| Capacidade | Classificação | Situação Atual | Direção Recomendada |
|---|---|---|---|
| Customer Management | Supporting | Existente, mas distribuída de forma não integrada | Consolidar visão de cliente e relacionamento |
| Product Management | Supporting | Existente por linha de produto | Evoluir para gestão de portfólio reutilizável |
| Account Management | Core futuro | Inexistente ou emergente | Criar como base da Conta de Pagamentos |
| Payment Processing | Core futuro | Parcial ou dependente de integrações | Estruturar como capacidade transacional central |
| Ledger & Balance Management | Core futuro | Inexistente ou não corporativo | Criar para saldo, extrato e rastreabilidade financeira |
| Credit Management | Core atual | Existente, porém em silos | Preservar e integrar progressivamente |
| Rewards & Cashback Management | Supporting estratégico | Emergente | Implementar como capacidade complementar |
| Partner Management | Supporting estratégico | Parcial ou emergente | Estruturar para parcerias e ecossistema |
| Risk & Compliance | Supporting crítico | Existente | Reutilizar e adaptar para novos fluxos transacionais |
| Fraud Prevention | Supporting crítico | Existente, possivelmente orientada a crédito | Expandir para antifraude transacional |
| Data & Analytics | Supporting estratégico | Dispersa entre domínios | Consolidar para inteligência de cliente |
| Customer Engagement | Supporting estratégico | Parcial | Evoluir campanhas, ofertas e relacionamento recorrente |
| Channel Management | Generic / Supporting | Existente | Padronizar experiências e jornadas digitais |
| Operations & Support | Generic / Supporting | Existente | Integrar processos de atendimento e backoffice |

## 4.3 Capacidades Reutilizáveis

As capacidades com maior potencial de reaproveitamento imediato são:

- Customer Management;
- Risk & Compliance;
- Fraud Prevention;
- Channel Management;
- Operations & Support;
- Data & Analytics, desde que consolidada progressivamente.

Essas capacidades devem ser tratadas como fundação para a nova plataforma, evitando duplicação funcional na Conta de Pagamentos e no Cashback.

## 4.4 Capacidades Fragmentadas

As capacidades mais impactadas por baixa integração entre domínios são:

- Credit Management, por estar distribuída entre diferentes produtos de empréstimo;
- Customer Management, pela provável existência de visões diferentes por produto;
- Product Management, por falta de visão unificada de portfólio;
- Data & Analytics, pela dispersão de dados de cliente, produto e transação;
- Operations & Support, pela tendência de processos específicos para cada linha de negócio.

Essas capacidades representam pontos de atenção para qualquer iniciativa futura, pois podem reduzir a velocidade de entrega se não forem progressivamente racionalizadas.

## 4.5 Capacidades Estratégicas Futuras

As capacidades estratégicas para a evolução do banco são:

- Account Management;
- Payment Processing;
- Ledger & Balance Management;
- Partner Management;
- Rewards & Cashback Management;
- Customer Engagement;
- Data & Customer Intelligence;
- Fraud Prevention transacional.

Conta de Pagamentos concentra a maior parte dessas capacidades estruturantes. Cashback, por sua vez, depende de várias delas para operar com escala, rastreabilidade, parceiros e personalização.

## 4.6 Capability Ownership & Reuse

Para reduzir a dispersão de responsabilidades, cada capacidade crítica deve possuir ownership claro de negócio e arquitetura. Esse ownership deve definir:

- Responsabilidade funcional da capacidade;
- Regras de reutilização por outros produtos;
- Fronteiras com outros domínios;
- Contratos de integração;
- Métricas de evolução e qualidade;
- Critérios para evitar duplicidade.

Essa governança é essencial para que a arquitetura baseada em microservices não reproduza os silos atuais em uma nova camada tecnológica.

## Artefatos

[CapabilityMap]  
Mapa de capacidades top level do banco, classificando capacidades atuais, futuras, supporting, emergentes e genéricas, destacando a Conta de Pagamentos como plataforma habilitadora e o Cashback como capacidade complementar de engajamento.

[CapabilityHeatmap]  
Mapa de maturidade das capacidades do banco, classificando capacidades reutilizáveis, distribuídas de forma não integrada, emergentes e estratégicas para sustentação da transformação organizacional.

---

# 5. Requirements Classification

## 5.1 Requisitos Estratégicos

| Requisito | Classificação | Justificativa |
|---|---|---|
| Aumentar engajamento dos clientes | Estratégico | Endereça objetivo declarado pelo C-level |
| Expandir portfólio de produtos digitais | Estratégico | Sustenta crescimento e diversificação além do crédito |
| Acelerar lançamento de novos produtos | Estratégico | Responde à expectativa de melhoria arquitetural |
| Reduzir dispersão de capacidades | Estratégico | Melhora reuso, governança e velocidade de evolução |
| Preservar estilo arquitetural em microservices | Estratégico / Arquitetural | Mantém aderência à referência vigente |

## 5.2 Requisitos de Negócio

- Habilitar Conta de Pagamentos como produto prioritário;
- Permitir evolução futura de Cashback como capacidade de engajamento;
- Suportar parcerias comerciais para benefícios, campanhas e ofertas;
- Criar relacionamento financeiro mais recorrente com o cliente;
- Permitir integração entre produtos de crédito e novas capacidades transacionais;
- Melhorar visão de cliente para personalização e cross-sell.

## 5.3 Requisitos Operacionais

- Garantir atendimento e suporte para abertura, uso e manutenção da conta;
- Estruturar processos de contestação, conciliação e acompanhamento transacional;
- Suportar operação com parceiros;
- Permitir rastreabilidade de eventos relevantes da jornada;
- Manter coexistência com produtos legados durante a evolução.

## 5.4 Requisitos Regulatórios

- Atender exigências aplicáveis à Conta de Pagamentos;
- Garantir rastreabilidade e auditabilidade das transações;
- Suportar controles de prevenção à fraude e lavagem de dinheiro;
- Manter mecanismos de identificação e validação de cliente;
- Assegurar governança de dados e privacidade nas jornadas digitais.

## 5.5 Requisitos Arquiteturais

- Decompor serviços por capacidades de negócio e subdomínios;
- Evitar novas duplicidades funcionais;
- Expor capacidades por contratos padronizados;
- Promover integração desacoplada entre domínios;
- Permitir evolução incremental sem substituição integral do legado;
- Sustentar observabilidade, segurança e governança de serviços.

## 5.6 Requisitos de Integração

- Integrar Conta de Pagamentos com Customer, Risk, Fraud, Channels e Operations;
- Integrar Cashback com Payments, Accounts, Partner Management e Customer Engagement;
- Suportar eventos de negócio relevantes, como conta criada, pagamento processado, benefício concedido e fraude identificada;
- Reduzir dependências ponto-a-ponto entre produtos;
- Definir contratos claros entre domínios para preservar autonomia dos microservices.

## Artefatos

[Tabela_Requisitos]  
Deve consolidar os requisitos por categoria, relacionando cada requisito ao problema de negócio, capacidade impactada e decisão arquitetural correspondente.

---

# 6. Value Stream Mapping

## 6.1 Cadeia de Valor Atual

A cadeia de valor atual é orientada majoritariamente à oferta e operação de produtos de crédito. Embora funcional, ela tende a operar com jornadas segmentadas por produto, o que limita a fluidez entre aquisição, contratação, uso, relacionamento e evolução de portfólio.

O impacto principal é que cada nova iniciativa precisa redescobrir ou reconstruir capacidades já existentes, como cadastro, risco, atendimento, comunicação, dados e integração.

## 6.2 Fluxos de Valor Identificados

| Fluxo de Valor | Objetivo | Capacidades Envolvidas |
|---|---|---|
| Prospectar e conhecer o cliente | Identificar, segmentar e entender necessidades | Customer Management, Data & Analytics |
| Ofertar produto financeiro | Apresentar produtos aderentes ao perfil | Product Management, Customer Engagement |
| Contratar e ativar produto | Converter interesse em produto ativo | Channels, Risk, Compliance, Operations |
| Operar transações | Viabilizar uso recorrente da Conta de Pagamentos | Account Management, Payment Processing, Ledger |
| Engajar cliente | Aumentar recorrência, retenção e relacionamento | Customer Engagement, Rewards & Cashback |
| Integrar parceiros | Ampliar ecossistema de benefícios e serviços | Partner Management, Integration |
| Monitorar risco e conformidade | Proteger operação e cliente | Risk, Compliance, Fraud Prevention |
| Evoluir portfólio de produtos | Lançar novas ofertas com menor esforço | Product Management, Data, Shared Capabilities |

## 6.3 Interoperabilidade Entre Capacidades

A Conta de Pagamentos exige interoperabilidade contínua entre capacidades que hoje podem estar dispersas:

- Cliente deve ser reconhecido de forma consistente entre canais, crédito e conta;
- Risco e antifraude precisam atuar tanto na abertura quanto nas transações;
- Ledger deve fornecer base confiável para saldo, extrato, conciliação e benefícios;
- Cashback depende de transações, parceiros, campanhas e regras de elegibilidade;
- Dados de uso devem retroalimentar ofertas, engajamento e evolução do portfólio.

## 6.4 Gargalos Operacionais

Os principais gargalos esperados no cenário atual são:

- Revalidação de cliente e dados em múltiplos produtos;
- Integrações específicas para cada jornada;
- Baixa padronização de eventos e contratos;
- Dificuldade de conciliar transações, benefícios e parceiros;
- Atendimento estruturado por produto, com baixa visão integrada;
- Baixa visibilidade fim a fim da jornada do cliente.

## 6.5 Impactos dos Silos na Jornada

Os silos impactam diretamente a experiência do cliente e a capacidade de lançamento de novos produtos. Uma jornada de Conta de Pagamentos, por exemplo, depende de cliente, conta, pagamento, risco, fraude, atendimento, dados e canais. Se essas capacidades não estiverem integradas, a jornada se torna mais lenta, cara e difícil de evoluir.

No caso do Cashback, a baixa integração entre domínios também gera dependência de múltiplas fontes para identificar transações, aplicar regras, integrar parceiros e comunicar benefícios ao cliente.

## 6.6 Oportunidades de Otimização da Cadeia de Valor

- Criar capacidades compartilhadas para cliente, conta, pagamentos e ledger;
- Padronizar eventos de negócio entre domínios;
- Consolidar visão de cliente e uso transacional;
- Reduzir integrações ponto-a-ponto;
- Estruturar Partner Management para escalar parcerias;
- Tratar Cashback como extensão natural da jornada transacional;
- Usar dados transacionais para personalização e evolução de portfólio.

## Artefatos

[ValueStream_Current]  
Deve representar o fluxo atual de criação, contratação e operação de produtos, destacando pontos de fricção causados por silos.

[Fluxo_Interoperabilidade]  
Deve demonstrar a interoperabilidade necessária entre Customer, Account, Payments, Ledger, Risk, Fraud, Partners e Engagement para Conta de Pagamentos e Cashback.

---

# 7. Functional Value Chain

## 7.1 Agrupamentos Funcionais

| Agrupamento Funcional | Função na Cadeia de Valor | Capacidades Associadas |
|---|---|---|
| Aquisição e Relacionamento | Atrair, conhecer e manter clientes | Customer Management, Channels, Engagement |
| Produtos Financeiros | Estruturar e operar produtos do portfólio | Product Management, Credit Management, Account Management |
| Operação Transacional | Processar conta, saldo, pagamentos e movimentações | Payment Processing, Ledger, Account Management |
| Engajamento e Fidelização | Aumentar recorrência e retenção | Rewards & Cashback, Campaigns, Offers |
| Gestão de Parceiros | Integrar parceiros e benefícios | Partner Management, Integration |
| Risco, Compliance e Segurança | Proteger clientes, banco e operação | Risk, Compliance, Fraud Prevention |
| Dados e Inteligência | Transformar dados em decisões e personalização | Data & Analytics, Customer Intelligence |
| Atendimento e Operações | Suportar clientes, exceções e backoffice | Operations & Support, Servicing |

## 7.2 Relação Entre Domínios

A cadeia funcional deve conectar produtos de crédito, conta, pagamentos, parceiros e engajamento por meio de capacidades compartilhadas. O domínio de crédito permanece relevante como core atual, mas passa a se beneficiar de uma plataforma transacional mais ampla.

Conta de Pagamentos cria um ponto de relacionamento contínuo com o cliente. Cashback amplia esse relacionamento por meio de incentivos, mas sua efetividade depende da existência de transações, parceiros, regras e dados integrados.

## 7.3 Compartilhamento de Capacidades

As capacidades que devem ser compartilhadas entre produtos incluem:

- Identificação e gestão de cliente;
- Canais digitais;
- Risco, compliance e antifraude;
- Dados e inteligência;
- Atendimento e operações;
- Integração com parceiros;
- Eventos de negócio;
- Ledger e rastreabilidade financeira, quando aplicável.

O compartilhamento deve ocorrer por capacidade e domínio, não por acesso direto a estruturas internas de sistemas legados.

## 7.4 Oportunidades de Simplificação

- Reduzir duplicidade de regras de cliente e produto;
- Consolidar jornadas de onboarding e ativação;
- Padronizar contratos entre domínios;
- Criar ownership por capacidade;
- Separar capacidades estratégicas de capacidades commodity;
- Evoluir integrações de forma incremental, preservando continuidade operacional.

## Artefatos

[FunctionalValueChain]  
Deve apresentar os agrupamentos funcionais da cadeia de valor, suas capacidades associadas e os pontos de compartilhamento entre crédito, conta, pagamentos, parceiros e engajamento.

---

# 8. Emerging Functionalities Assessment

## 8.1 Capacidades Emergentes

A análise de capacidades indica que as seguintes funcionalidades emergem naturalmente do cenário:

| Funcionalidade | Capacidade Relacionada | Onda Recomendada |
|---|---|---|
| Conta digital | Account Management | Primeira onda |
| Saldo e extrato | Ledger & Balance Management | Primeira onda |
| Pagamentos | Payment Processing | Primeira onda |
| Transferências | Payment Processing | Primeira onda |
| Onboarding e ativação de conta | Customer, Risk, Compliance | Primeira onda |
| Antifraude transacional | Fraud Prevention | Primeira onda |
| Monitoramento de eventos | Data, Operations, Observability | Primeira onda |
| Gestão de parceiros | Partner Management | Segunda onda |
| Motor de cashback | Rewards & Cashback | Segunda onda |
| Campanhas de engajamento | Customer Engagement | Segunda onda |
| Ofertas personalizadas | Data & Customer Intelligence | Segunda onda |
| Plataforma de produtos financeiros | Product Management, Shared Capabilities | Terceira onda |

## 8.2 Oportunidades Futuras

A Conta de Pagamentos cria base para oportunidades futuras como:

- Cross-sell de produtos de crédito;
- Ofertas personalizadas com base em comportamento transacional;
- Benefícios e campanhas com parceiros;
- Programas de fidelidade e cashback;
- Integração com ecossistemas externos;
- Evolução para jornadas financeiras mais completas.

## 8.3 Expansão do Ecossistema

A expansão do ecossistema depende da capacidade de integrar parceiros, tratar regras comerciais, identificar transações elegíveis e medir resultados. Por isso, Cashback deve ser desenvolvido como capacidade acoplada ao ecossistema transacional, e não como produto isolado.

Esse posicionamento reduz o risco de criar um novo silo de fidelização desconectado da conta, dos pagamentos e da inteligência de cliente.

## 8.4 Habilitação de Novos Produtos

A Conta de Pagamentos habilita novos produtos porque cria capacidades reutilizáveis que podem ser combinadas com o portfólio atual. Entre os exemplos estão:

- Produtos de crédito vinculados à movimentação da conta;
- Ofertas de crédito contextualizadas;
- Benefícios por comportamento transacional;
- Pacotes digitais para segmentos específicos;
- Serviços financeiros integrados a parceiros.

## 8.5 Evolução do Ecossistema Financeiro

A evolução esperada é sair de uma organização orientada a produtos isolados para uma organização orientada a capacidades financeiras reutilizáveis. Essa mudança permite que novos produtos sejam compostos a partir de capacidades já existentes, reduzindo esforço de lançamento e aumentando consistência operacional.

## Artefatos

[EmergingCapabilities]  
Deve apresentar as funcionalidades emergentes agrupadas por capacidade e onda de implementação, evidenciando quais são fundacionais e quais dependem da maturidade da plataforma.

---

# 9. Considerações Finais

A análise de subdomínios, capacidades, requisitos, fluxos de valor e cadeia funcional confirma a recomendação de priorizar Conta de Pagamentos como iniciativa principal.

Ambas as alternativas respondem ao objetivo de engajamento, mas com profundidades diferentes. Cashback gera valor relevante como mecanismo de retenção, fidelização e parceria. Entretanto, quando tratado isoladamente, possui menor capacidade de resolver os problemas estruturais de silos operacionais, baixo reuso e baixa interoperabilidade.

Conta de Pagamentos, por outro lado, estabelece capacidades estruturantes para uma plataforma financeira mais ampla: conta, saldo, extrato, pagamentos, ledger, antifraude transacional, dados de uso, parceiros e engajamento.

A recomendação é, portanto, priorizar Conta de Pagamentos como plataforma habilitadora e evoluir Cashback como capacidade complementar dentro dessa plataforma. Essa abordagem preserva o estilo arquitetural vigente em microservices, reduz riscos de transformação, evita substituição integral do core no curto prazo e cria uma base mais consistente para acelerar novos produtos financeiros.
