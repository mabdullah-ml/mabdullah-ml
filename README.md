# Abdullah Mamun, Ph.D.

**Senior Generative AI / LLM Engineer · Forward-Deployed AI Engineer (FDE) · Cloud & Data Architect**

[![Location](https://img.shields.io/badge/Location-Tokyo%2C%20Japan%20(UTC%2B9)-2ea44f?style=flat-square)](#)
[![Credentials](https://img.shields.io/badge/Credentials-Ph.D.%20%7C%20PMP%20%7C%20Data%20Scientist-0366d6?style=flat-square)](#)
[![Languages](https://img.shields.io/badge/Languages-English%20(TOEIC%20850)%20%7C%20Japanese%20(Native)-6f42c1?style=flat-square)](#)
[![Availability](https://img.shields.io/badge/Work-Remote%20Worldwide%20%26%20Japan%20(Contract%20%2F%20B2B)-f59e0b?style=flat-square)](#)

> 🌐 **[日本語版プロフィールはこちら (README.ja.md)](./README.ja.md)**

---

## About Me

I design and ship **production Generative AI, RAG, and Multi-Agent systems**, built on top of **10+ years of enterprise data engineering, BI consulting, and cloud architecture** across AWS, GCP, and Azure.

I own the entire lifecycle—from business requirements and architecture design to LLM/Agent implementation, Terraform Infrastructure-as-Code, and production observability dashboards.

```mermaid
flowchart LR
    A["Business Requirements<br/>URS · Spec-Driven (AI-DLC)"] --> B["GenAI & Agent Core<br/>LangGraph · RAG · MCP · Vertex AI · Bedrock"]
    B --> C["Full-Stack Interface<br/>FastAPI · Next.js / React (TS) · HITL UI"]
    C --> D["Cloud & IaC Deployment<br/>AWS · GCP · Terraform · Docker · CI/CD"]
    D --> E["Observability & Analytics<br/>Logging · RAGAS Eval · QuickSight · Power BI"]
```

---

## Production Experience Highlights

- **AI-Centric Architecture & Multi-Agent HITL (GCP):** Led AI transformation of enterprise business workflows; engineered autonomous multi-agent research & proposal-verification systems with Human-in-the-Loop (HITL) oversight using FastAPI on Cloud Run, Cloud Tasks, Cloud SQL, Vertex AI (Gemini), and Terraform.
- **Enterprise RAG & Retrieval Tuning (AWS / Azure):** Built production knowledge-base RAG pipelines (`Lambda → Amazon Bedrock → Amazon OpenSearch → S3` and Azure OpenAI + LangChain/LangGraph), driving measurable retrieval-accuracy improvements and citation-backed Q&A.
- **LLM Observability & Automated Data Pipelines:** Automated end-to-end chatbot telemetry and executive reporting pipelines (`ECS → FireLens → S3 → Glue Crawler → Athena → QuickSight → EventBridge/Lambda`) codified with Terraform and CloudFormation.
- **Regulated Document Automation (Pharmaceutical):** Served as PM & Solution Lead automating clinical-trial document drafting and cross-document consistency verification (CTD / Investigator's Brochure), including URS authoring and offshore team management.
- **Rapid AI Delivery & Design-to-Code:** Hosted and operated Dify/n8n workflows on AWS for AI-commerce and internal ops; implemented `Figma Dev Mode + MCP` design-to-React/Next.js automation and spec-driven AI-DLC practices with Claude Code, Cursor, and Gemini CLI.
- **Data Engineering, CPS & Predictive ML (10+ Years):** Delivered large-scale ETL, PostgreSQL/Aurora/Azure SQL data platforms, Power BI executive dashboards (manufacturing, logistics, sales LTV), and Azure Cyber-Physical System (CPS) + PyTorch/TensorFlow EV battery End-of-Life (EOL) prediction models.

---

## Core Technical Stack

| Domain | Technologies |
|---|---|
| **Generative AI & Agents** | LLM Apps, RAG (Embeddings, Hybrid Search, Accuracy Tuning, RAGAS), Multi-Agent Systems, HITL, LangChain, LangGraph, MCP (Model Context Protocol), Dify, n8n, Prompt Engineering |
| **LLM Platforms** | Amazon Bedrock, Google Vertex AI (Gemini / Agent Builder), Azure OpenAI, Microsoft Copilot Studio, Amazon OpenSearch |
| **Backend & Frontend** | Python (FastAPI), TypeScript, React, Next.js (App Router), REST APIs, Docker, Linux, GitHub Actions CI/CD |
| **Cloud & IaC** | AWS (Lambda, ECS, S3, OpenSearch, Glue, Athena, EventBridge, Aurora, QuickSight), GCP (Cloud Run, Cloud Tasks, Cloud SQL, BigQuery, Vertex AI), Azure, Terraform, CloudFormation |
| **Data, ML & BI** | SQL (PostgreSQL, Aurora, MySQL, Azure SQL), PyTorch, TensorFlow, Databricks, Polars/Pandas, Knime, Amazon QuickSight, Power BI |
| **AI-Assisted Engineering** | Claude Code, Cursor, Gemini CLI, Amazon Q, Spec-Driven Development (AI-DLC), Figma Dev Mode + MCP |

---

## Open-Source Reference Architecture Portfolio

Because client engagements are under NDA, I publish clean, reproducible open-source reference implementations demonstrating the production patterns I build:

| Repository | Focus Area | Key Stack | Status |
|---|---|---|---|
| [`ai-dlc-spec-driven-starter`](https://github.com/mabdullah-ml/ai-dlc-spec-driven-starter) | Spec-Driven AI-DLC Playbook & Automated PR Spec Reviewer | GitHub Actions, Claude Code, Cursor, Python/TS | ✅ Live |
| [`mcp-enterprise-data-suite`](https://github.com/mabdullah-ml/mcp-enterprise-data-suite) | Production MCP Servers (SQL Guardrails, Vector KB, API Bridge) | Python (FastAPI), TypeScript, pgvector, Docker | ✅ Live |
| [`gcp-multi-agent-hitl-platform`](https://github.com/mabdullah-ml/gcp-multi-agent-hitl-platform) | Multi-Agent Deep Research & Proposal Audit with HITL | FastAPI, LangGraph, Vertex AI, Next.js, Terraform | ✅ Live |
| [`aws-bedrock-rag-eval-workbench`](https://github.com/mabdullah-ml/aws-bedrock-rag-eval-workbench) | Enterprise AWS RAG + Automated RAGAS Accuracy Benchmarks | Bedrock, OpenSearch, Lambda, RAGAS, Terraform | ✅ Live |
| [`llm-observability-aws-pipeline`](https://github.com/mabdullah-ml/llm-observability-aws-pipeline) | Chatbot Telemetry, Token-Cost & Quality Observability IaC | ECS, FireLens, S3, Glue, Athena, Terraform | ✅ Live |
| [`clinical-doc-compliance-agent`](https://github.com/mabdullah-ml/clinical-doc-compliance-agent) | Regulated Document Drafting & Cross-Doc Consistency Agent | FastAPI, LangGraph, Pydantic, Next.js, Docker | ✅ Live |
| [`dify-n8n-production-aws-kit`](https://github.com/mabdullah-ml/dify-n8n-production-aws-kit) | Self-Hosted Dify & n8n on AWS + Enterprise Workflow Blueprints | Terraform, AWS, Docker, Dify DSL, n8n JSON | ✅ Live |
| [`figma-mcp-design-to-code-kit`](https://github.com/mabdullah-ml/figma-mcp-design-to-code-kit) | Figma Dev Mode + MCP → Typed Next.js Component Pipeline | TypeScript, Next.js, Tailwind, Vitest, Playwright | ✅ Live |
| [`ev-battery-eol-cps-mlops`](https://github.com/mabdullah-ml/ev-battery-eol-cps-mlops) | CPS IoT Telemetry & EV Battery End-of-Life (RUL) Prediction | PyTorch, MLflow, FastAPI, TimescaleDB, Docker | ✅ Live |
| [`enterprise-lakehouse-clv-inventory`](https://github.com/mabdullah-ml/enterprise-lakehouse-clv-inventory) | Manufacturing Quality, Customer LTV & Auto-Reorder ELT Stack | Python (Polars), dbt, PostgreSQL, DuckDB, BI | ✅ Live |

### Data Engineering & Data Analytics Portfolio

| Repository | Focus Area | Key Stack | Status |
|---|---|---|---|
| [`databricks-medallion-streaming-cdc`](https://github.com/mabdullah-ml/databricks-medallion-streaming-cdc) | Databricks PySpark & Delta Lake Medallion CDC + SCD Type 2 & Quarantine | PySpark, Delta Lake, SCD2, SQL, DAB | ✅ Live |
| [`data-quality-contract-guard`](https://github.com/mabdullah-ml/data-quality-contract-guard) | Declarative Data Contracts, Schema-Drift & Z-Score Anomaly CLI | Python CLI, DataOps, CI/CD, SQL | ✅ Live |
| [`aws-serverless-glue-athena-lakehouse`](https://github.com/mabdullah-ml/aws-serverless-glue-athena-lakehouse) | FinOps AWS Lakehouse: Parquet Compaction & Athena Partition Projection | AWS S3, Glue, Athena, Terraform | ✅ Live |
| [`logistics-supplychain-kpi-workbench`](https://github.com/mabdullah-ml/logistics-supplychain-kpi-workbench) | Global Logistics OTIF %, Carrier SLA Scorecard & Bottleneck BI | SQL, Power BI DAX, QuickSight, Python | ✅ Live |
| [`saas-revenue-cohort-attribution-bi`](https://github.com/mabdullah-ml/saas-revenue-cohort-attribution-bi) | Window-Function SQL MRR Waterfall, NRR/GRR Cohorts & A/B Z-Test + SRM | SQL, Statistics, Python, BI | ✅ Live |
| [`sql-query-optimizer-bench`](https://github.com/mabdullah-ml/sql-query-optimizer-bench) | SQL Performance Anti-Pattern Linter, Index Advisor & EXPLAIN Bench CLI | PostgreSQL, DuckDB, SQLite, Python | ✅ Live |

---

## Credentials & Contact

- **Education:** Ph.D. (Doctor of Engineering) in Information Systems Engineering
- **Certifications:** PMP (Project Management Professional) · Data Scientist Certification · TOEIC 850
- **LinkedIn:** [linkedin.com/in/mamunabdullah01](https://www.linkedin.com/in/mamunabdullah01)
- **Email:** [mamun01117@gmail.com](mailto:mamun01117@gmail.com)
- **Location & Overlap:** Tokyo, Japan (`JST / UTC+9`) — flexible overlap with US, EU/UK, and APAC teams.
