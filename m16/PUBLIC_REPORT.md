# RodaKi — Relatório Público de Progresso do Projeto

## Sistema de Gestão para o Transporte Escolar Brasileiro — Atualização de Desenvolvimento

---

## Índice

1. [Resumo Executivo](#1-resumo-executivo)
2. [O Problema](#2-o-problema)
3. [Nossa Solução: Cinco Módulos Integrados](#3-nossa-solução-cinco-módulos-integrados)
4. [Análise de Mercado](#4-análise-de-mercado)
5. [Modelo de Negócio](#5-modelo-de-negócio)
6. [Evolução nesta Etapa](#6-evolução-nesta-etapa)
7. [Diferencial Competitivo](#7-diferencial-competitivo)
8. [Roadmap](#8-roadmap)
9. [Conclusão](#9-conclusão)

---

## 1. Resumo Executivo

O **RodaKi** é um **sistema operacional completo do transportador escolar**, organizado em cinco frentes integradas — gestão financeira, gestão de frota, gestão de motoristas, operação e compliance — e já **em piloto com clientes reais**.

O sistema fechou o ciclo de ponta a ponta da relação com o cliente, do cadastro do aluno ao recebimento da mensalidade, com **integração de produção a meios de pagamento** (PIX e boleto) já operacional. Nesta etapa, o foco esteve em consolidar essa operação, aprofundar a validação de mercado com dados oficiais e segmentação regional, e refinar o modelo de negócio para um formato mais acessível e alinhado ao crescimento do cliente.

**Marcos atuais:**

- **Piloto em andamento com 3 clientes reais**, em validação ativa de uso e impacto
- **Integração de produção com gateway de pagamento** (PIX e boleto) operacional
- Ciclo completo de contrato com **assinatura eletrônica** e geração automática de cobrança
- Validação de mercado por região, com foco inicial em Minas Gerais
- Modelo de cobrança acessível, alinhado ao crescimento do cliente

---

## 2. O Problema

O transportador escolar brasileiro — em sua maioria microempreendedor com uma a três vans — administra um negócio que movimenta milhares de reais por mês usando **caderno, planilha e WhatsApp**. A informalidade da gestão tem custos concretos e mensuráveis:

- **Inadimplência elevada:** estimada entre 15% e 25% nas mensalidades do setor educacional (pesquisa Linx + Sponte, com 4.000 escolas).
- **Risco regulatório:** o transporte escolar é regido pelo Código de Trânsito Brasileiro (CTB, Art. 136) e pela Resolução CONTRAN 168, com exigência de autorização, vistoria semestral e documentação do motorista. A irregularidade gera multa e retenção do veículo.
- **Custo operacional sem visibilidade:** combustível, manutenção, salário e depreciação compõem um custo mensal relevante por veículo, e o dono raramente sabe qual van dá lucro e qual dá prejuízo.
- **Gestão fragmentada:** o transportador usa, na prática, seis ferramentas distintas para tarefas que deveriam estar em um único lugar.

O problema, portanto, não é apenas financeiro — é operacional, de frota, de pessoas e de conformidade legal, tudo administrado manualmente.

---

## 3. Nossa Solução: Cinco Módulos Integrados

O RodaKi unifica em uma única plataforma o que hoje é feito em ferramentas separadas.

### Módulo Financeiro

- Geração automática de mensalidades a partir do contrato
- Cobrança recorrente e régua de lembretes para reduzir inadimplência
- Demonstrativos contábeis (resultado, fluxo de caixa e posição patrimonial)
- Apuração fiscal orientada ao regime do Simples Nacional, com alerta de mudança de faixa
- Relatório de inadimplência e controle de despesas por categoria

### Módulo de Frota

- Cadastro de veículos com controle de valor e depreciação
- Documentos com alerta de vencimento (licenciamento, vistoria, seguro, autorização)
- Registro de manutenções e abastecimentos
- Indicadores de custo por veículo, permitindo decisão baseada em dados

### Módulo de Motoristas

- Cadastro com controle da habilitação e dos documentos exigidos pela Resolução CONTRAN 168
- Acompanhamento da pontuação da carteira, com alerta de aproximação do limite de suspensão
- Vínculo do motorista às rotas e histórico de inspeções

### Módulo de Operação

- Cadastro de escolas, alunos e responsáveis
- Planejamento de rotas com paradas e horários
- Inspeção pré-viagem (checklist) e painel operacional do dia

### Módulo de Compliance

- Acompanhamento das obrigações legais do setor em um só lugar
- Alertas antecipados de qualquer vencimento documental
- Registro auditável das operações

---

## 4. Análise de Mercado

A análise de mercado foi atualizada com dados oficiais e ganhou **segmentação regional**, refletindo a decisão de iniciar a operação por Minas Gerais.

### Tamanho do Mercado

- **66.203 empresas ativas** no CNAE 4924-8/00 (Transporte escolar) em todo o Brasil — classificação oficial do IBGE/Concla.
- **11.090 empresas em Minas Gerais** (16,7% do total nacional), segundo maior mercado do país.
- Em Minas Gerais, **Belo Horizonte concentra 930 empresas**, e as dez maiores cidades respondem por cerca de 36% do mercado estadual.

### Por que agora

- O **Pix Automático tornou-se obrigatório em outubro de 2025**, e o Banco Central cita "mensalidades escolares" como caso de uso canônico — um gatilho direto para a formalização da cobrança recorrente no setor.
- A adoção de software de gestão por pequenos negócios subiu de **27% (2018) para 47% (2025)**, segundo o SEBRAE — tendência clara de digitalização.

### Estratégia geográfica

A expansão segue um caminho conservador e financiado pela própria operação: **Minas Gerais** como mercado inicial (com canal de distribuição já identificado junto ao sindicato regional), seguido por **São Paulo** e, depois, pelos demais estados do Sudeste.

---

## 5. Modelo de Negócio

O modelo foi redesenhado para reduzir a barreira de entrada do microempreendedor e alinhar a receita ao crescimento do cliente, inspirado em plataformas como BTG Empresas e Stripe.

**Estrutura:**

- **Mensalidade base acessível** para acesso completo à plataforma, sem limite de alunos, veículos ou usuários.
- **Participação percentual decrescente** sobre o faturamento processado: quanto maior o cliente, menor o percentual — escala junto com o negócio dele.

A lógica é de alinhamento: a plataforma só cresce quando o cliente fatura mais. O modelo elimina cobranças avulsas e mantém a previsibilidade para o transportador.

**Fontes de receita complementares em estudo:**

- Intermediação de cobrança via meios de pagamento (PIX e boleto)
- Marketplace de serviços ao transportador (seguros, manutenção, combustível)
- Serviços de valor agregado, como emissão de documentos fiscais e relatórios prontos para o contador

---

## 6. Evolução nesta Etapa

### Operação em produção e piloto com clientes reais

O RodaKi deixou o ambiente de validação interna e entrou em **operação real**. A **integração de produção com o gateway de pagamento** está ativa, permitindo cobrança efetiva via PIX e boleto. O sistema está em **piloto com três clientes reais**, que utilizam a plataforma no dia a dia da operação — da matrícula do aluno ao recebimento da mensalidade. Esse piloto é a fonte primária de aprendizado de produto: cada ajuste de prioridade passa a ser orientado pelo uso efetivo, e não por suposição.

### Ciclo completo do contrato

O contrato passou a ter **assinatura eletrônica com validade jurídica** (base legal na MP 2.200-2/2001). A partir do cadastro do aluno, o sistema conduz o responsável até a assinatura e, em seguida, gera automaticamente a primeira cobrança. O ciclo do cadastro à primeira fatura passou de dias para minutos.

### Histórico e indicadores financeiros no contrato

Cada contrato agora exibe o histórico completo de cobranças e indicadores consolidados — total faturado, recebido, a receber e vencido —, dando ao transportador uma visão imediata da saúde financeira daquele cliente.

### Refinamento das telas de uso diário

As telas mais usadas foram reorganizadas para destacar a informação que orienta a decisão, com indicadores no topo e dados consolidados. A tela do motorista passou a reunir documentação, pontuação da habilitação, rotas e inspeções em uma única visão.

### Estabilização e usabilidade

Melhorias de usabilidade na busca das listagens e estabilização geral do sistema garantiram uma experiência fluida e consistente.

---

## 7. Diferencial Competitivo

As soluções existentes no mercado atacam partes isoladas do problema — algumas focam apenas em rastreamento, outras apenas em cobrança, outras em grandes frotas corporativas.

O RodaKi se diferencia por ser **vertical e completo**:

- **Especializado no transporte escolar** (CNAE 4924-8/00), não um sistema genérico adaptado
- **Conformidade legal nativa** (CTB, CONTRAN 168, Simples Nacional), embutida no produto
- **Cobertura de ponta a ponta**: financeiro, frota, motorista, operação e compliance em uma única plataforma
- **Conhecimento de domínio**: o projeto nasce de uma vivência real de 17 anos no setor

---

## 8. Roadmap

### Prioridade imediata: experiência mobile

O aplicativo móvel sempre fez parte da visão do produto. A escolha consciente foi **priorizar a plataforma web** para entregar primeiro a amplitude de funcionalidades que resolve a maior parte das dores do transportador — financeiro, frota, motorista, operação e compliance. Com esse núcleo validado e em piloto, a experiência mobile passa a ser a próxima camada: revisão das telas de uso diário (cobrança, alertas, inspeção do motorista e painel) para um padrão **mobile-first**, e aplicativos dedicados para o motorista e para o responsável, que são os perfis mais móveis do ecossistema.

### Expansão do piloto

- Ampliação da base de clientes a partir dos três pilotos atuais
- Aprofundamento da coleta de métricas de uso e impacto (redução de inadimplência, tempo administrativo e visibilidade de custos)
- Estruturação do canal de distribuição em Minas Gerais

### Diversificação de receita

- Intermediação de cobrança via meios de pagamento (participação sobre transações)
- Marketplace de serviços ao transportador (seguros, manutenção, combustível)
- Serviços de valor agregado, como emissão de documentos fiscais e relatórios prontos para o contador

### Evolução funcional

- Relatórios customizados e exportação de dados
- Integração com provedor de assinatura eletrônica certificado para escala comercial

---

## 9. Conclusão

O RodaKi consolidou-se como um **sistema completo e integrado** de gestão do transporte escolar — com o ciclo de relacionamento com o cliente fechado de ponta a ponta, integração de pagamento em produção, mercado validado por região com fonte oficial e um modelo de negócio acessível e alinhado ao crescimento do cliente. Mais do que validação técnica, o produto já está **em uso real, em piloto com três clientes**.

A próxima etapa concentra-se na experiência mobile, na ampliação do piloto e na diversificação das fontes de receita — transformando o uso real atual em escala.

**Estamos construindo o futuro do transporte escolar brasileiro, com base em uso real, dados sólidos e conhecimento profundo do setor.**

---

**Desenvolvido por:** Equipe RodaKi

**Status:** Em piloto com clientes reais, com integração de pagamento em produção
