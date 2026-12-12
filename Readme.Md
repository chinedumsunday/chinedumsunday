<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="Chinedum Emmanuel Sunday: Data Engineer, real-time and batch pipelines. Open to remote data engineering roles." src="./assets/banner-dark.svg" width="100%">
</picture>

<p align="center">
  <a href="https://chinedumsunday.com"><img src="https://img.shields.io/badge/Portfolio-chinedumsunday.com-1A2E4A?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/chinedumsunday"><img src="https://img.shields.io/badge/LinkedIn-chinedumsunday-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:chinedumsunday5@gmail.com"><img src="https://img.shields.io/badge/Email-Get%20in%20touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://x.com/chinedum_e_s"><img src="https://img.shields.io/badge/X-@chinedum__e__s-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"></a>
  <a href="https://chinedumsunday.com/uploads/Chinedum_Sunday_Data_Engineer_CV.pdf"><img src="https://img.shields.io/badge/CV-Download-0E7FC0?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Download CV"></a>
</p>

---

### 👋 About

Data engineer with a **B.Sc. in Statistics** and a **Professional Diploma in Data Engineering**. I build pipelines end to end, and I care most about the parts that make data trustworthy:

- ⚡ **Real-time:** streaming news and market data through deduplication, validation gates and LLM classification, with a human approval step before anything publishes.
- 🏗️ **Batch:** Airflow orchestration, dbt transformation and BigQuery warehousing on GCP, with design decisions written down as ADRs.
- ✅ **Quality:** idempotent loads, data tests that catch real upstream problems, CI on every push, clear docs.
- ⛓️ **Onchain:** DAML applications on Canton Network and Cairo on Starknet.

