<div align="center">

# Filipe de Brito Thomé

### Engenheiro de Software Backend Staff / Sênior · Kotlin · Java · Python · AWS

**Projeto e escalo sistemas distribuídos para bancos e fintechs,<br>e construo as ferramentas de agentes de IA que ajudam times a entregar com mais velocidade e segurança.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-filipe--thome-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/filipe-thome)
[![Email](https://img.shields.io/badge/Email-filipe.thome.dev%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:filipe.thome.dev@gmail.com)

[English](https://github.com/FilipeThome) · **Português**

</div>

---

## Impacto em números

<table>
  <tr>
    <td align="center" width="20%"><h3>10+ anos</h3>construindo sistemas backend para o setor financeiro</td>
    <td align="center" width="20%"><h3>US$ 2 mi / ano</h3>economizados ao reduzir em 70% o custo de infraestrutura AWS</td>
    <td align="center" width="20%"><h3>99% mais rápido</h3>um batch de uma semana transformado em eventos em tempo real</td>
    <td align="center" width="20%"><h3>~5 mi / dia</h3>transações em uma plataforma que blindei contra falhas em cascata</td>
    <td align="center" width="20%"><h3>0 → 1</h3>plataforma de PLD levada a 12 microsserviços autoescaláveis</td>
  </tr>
</table>

## Sobre mim

Sou engenheiro backend, brasileiro, e trabalho de forma remota com times internacionais. Há mais de uma década construo software crítico para o negócio de empresas como **SoFi, C6 Bank, AB InBev, PagBank, Santander e Itaú**: operações financeiras, prevenção à lavagem de dinheiro (PLD/AML), identidade digital, recebíveis de cartão de crédito e recuperação de crédito.

Meu trabalho costuma começar onde um sistema está sob pressão. Um monólito que não escala mais, um batch que leva uma semana, uma conta de nuvem que só cresce, um backlog de bugs de produção que ninguém tem tempo de investigar. Gosto de levar esse tipo de problema do diagnóstico à arquitetura e à produção, e de deixar para trás um sistema observável, resiliente e mais barato de operar.

Hoje aplico a mesma disciplina à **engenharia assistida por IA**: fluxos multiagente com aprovação de arquitetura, quality gates, contexto persistente e governança de custo. O objetivo é que a IA produza código que um engenheiro sênior realmente aprovaria.

## O que eu entreguei

**SoFi** (via Parser) · Engenheiro de Software Fullstack Sênior · Money Operations · 2024 – atual

- Liderei o suporte a um **novo tipo de conta** na plataforma central de back-office, construído do zero e hoje usado por **mais de 150 agentes de back-office**.
- Liderei a migração de um serviço backend de missão crítica para **Spring Boot 3**, sem impacto para o negócio.
- Resolvi **98%** do backlog de defeitos críticos e dívida técnica com análise de causa raiz, reduzindo incidentes recorrentes e acionamentos de plantão.
- Integrei o microsserviço de PLD à plataforma **Verafin**, reforçando a conformidade regulatória e o monitoramento de fraudes.
- Reduzi em **70%** o tempo de carregamento de telas ao redesenhar as estratégias de pré-carregamento, e em **30%** os chamados de suporte com mecanismos de fallback e recuperação sem expiração.
- Levei Cursor AI e Claude Code para o fluxo diário de engenharia, com ganho estimado de cerca de **60%** em produtividade.

**C6 Bank** (direto e via Invillia) · Engenheiro de Software Backend Sênior · PLD/AML · 2021 – 2024

- Rearquitetei um monólito legado em uma **plataforma orientada a eventos com 12 microsserviços autoescaláveis** e bounded contexts bem definidos, levando os serviços de PLD de 0 a 1.
- Substituí um fluxo batch que levava até **uma semana** por processamento de eventos em tempo real: **99%** mais eficiente.
- Reduzi em **70%** o custo de infraestrutura AWS, cerca de **US$ 2 milhões por ano**, mantendo desempenho e disponibilidade.
- Construí a observabilidade do zero (logs estruturados, métricas, dashboards, alertas) e apliquei Circuit Breaker, Retry com Exponential Backoff, Rate Limiting e Fallback em uma plataforma com quase **5 milhões de transações por dia**.
- Migrei **mais de 5 milhões de registros de clientes** de MongoDB para PostgreSQL, com um modelo de dados redesenhado e normalizado.
- Mentorei seis engenheiros; os dois estagiários foram efetivados. Substituí o Líder Técnico durante as férias dele.

**AB InBev** (via Thoughtworks) · Engenheiro de Software Backend Sênior · Identidade Digital · 2024

- Refatorei os testes de contrato e de componente com **Pact** no serviço de autenticação.
- Construí em Python uma solução de reconciliação que identificou e removeu **mais de 11.000 registros duplicados** deixados por uma migração de banco de dados.

## Projetos em destaque

| Projeto | O que é | Stack |
| --- | --- | --- |
| [**concord**](https://github.com/FilipeThome/concord) | Controle de admissão semântico para agentes de código em paralelo. Os agentes declaram as mudanças pretendidas antes de editar; o Concord as mapeia para símbolos do código, percorre o grafo de dependências e responde admitir, alertar ou bloquear. | Rust · MCP · tree-sitter |
| [**ai_autonomous_development**](https://github.com/FilipeThome/ai_autonomous_development) | Sistema de engenharia multiagente independente de modelo: agentes especializados em arquitetura, implementação, testes e revisão, com gates de aprovação e memória persistente de engenharia. | Kotlin · Java · React · MCP |
| [**ai_software_architect**](https://github.com/FilipeThome/ai_software_architect) | Transforma requisitos de produto em um pacote de arquitetura revisado: DDD, C4, ADRs, arc42, modelo de ameaças e compliance, com conectores para Lucidchart, draw.io, Miro, Confluence e Notion. | Python · Agent Skills |
| [**the-trader-bot**](https://github.com/FilipeThome/the-trader-bot) | Serviço de trading algorítmico para Binance Spot com validação walk-forward, dimensionamento de posição por risco, stops na própria exchange, diário de execução à prova de adulteração e um consultor LLM opcional que nunca se sobrepõe aos controles determinísticos de risco. | Python 3.12 · FastAPI · React |
| [**reconcilie**](https://github.com/FilipeThome/reconcilie) | Conciliação de marketplaces para Mercado Livre, Shopee, Amazon e Mercado Pago: cruza pedidos, pagamentos, liquidações, repasses e documentos fiscais em um ledger PostgreSQL. | Kotlin · Spring Boot · React |
| [**precision-farming**](https://github.com/FilipeThome/precision-farming) | Monorepo de MVP de agricultura de precisão: gateway, serviços, web, mobile e infraestrutura. | Kotlin |

## Ferramentas

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Java](https://img.shields.io/badge/Java_7--21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)

| Área | Tecnologias |
| --- | --- |
| **Linguagens** | Kotlin, Java (7–21), Python, SQL |
| **Frameworks e APIs** | Spring Boot, Spring MVC, Spring Web, Spring Data, Javalin, Koin, REST |
| **Arquitetura** | Microsserviços, sistemas distribuídos, arquitetura orientada a eventos, Clean Architecture, Domain-Driven Design |
| **Cloud e DevOps** | AWS, Kubernetes, Docker, Terraform, Argo CD, GitLab CI, Concourse CI |
| **Mensageria e orquestração** | Amazon SNS e SQS, Apache Kafka, Temporal |
| **Dados** | PostgreSQL, MongoDB, SQL Server, Oracle, Snowflake, dbt, Pandas |
| **Testes e qualidade** | JUnit, MockK, Pact |
| **Observabilidade** | Datadog, Kibana, Splunk, Graylog |
| **IA aplicada e agentes** | Orquestração multiagente, integrações MCP, uso de ferramentas por LLM, contexto persistente de engenharia, governança de custo de IA, Claude Code, Cursor AI |

## Trajetória

| Período | Empresa | Cargo |
| --- | --- | --- |
| 2024 – atual | **SoFi** (via Parser) | Engenheiro de Software Fullstack Sênior · Kotlin, Java, React.js |
| 2024 | **AB InBev** (via Thoughtworks) | Engenheiro de Software Backend Sênior · Java, Python |
| 2022 – 2024 | **C6 Bank** | Engenheiro de Software Backend Sênior · Kotlin, AWS |
| 2021 – 2022 | **C6 Bank** (via Invillia) | Engenheiro de Software Backend Sênior · Kotlin, AWS |
| 2020 – 2021 | **PagSeguro PagBank** (via Cadmus) | Engenheiro de Software Backend · Java |
| 2020 | **Santander** (via NTT DATA) | Engenheiro de Software Backend · Java |
| 2019 | **Itaú** (via IBM) | Engenheiro de Software Backend · Java |

<details>
<summary><b>Onde tudo começou</b></summary>
<br>

Antes dos bancos, trabalhei como analista de sistemas com Delphi, PHP e Oracle PL/SQL, e como analista de suporte de TI. Como estagiário de desenvolvimento na FATEC, concluí com dois colegas um aplicativo Android de apoio à alfabetização de crianças com necessidades especiais. O projeto estava parado havia anos e se tornou nosso trabalho de graduação.

</details>

## Formação e certificações

- **MBA em Engenharia de Software** · Universidade Tecnológica Federal do Paraná (UTFPR) · 2021 – 2022
- **Tecnólogo em Análise e Desenvolvimento de Sistemas** · FATEC Ourinhos · 2013 – 2015
- **Architecting on AWS** · Amazon Web Services
- **Enterprise Design Thinking Practitioner** · IBM
- **Global Champion** · Deel & Nomad

**Idiomas:** Português (nativo) · Inglês (profissional) · Espanhol (básico)

## Vamos conversar

Se você precisa de alguém que assuma uma plataforma backend de ponta a ponta, da arquitetura aos incidentes de produção, ou que torne agentes de IA uma parte confiável do seu processo de engenharia, vou gostar de conversar.

<div align="center">

[LinkedIn](https://www.linkedin.com/in/filipe-thome) · [filipe.thome.dev@gmail.com](mailto:filipe.thome.dev@gmail.com)

</div>
