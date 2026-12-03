<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=28&duration=3000&pause=1000&color=7AA2F7&center=true&vCenter=true&width=650&lines=Hi%2C+I'm+Gautam+Singh;Software+Engineer;Backend%2C+Machine+Learning+%26+Cloud" alt="Typing SVG" />

<p>
  <a href="https://gautamstar.github.io/portfolio/"><img src="https://img.shields.io/badge/Portfolio-7AA2F7?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/gautam-singh-cs/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:gautamsingh2189@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<img src="https://raw.githubusercontent.com/Gautamstar/Gautamstar/main/assets/pipeline.svg" alt="Ingest, store, transform, model, serve" width="100%" />

</div>

---

### About

```python
class Gautam:
    role      = "Software Engineer"
    location  = "Guelph, Ontario, Canada"
    education = "Bachelor of Computer Science (Honours), Conestoga College"
    focus     = ["backend systems", "machine learning", "cloud infrastructure"]
    open_to   = "Software engineering roles in backend, machine learning and data engineering"
```

- Software engineer who builds backend services, machine learning tools and the cloud infrastructure they run on, and ships them to real users.
- Currently a **Machine Learning Intern at Sphere Global**, building internal data and machine learning tooling for the team.
- Won **1st place in Track 2 at K-Dub Hacks 2026** with Origin Vault, a trade-compliance app my team of three built in 48 hours.
- Recent work: FitFileSize (live web app, API, MCP server and Chrome extension), Cairn (serverless Rust analytics on AWS), Distill (local vision-model document extraction) and Context Lens (a Claude Code plugin).
- Off keyboard: rugby, and the Tour de Guelph 75K every year.

---

### Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)

**Data & ML**

![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![Spark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Prefect](https://img.shields.io/badge/Prefect-070E10?style=flat-square&logo=prefect&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)

**Backend & Web**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)

**Infra & Data Stores**

![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

---

### Featured Projects

| Project | What it does | Stack |
| :--- | :--- | :--- |
| **[FitFileSize](https://fitfilesize.com)** <br> Live | Compress a PDF or image to fit under a target file size, available as a web app, REST API, MCP server and Chrome extension across 7 formats. Predictive quality estimation sped up the image pipeline 54% (a 5 MB photo went from 9.2 s to 4.2 s), and speculative background compression cut the wait after clicking Compress from 3.9 s to 0.3 s. FastAPI and two Redis/RQ workers run in Docker Compose on a VPS behind a Cloudflare Tunnel. <br> *[Code](https://github.com/Gautamstar/fitfilesize)* · *[Chrome extension](https://chromewebstore.google.com/detail/fitfilesize-resize-photo/eggaonpddehbhjcmckfkgfalnhbkoppi)* | `FastAPI` `Redis` `React` `TypeScript` `Docker` `MCP` |
| **[StateHelm](https://gautamstar.github.io/statehelm/)** <br> Project site | Self-hosted workflow engine that runs AWS Step Functions state machines on PostgreSQL, driven by the standard AWS CLI and boto3. Survived a 3-replica crash test (200 of 200 runs finished with 8 processes killed mid-run) and passes 29 of 29 boto3 API checks, with about 280 Java tests in CI. <br> *[Code](https://github.com/Gautamstar/statehelm)* | `Java 21` `Spring Boot` `PostgreSQL` `React` `Docker` |
| **[Cairn](https://d1fspum1n48e1s.cloudfront.net/)** <br> Live | Privacy-first web analytics: a Rust ingest path on AWS Lambda that records pageviews, referrers, and device breakdowns with no cookies and no consent banner. Visitor IDs are a keyed BLAKE3 hash under a salt that rotates daily, so the same person is unrecognizable tomorrow by construction, and no IP address is ever stored. One DynamoDB write per event, 5.1 ms warm, 41 Terraform-managed resources tracking three live sites at zero steady-state cost. <br> *[Code](https://github.com/Gautamstar/cairn)* | `Rust` `AWS Lambda` `DynamoDB` `CloudFront` `Terraform` |
| **[Distill](https://github.com/Gautamstar/distill)** | Invoice and receipt extraction around a locally hosted Qwen2.5-VL vision model, raising field accuracy from 80% to 97% and routing low-confidence fields to manual review. 175 pytest tests and a CI check that fails the build if benchmark accuracy drops. Runs on one local GPU at $0 per document. | `Python` `PyTorch` `FastAPI` `Pydantic` `Docker` |
| **[Context Lens](https://github.com/Gautamstar/context-lens)** <br> Claude Code plugin | Shows context-window usage and where the tokens go. An ablation mode replays the last request without each large context block to show which ones change the output, with a cost estimate to confirm before any paid model call. | `TypeScript` `React` |
| **[Origin Vault](https://github.com/lokomurdok89/HackthonSpurs)** <br> K-Dub Hacks 2026, 1st place | Trade-compliance app built in 48 hours with a team of three. It reads invoices and certificates with OCR, flags duplicate payments, recoverable surtaxes and expiring certificates, and holds buyer links until every origin claim is approved. I built the React and TypeScript frontend. | `React` `TypeScript` `.NET` `PostgreSQL` `OCR` |
| **[The Almanac](https://github.com/NolanMM/Capstones_Stock_Prediction)** <br> Team capstone | Three tier medallion pipeline on Databricks + ADF. LSTM forecasts next day price from 11,213 sliding windows. Served via Django REST to a web and Flutter client. <br> *[Project site](https://github.com/Gautamstar/almanac-predictor)* | `Databricks` `PySpark` `Azure SQL` `PyTorch` `Django` `Flutter` |
| **[Financial Document Q&A](https://github.com/Gautamstar/rag-financial-qa)** <br> RAG | Hybrid BM25 + FAISS retrieval with reciprocal rank fusion over SEC 10-K filings. Token streaming, company filters, RAGAS evaluated. | `LangChain` `FAISS` `FastAPI` `Docker` |
| **[EDA Web Service](https://eda-proj.vercel.app)** <br> Live | Upload a CSV, get semantic type inference, quality flags, and per column charts. Bundle trimmed 5.1 MB to 1.8 MB. | `FastAPI` `React` `Supabase` `Plotly` |

---

### Open Source

- **[actualbudget/actual #8603](https://github.com/actualbudget/actual/pull/8603)** (merged): fixed a silent failure in a widely used open-source personal finance app, returning a proper error when a password change is attempted with no password method set.

---

### GitHub Stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=Gautamstar&show_icons=true&include_all_commits=true&count_private=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=7AA2F7&icon_color=7AA2F7" alt="GitHub stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Gautamstar&layout=compact&langs_count=8&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=7AA2F7&hide=jupyter%20notebook" alt="Top languages" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Gautamstar&theme=tokyo-night&hide_border=true&bg_color=0D1117&color=7AA2F7&line=7AA2F7&point=FFFFFF&area=true" alt="Activity graph" width="98%" />

</div>

---

<div align="center">

<sub>Open to software engineering roles in backend, machine learning and data engineering. Reach me at <a href="mailto:gautamsingh2189@gmail.com">gautamsingh2189@gmail.com</a>.</sub>

</div>