**Now:** Community Moderator at [Cantor8](https://cantor8.tech) (Canton Network) · Maintaining [newsdesk](https://github.com/chinedumsunday/newsdesk) · Open to **remote data engineering roles**

---

### 🚀 Featured: [newsdesk](https://github.com/chinedumsunday/newsdesk)

**A real-time news pipeline that refuses to publish anything it can't verify.** It ingests RSS, JSON APIs, X and official economic calendars, drafts stories with an LLM, and runs every item through deterministic gates before a human approves it.

<p>
  <img src="https://img.shields.io/badge/tests-182%20passing-2ea44f?style=flat-square" alt="182 tests">
  <img src="https://img.shields.io/badge/CI-Python%203.11%20%7C%203.12%20%7C%203.13-0E7FC0?style=flat-square&logo=githubactions&logoColor=white" alt="CI">
  <img src="https://img.shields.io/badge/Docker-ready-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/license-MIT-1A2E4A?style=flat-square" alt="MIT">
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/newsdesk-flow-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/newsdesk-flow-light.svg">
  <img alt="newsdesk pipeline: sources, normalise, group and dedup, LLM classify, quality gates, tier, Telegram approval, publish with read-back. Failed items are held with a reason." src="./assets/newsdesk-flow-dark.svg" width="100%">
</picture>

- **One event, one story:** cross-source grouping and dedup, so three wires reporting the same release become a single post.
- **Verified, not guessed:** figures are checked against the official calendar, names and dates are corrected, and LLM boilerplate is blocked.
- **Nothing silently lost:** a hold-with-reason state machine means every story is either published or held with a visible reason.
- **Built to run:** source-health and SLA alerts, secret redaction in logs, pluggable sources, LLMs and publishers.

---

### 🧱 More work

<table>
<tr>
<td width="50%" valign="top">

#### 📈 [Due FX Analytics Platform](https://github.com/chinedumsunday/due-fx-analytics-platform)
Simulated Nigerian fintech remittance analytics on GCP. Three ingestion patterns (REST, JSON, watermark-based incremental from PostgreSQL) into a dimensional BigQuery warehouse. **36 dbt tests** catch mislabelled currency rows, inverted rates and stale feeds. Built to a **< $50/month** budget.

`Airflow` `dbt` `BigQuery` `PostgreSQL` `Metabase`

</td>
<td width="50%" valign="top">

#### 📡 [DataTel](https://github.com/chinedumsunday/Altschool-karatu-capsone-datatel-project)
Telecom ingestion pipeline, my AltSchool capstone. A **24-task Airflow DAG** loading **~101,000 records** from PostgreSQL into BigQuery, with quality checks, incremental staging and idempotent MERGE loads for safe re-runs. Fully Dockerised.

`Airflow` `BigQuery` `PostgreSQL` `Docker`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 💳 [Payment Reconciliation](https://github.com/chinedumsunday/financial-reconciliation-pipeline)
Cleans messy multi-provider payment logs (five amount formats, test orders, retries), archives raw events to MongoDB for audit, and reconciles payments against bank settlements in SQL to surface orphans and the discrepancy gap.

`Python` `PostgreSQL` `MongoDB` `SQL`

</td>
<td width="50%" valign="top">

#### 🔁 ETL collection
Focused pipelines with validation and logging: [CoinGecko](https://github.com/chinedumsunday/coingecko_pipeline) (rate limiting) · [YouTube](https://github.com/chinedumsunday/youtube_pipeline) · [Weather](https://github.com/chinedumsunday/weather_pipeline) · [Countries](https://github.com/chinedumsunday/countries_pipeline) (quality checks) · [Last.fm](https://github.com/chinedumsunday/lastfm_pipeline)

`Python` `pandas` `REST APIs` `SQLite`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### ⛓️ Canton Network apps
Three full-stack apps, [Marketplace](https://github.com/chinedumsunday/canton-marketplace), [Loyalty](https://github.com/chinedumsunday/canton-loyalty) and [Treasury](https://github.com/chinedumsunday/canton-treasury_practice), with DAML contracts and React frontends on Canton LocalNet, plus [~28 DAML modules](https://github.com/chinedumsunday/daml-lessons) including lending and onboarding models.

`DAML` `Canton` `React`

</td>
<td width="50%" valign="top">

#### 🚀 [StarkPay](https://github.com/chinedumsunday/StarkPay) · [live demo](https://stark-pay-beta.vercel.app)
Gasless invoice payments on Starknet. Share a payment link and clients pay with just their email: no wallet, seed phrase or gas tokens. WP1 Developer Bounty submission.

`Cairo` `Starknet` `TypeScript`

</td>
</tr>
</table>

<sub>Web3 updates on X: <a href="https://x.com/blocknedu">@blocknedu</a></sub>

---

### 🛠️ Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL">
  <img src="https://img.shields.io/badge/Apache%20Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white" alt="Airflow">
  <img src="https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white" alt="dbt">
  <img src="https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white" alt="BigQuery">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas">
  <br>
  <img src="https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="GCP">
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Metabase-509EE3?style=flat-square&logo=metabase&logoColor=white" alt="Metabase">
  <img src="https://img.shields.io/badge/Claude%20API-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude API">
  <img src="https://img.shields.io/badge/Telegram%20Bot%20API-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram">
  <br>
  <img src="https://img.shields.io/badge/DAML-1A2E4A?style=flat-square" alt="DAML">
  <img src="https://img.shields.io/badge/Canton%20Network-0E7FC0?style=flat-square" alt="Canton">
  <img src="https://img.shields.io/badge/Cairo%20%C2%B7%20Starknet-0C0C4F?style=flat-square" alt="Starknet">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
</p>

---

### 🎓 Education & certifications

- 🏅 **Professional Data Engineer**, [DataCamp](https://www.datacamp.com/certificate/DE0013787697060) · ID DE0013787697060
- 🎓 **Professional Diploma, Data Engineering**, [AltSchool Africa](https://altschoolafrica.com) · 2026
- 📊 **B.Sc. Statistics**, University of Nigeria, Nsukka
- 🏆 **Cresco by Hanu Scholarship**

---

<p align="center">
  <b>Hiring for data engineering?</b> I'd love to hear about it.<br>
  <a href="mailto:chinedumsunday5@gmail.com">chinedumsunday5@gmail.com</a> · <a href="https://chinedumsunday.com">chinedumsunday.com</a> · <a href="https://www.linkedin.com/in/chinedumsunday">LinkedIn</a>
</p>
