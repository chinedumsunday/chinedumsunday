<div align="center">

# Chinedum Emmanuel Sunday

### Data Engineer · Real-time & Batch Pipelines · Blockchain Developer

I build data pipelines that run in production: real-time ingestion, LLM-assisted processing with quality gates, and batch warehousing on GCP. B.Sc. Statistics · Certified Data Engineer.

**Open to remote data engineering roles.**

[![Website](https://img.shields.io/badge/Website-chinedumsunday.com-111111?style=flat-square&logo=googlechrome&logoColor=white)](https://chinedumsunday.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-chinedumsunday-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/chinedumsunday)
[![X](https://img.shields.io/badge/X-@chinedum__e__s-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/chinedum_e_s)
[![Email](https://img.shields.io/badge/Email-chinedumsunday5@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:chinedumsunday5@gmail.com)
[![DataCamp](https://img.shields.io/badge/DataCamp-Certified%20Data%20Engineer-03EF62?style=flat-square&logo=datacamp&logoColor=white)](https://www.datacamp.com/certificate/DE0013787697060)

</div>

---

## About

Data engineer with a Statistics background. I build pipelines end to end, from messy real-world sources to something people can rely on:

- **Real-time:** streaming news and market data through LLM classification, deduplication and validation gates, with a human approval step and a minutes-level SLA.
- **Batch:** orchestration with Airflow, transformation with dbt, warehousing on BigQuery, with design decisions and tradeoffs written down as ADRs.
- **Onchain:** DAML applications on Canton Network and Cairo contracts on Starknet.

I care about the unglamorous parts: idempotent loads, data quality checks that catch real upstream problems, tests, CI and clear docs.

**Currently:** Community Moderator at [Cantor8](https://cantor8.tech) (Canton Network) · Building the Due FX Analytics Platform · Maintaining [newsdesk](https://github.com/chinedumsunday/newsdesk) (open source)

**Portfolio & case studies:** [chinedumsunday.com](https://chinedumsunday.com)

---

## Featured Work

### Data Engineering

<table>
<tr>
<td width="50%">

**📰 newsdesk** — [Repository](https://github.com/chinedumsunday/newsdesk)
> Real-time news pipeline with quality gates and human-in-the-loop approval · *v1.0.0*

Ingests RSS, JSON APIs, X and official economic calendars, then runs every story through cross-source event grouping and dedup, release verification against official data, entity and date correction, and boilerplate filtering before Claude-assisted classification, tiering and Telegram approval. Publish lock with read-back, source-health and SLA alerts, secret redaction in logs. Pluggable sources, LLM providers and publishers.

**182 tests** · CI on Python 3.11–3.13 · Docker · MIT

`Python` `Claude API` `SQLite/Postgres` `Docker` `GitHub Actions` `Telegram Bot API`

</td>
<td width="50%">

**📈 Due FX Analytics Platform** — [Repository](https://github.com/chinedumsunday/due-fx-analytics-platform)
> Production-grade batch pipeline for a Nigerian remittance startup · *in progress*

Three ingestion patterns feeding a dimensional warehouse: CBN official rates (REST API), parallel market rates (JSON API), and transaction data (watermark-based incremental extraction from PostgreSQL).

Design decisions documented as ADRs. Data quality checks that catch real upstream problems: mislabelled currency rows, inverted buy/sell rates, stale feeds. Built to a **< $50/month** infrastructure budget.

`Airflow` `dbt` `BigQuery` `GCS` `PostgreSQL` `Docker` `Metabase`

</td>
</tr>
<tr>
<td width="50%">

**📡 DataTel** — [Repository](https://github.com/chinedumsunday/Altschool-karatu-capsone-datatel-project)
> Telecom ingestion pipeline

24-task Airflow DAG ingesting ~101,000 records into BigQuery with idempotent MERGE loads and incremental processing. Built as the capstone for a professional data engineering programme.

`Airflow` `BigQuery` `Python` `SQL`

</td>
<td width="50%">

**🔁 ETL Pipeline Collection**
> Focused pipelines across several domains

[Crypto market data](https://github.com/chinedumsunday/coingecko_pipeline) (CoinGecko, rate limiting and validation) · [YouTube analytics](https://github.com/chinedumsunday/youtube_pipeline) (video and channel metrics) · [Weather](https://github.com/chinedumsunday/weather_pipeline) (with automated quality checks) · [Global countries](https://github.com/chinedumsunday/countries_pipeline) (multi-source aggregation) · [Financial reconciliation](https://github.com/chinedumsunday/financial-reconciliation-pipeline).

`Python` `Pandas` `Airflow` `REST APIs`

</td>
</tr>
</table>

### Blockchain & DeFi

Web3 updates on X: [@blocknedu](https://x.com/blocknedu)

<table>
<tr>
<td width="50%">

**⛓️ Canton Network Applications** — [Marketplace](https://github.com/chinedumsunday/canton-marketplace) · [Loyalty](https://github.com/chinedumsunday/canton-loyalty) · [Treasury](https://github.com/chinedumsunday/canton-treasury_practice) · [DAML lessons](https://github.com/chinedumsunday/daml-lessons)
> Three full-stack DAML applications plus a DAML learning repo

Marketplace, loyalty and treasury applications, each with DAML contracts and a React frontend against Canton LocalNet. Plus a learning repository of about 28 DAML modules and tests, including lending and onboarding models.

`DAML` `Canton Network` `React` `Enterprise Blockchain`

</td>
<td width="50%">

**🚀 StarkPay** — [Repository](https://github.com/chinedumsunday/StarkPay) · [Live demo](https://stark-pay-beta.vercel.app)
> Gasless invoice payments on Starknet

Submitted to the WP1 Developer Bounty (Builder Track). Anyone can create a shareable payment link and get paid onchain in seconds, while clients pay with just their email: no wallet, seed phrase or gas tokens.

`Cairo` `Starknet` `Payments`

</td>
</tr>
<tr>
<td width="50%">

**💰 StarkSave**
> Automated savings with DCA and yield

Combines Vesu lending yield with AVNU DCA orders: automated savings that earn while you hold.

`Cairo` `Vesu` `AVNU` `DeFi`

</td>
<td width="50%">

**🏦 Stablecoin Payment API**
> Cross-border payment middleware on Stellar

API-first stablecoin infrastructure for the NGN/USD corridor. A clean REST interface abstracting blockchain complexity.

`Stellar` `Stablecoins` `REST API` `Fintech`

</td>
</tr>
</table>

---

## Tools

| Category | Technologies |
|----------|-------------|
| **Languages** | Python · SQL · JavaScript/TypeScript · Cairo · DAML · Solidity · PHP |
| **Orchestration & Transform** | Apache Airflow · dbt · Pandas · Spark |
| **Warehouse & Databases** | BigQuery · PostgreSQL · MySQL · SQLite · dimensional modelling |
| **Real-time & LLM** | RSS/API/X ingestion · Claude API · event grouping & dedup · Telegram Bot API |
| **Cloud & Infra** | GCP (BigQuery, GCS, IAM) · AWS (EC2, Lambda, S3) · Docker · Docker Compose · systemd |
| **Quality & Delivery** | pytest · ruff · GitHub Actions CI · gitleaks |
| **BI & Monitoring** | Metabase · Grafana · Cloud Monitoring |
| **Blockchain** | Canton Network · Starknet · Stellar · Ethereum |

---

## Education & Certifications

| Credential | Institution | Details |
|------------|-------------|---------|
| **Professional Diploma, Data Engineering** | [AltSchool Africa](https://altschoolafrica.com) | Awarded 2026 |
| **Professional Data Engineer** | [DataCamp](https://www.datacamp.com/certificate/DE0013787697060) | Certification ID DE0013787697060 |
| **B.Sc. Statistics** | University of Nigeria, Nsukka | Data analysis, probability theory, quantitative methods |

---

## Open To

- **Remote data engineering roles**: pipelines, orchestration, warehousing, analytics engineering, LLM data pipelines
- **Contract work** on data infrastructure, automation or Web3 projects
- **Collaborations** in fintech and developer tooling

---

<div align="center">

[![Website](https://img.shields.io/badge/chinedumsunday.com-111111?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chinedumsunday.com)
[![Email](https://img.shields.io/badge/Email-chinedumsunday5@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:chinedumsunday5@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-chinedumsunday-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/chinedumsunday)

</div>
