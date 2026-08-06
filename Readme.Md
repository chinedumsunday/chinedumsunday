<div align="center">

# Chinedum Emmanuel Sunday

### Data Engineer · Blockchain Developer

Building production data pipelines and onchain applications. B.Sc. Statistics · Certified Data Engineer.

**Open to remote data engineering roles.**

[![Website](https://img.shields.io/badge/Website-chinedumsunday.com-111111?style=flat-square&logo=googlechrome&logoColor=white)](https://chinedumsunday.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-chinedumsunday-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/chinedumsunday)
[![Twitter](https://img.shields.io/badge/X-@blocknedu-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/blocknedu)
[![Email](https://img.shields.io/badge/Email-chinedumsunday5@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:chinedumsunday5@gmail.com)
[![DataCamp](https://img.shields.io/badge/DataCamp-Certified%20Data%20Engineer-03EF62?style=flat-square&logo=datacamp&logoColor=white)](https://www.datacamp.com/certificate/DE0013787697060)

</div>

---

## About

Data engineer with a Statistics background. I build batch pipelines end to end — ingestion from messy real-world sources, orchestration with Airflow, transformation with dbt, warehousing on BigQuery — and I write down the design decisions and the tradeoffs behind them.

I also build onchain: DAML applications on Canton Network and Cairo contracts on Starknet.

**Currently:** Community Moderator at [Cantor8](https://cantor8.tech) (Canton Network) · Building the Due FX Analytics Platform · Running the MTL News pipeline in production

**Portfolio & case studies:** [chinedumsunday.com](https://chinedumsunday.com)

---

## Featured Work

### Data Engineering

<table>
<tr>
<td width="50%">

**📈 Due FX Analytics Platform** — [Repository](https://github.com/chinedumsunday/due-fx-analytics-platform)
> Production-grade batch pipeline for a Nigerian remittance startup · *in progress*

Three ingestion patterns feeding a dimensional warehouse: CBN official rates (REST API), parallel market rates (JSON API), and transaction data (watermark-based incremental extraction from PostgreSQL).

Design decisions documented as ADRs — why daily snapshots beat incremental extraction when a source exposes no date filter, why validation runs after landing rather than before. Data quality checks that catch real upstream problems: mislabelled currency rows, inverted buy/sell rates, stale feeds. Built to a **< $50/month** infrastructure budget.

`Airflow` `dbt` `BigQuery` `GCS` `PostgreSQL` `Docker` `Metabase`

</td>
<td width="50%">

**📡 DataTel** — [Repository](https://github.com/chinedumsunday)
> Telecom ingestion pipeline

24-task Airflow DAG ingesting ~101,000 records into BigQuery with idempotent MERGE loads and incremental processing. Built as the capstone for a professional data engineering programme.

`Airflow` `BigQuery` `Python` `SQL`

</td>
</tr>
<tr>
<td width="50%">

**📰 MTL News Desk** — [mytradingland.com](https://mytradingland.com)
> Production 6-layer automated news pipeline

RSS ingestion → LLM classification (Claude API) → Telegram approval bot → Laravel/Inertia.js backend. 91 keywords across five categories, with a 3–5 minute SLA on tier-one macro events (NFP, CPI, FOMC, ECB, BoJ). Running 24/7 on AWS EC2 under systemd.

`Python` `AWS EC2` `Claude API` `Laravel` `Telegram Bot API`

</td>
<td width="50%">

**🔁 ETL Pipeline Collection**
> Focused pipelines across several domains

[Crypto market data](https://github.com/chinedumsunday/coingecko_pipeline) (CoinGecko, rate limiting and validation) · [YouTube analytics](https://github.com/chinedumsunday/youtube_pipeline) (video and channel metrics) · [Weather](https://github.com/chinedumsunday/weather_pipeline) (with automated quality checks) · [Global countries](https://github.com/chinedumsunday/countries_pipeline) (multi-source aggregation).

`Python` `Pandas` `Airflow` `REST APIs`

</td>
</tr>
</table>

### Blockchain & DeFi

<table>
<tr>
<td width="50%">

**⛓️ Canton Network Applications**
> Five full-stack DAML applications

Marketplace, loan manager, treasury, loyalty, and compliance applications — each with a React frontend against Canton LocalNet. Plus nine smaller DAML projects in a dedicated learning repository.

`DAML` `Canton Network` `React` `Enterprise Blockchain`

</td>
<td width="50%">

**🚀 StarkPay**
> Onchain invoice and payment link generator

Built for the Starkzap Developer Bounty Program. Merchants generate shareable payment links settled directly onchain.

`Cairo` `Starknet` `Payments`

</td>
</tr>
<tr>
<td width="50%">

**💰 StarkSave**
> Automated savings with DCA and yield

Combines Vesu lending yield with AVNU DCA orders — automated savings that earn while you hold.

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
| **Warehouse & Databases** | BigQuery · PostgreSQL · MySQL · dimensional modelling |
| **Cloud & Infra** | GCP (BigQuery, GCS, IAM) · AWS (EC2, Lambda, S3) · Docker · Docker Compose |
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

- **Remote data engineering roles** — pipelines, orchestration, warehousing, analytics engineering
- **Contract work** on data infrastructure or Web3 projects
- **Collaborations** in fintech and developer tooling

---

<div align="center">

[![Website](https://img.shields.io/badge/chinedumsunday.com-111111?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chinedumsunday.com)
[![Email](https://img.shields.io/badge/Email-chinedumsunday5@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:chinedumsunday5@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-chinedumsunday-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/chinedumsunday)

</div>
