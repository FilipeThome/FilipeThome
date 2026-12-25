<div align="center">

# Filipe de Brito Thomé

### Staff / Senior Backend Engineer · Kotlin · Java · Python · AWS

**I design and scale distributed systems for banks and fintechs,<br>and I build the AI agent tooling that helps teams ship them faster and safer.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-filipe--thome-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/filipe-thome)
[![Email](https://img.shields.io/badge/Email-filipe.thome.dev%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:filipe.thome.dev@gmail.com)

**English** · [Português](https://github.com/FilipeThome/FilipeThome/blob/main/README.pt-BR.md)

</div>

---

## Impact in numbers

<table>
  <tr>
    <td align="center" width="20%"><h3>10+ years</h3>building backend systems for financial services</td>
    <td align="center" width="20%"><h3>US$ 2M / year</h3>saved by cutting AWS infrastructure costs by 70%</td>
    <td align="center" width="20%"><h3>99% faster</h3>one-week batch workflow turned into real-time events</td>
    <td align="center" width="20%"><h3>~5M / day</h3>transactions on a platform I hardened against cascading failures</td>
    <td align="center" width="20%"><h3>0 → 1</h3>AML platform grown to 12 auto-scalable microservices</td>
  </tr>
</table>

## About me

I am a backend engineer from Brazil working remotely with international teams. For over a decade I have built business-critical software for **SoFi, C6 Bank, AB InBev, PagBank, Santander and Itaú**: money operations, anti-money laundering, digital identity, credit card receivables and loan recovery.

My work usually starts where a system is under pressure. A monolith that no longer scales, a batch job that takes a week, a cloud bill that keeps growing, a backlog of production bugs nobody has time to chase. I like taking that kind of problem from diagnosis to architecture to production, and leaving behind a system that is observable, resilient and cheaper to run.

Today I apply the same discipline to **AI-assisted engineering**: multi-agent workflows with architecture approval, quality gates, persistent context and cost governance. The goal is for AI to produce code a senior engineer would actually approve.

## What I have delivered

**SoFi** (via Parser) · Senior Fullstack Software Engineer · Money Operations · 2024 – present

- Led support for a **new account type** in the core back-office platform, built from scratch and now used by **150+ back-office agents**.
- Led the migration of a mission-critical backend service to **Spring Boot 3** with no business disruption.
- Resolved **98%** of the critical defect and technical-debt backlog through root-cause analysis, reducing recurring incidents and on-call escalations.
- Integrated the AML microservice with **Verafin**, strengthening regulatory compliance and fraud monitoring.
- Cut page load times by **70%** by redesigning preload strategies, and reduced support tickets by **30%** with fallback and non-expiring recovery mechanisms.
- Brought Cursor AI and Claude Code into the daily workflow, raising estimated productivity by about **60%**.

**C6 Bank** (direct and via Invillia) · Senior Backend Software Engineer · AML · 2021 – 2024

- Re-architected a legacy monolith into an **event-driven platform of 12 auto-scalable microservices** with clear bounded contexts, taking AML services from 0 to 1.
- Replaced a batch workflow that took up to **one week** with real-time event processing: **99%** more efficient.
- Reduced AWS infrastructure costs by **70%**, about **US$ 2 million per year**, while keeping performance and availability.
- Built observability from the ground up (structured logs, metrics, dashboards, alerts) and applied Circuit Breaker, Retry with Exponential Backoff, Rate Limiting and Fallback on a platform handling nearly **5 million transactions per day**.
- Migrated **5M+ customer records** from MongoDB to PostgreSQL with a redesigned, normalized data model.
- Mentored six engineers; both interns were hired full time. Covered for the Technical Leader during his leave.

**AB InBev** (via Thoughtworks) · Senior Backend Software Engineer · Digital Identity · 2024

- Refactored contract and component tests with **Pact** for the authentication service.
- Built a Python reconciliation solution that found and removed **11,000+ duplicate records** left by a database migration.

## Featured projects

| Project | What it is | Stack |
| --- | --- | --- |
| [**concord**](https://github.com/FilipeThome/concord) | Semantic admission control for parallel coding agents. Agents declare intended changes before editing; Concord maps them to code symbols, follows the dependency graph and answers admit, warn or block. | Rust · MCP · tree-sitter |
| [**ai_autonomous_development**](https://github.com/FilipeThome/ai_autonomous_development) | Model-neutral multi-agent engineering system: specialized agents for architecture, implementation, testing and review, with approval gates and persistent engineering memory. | Kotlin · Java · React · MCP |
| [**ai_software_architect**](https://github.com/FilipeThome/ai_software_architect) | Turns product requirements into a reviewed architecture package: DDD, C4, ADRs, arc42, threat model and compliance, with connectors for Lucidchart, draw.io, Miro, Confluence and Notion. | Python · Agent Skills |
| [**the-trader-bot**](https://github.com/FilipeThome/the-trader-bot) | Algorithmic trading service for Binance Spot with walk-forward validation, risk-based sizing, exchange-side stops, a tamper-evident journal and an optional LLM advisor that never overrides deterministic risk controls. | Python 3.12 · FastAPI · React |
| [**reconcilie**](https://github.com/FilipeThome/reconcilie) | Marketplace reconciliation for Mercado Livre, Shopee, Amazon and Mercado Pago: matches orders, payments, settlements, payouts and fiscal documents on a PostgreSQL ledger. | Kotlin · Spring Boot · React |
| [**precision-farming**](https://github.com/FilipeThome/precision-farming) | Precision farming MVP monorepo: gateway, services, web, mobile and infrastructure. | Kotlin |

## Toolbox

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

| Area | Technologies |
| --- | --- |
| **Languages** | Kotlin, Java (7–21), Python, SQL |
| **Frameworks and APIs** | Spring Boot, Spring MVC, Spring Web, Spring Data, Javalin, Koin, REST |
| **Architecture** | Microservices, distributed systems, event-driven architecture, Clean Architecture, Domain-Driven Design |
| **Cloud and DevOps** | AWS, Kubernetes, Docker, Terraform, Argo CD, GitLab CI, Concourse CI |
| **Messaging and orchestration** | Amazon SNS and SQS, Apache Kafka, Temporal |
| **Data** | PostgreSQL, MongoDB, SQL Server, Oracle, Snowflake, dbt, Pandas |
| **Testing and quality** | JUnit, MockK, Pact |
| **Observability** | Datadog, Kibana, Splunk, Graylog |
| **Agentic and applied AI** | Multi-agent orchestration, MCP integrations, LLM tool use, persistent engineering context, AI cost governance, Claude Code, Cursor AI |

## Career path

| Period | Company | Role |
| --- | --- | --- |
| 2024 – present | **SoFi** (via Parser) | Senior Fullstack Software Engineer · Kotlin, Java, React.js |
| 2024 | **AB InBev** (via Thoughtworks) | Senior Backend Software Engineer · Java, Python |
| 2022 – 2024 | **C6 Bank** | Senior Backend Software Engineer · Kotlin, AWS |
| 2021 – 2022 | **C6 Bank** (via Invillia) | Senior Backend Software Engineer · Kotlin, AWS |
| 2020 – 2021 | **PagSeguro PagBank** (via Cadmus) | Backend Software Engineer · Java |
| 2020 | **Santander** (via NTT DATA) | Backend Software Engineer · Java |
| 2019 | **Itaú** (via IBM) | Backend Software Engineer · Java |

<details>
<summary><b>Where it started</b></summary>
<br>

Before the banks, I worked as a systems analyst with Delphi, PHP and Oracle PL/SQL, and as an IT support analyst. As a development intern at FATEC, two classmates and I finished an Android app that supports literacy for children with special needs. The project had been stalled for years, and it became our graduation work.

</details>

## Education and certifications

- **MBA in Software Engineering** · Federal University of Technology – Paraná (UTFPR) · 2021 – 2022
- **Bachelor of Technology in Systems Analysis and Development** · FATEC Ourinhos · 2013 – 2015
- **Architecting on AWS** · Amazon Web Services
- **Enterprise Design Thinking Practitioner** · IBM
- **Global Champion** · Deel & Nomad

**Languages:** Portuguese (native) · English (professional) · Spanish (basic)

## Let's talk

If you need someone who can own a backend platform end to end, from architecture to production incidents, or who can make AI agents a dependable part of your engineering process, I would be glad to hear from you.

<div align="center">

[LinkedIn](https://www.linkedin.com/in/filipe-thome) · [filipe.thome.dev@gmail.com](mailto:filipe.thome.dev@gmail.com)

</div>
