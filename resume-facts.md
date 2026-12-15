# Resume facts — source: Hardik_Goel_Resume_2026_Q3.1.pdf

Extracted via `pdftotext`. This file is the fact baseline for syncing hardik-portfolio-rho. Source PDF is NOT in the repo (it lives at `~/Downloads/Hardik_Goel_Resume_2026_Q3.1.pdf`); copy it in during Phase 1 if a direct-download link is wanted.

## Header

- Name: Hardik Goel
- Headline: "Data & AI Leader | Built & Led Data & AI Teams | AOP Ownership, Enterprise AI & MLOps Governance | ISB CTO"
- Location: Bengaluru, India
- Phone: +91-9650129605
- Email: hardik.goel214@gmail.com
- LinkedIn: linkedin.com/in/hardikgoelai
- GitHub: github.com/hardik-goel
- Medium: medium.com/@hardik.goel214
- Substack: goelh.substack.com

## Professional summary (verbatim)

> Data and AI leader with a decade and a half building enterprise AI capability and the organisations, budgets and governance that run it. At Paytm, reported to the SVP and built the incentives and merchant Data & AI function from zero into a 22-person organisation (14 direct reports, 2 of them team leads), owning charter, AOP, budget, hiring and delivery: FSE attrition down 40%, payment SLA 15 days to 3, platform cost down over 50%. Set investment direction through build-vs-buy calls, including a USD 5M/month platform migration declined on evidence. At Tesco, own architecture and modelling for an AI forecasting platform behind £3.5B annual procurement, reporting outcomes to UK commercial leadership. Designed one of the earliest enterprise persona-based agentic engineering frameworks. 2,000+ hours of enterprise AI programmes for architects and engineering leaders. ISB Chief Technology Officer Programme. Published author, notable speaker, podcast guest.

**Years-of-experience phrasing used: "a decade and a half"** (words, no numeral). Note: career start date on this same resume is Oct 2014 (Accenture) → elapsed time to today (15 Dec 2026) is ~12 years 2 months, not 15. The PDF's own phrasing is internally inconsistent with its own dates.

## Core competencies (grouped as PDF groups them)

- **Leadership & Strategy**: Technology Strategy & Roadmapping, Engineering Management, AOP & Budget Ownership, Business Case Development, Build-vs-Buy & Vendor Commercials, Greenfield Capability Build, Org Design & Succession, Role Sequencing & Technical Hiring, Distributed / GCC Delivery, Executive Stakeholder Management, Architecture Ownership, Engineering Governance, Enterprise AI Capability Building, Mentoring
- **Architecture**: Solution, Enterprise & Data Architecture, Platform Strategy, Reference Architecture, Reusable Framework Design, Engineering Standards, Scalable Systems, HLD/LLD, Data Contracts, Schema Evolution
- **AI & GenAI**: Agentic AI, RAG, LLMs (GPT, Claude, Gemini), MCP, Vector Databases, Embeddings, Multimodal & Conversational Agents, AI Orchestration, AI-Augmented Engineering
- **AI Governance**: Responsible AI, EU AI Act, ISO 42001, DPDP Act, Explainability (SHAP), Audit Lineage (Microsoft Purview), Maker-Checker Controls
- **ML & Modelling**: Feature Engineering & Selection, Time-Series Cross-Validation, Regularisation, MAPE/WMAPE, Precision-Recall, AUC, Baseline Benchmarking, Drift Detection (PSI), Champion-Challenger, LightGBM, scikit-learn
- **MLOps**: MLflow, Azure ML, Model Registry, Feature Stores, DQ Gates, PSI Drift Monitoring, Champion-Challenger Deployment
- **Data Engineering**: Apache Spark, Kafka, Airflow, DBT, Databricks, Apache Hudi, Flink, NiFi, Sqoop, Delta Lake, Data Mesh, Data Lakehouse, CDC, Streaming, RDBMS, NOSQL
- **Cloud & Infra**: AWS (EMR, Lambda, Glue, Athena, Redshift, S3, RDS, OpenSearch, ECS), Azure, Databricks, Docker, Kubernetes, CI/CD, GitOps
- **Languages**: Python (PySpark, Pandas, NumPy, scikit-learn), Java (Spring Boot), SQL, Scala

## Experience

### Tesco | Bengaluru, India | Technical Architect, Data & AI | Jan 2025 – Present

Architecture and modelling owner of an AI commodity forecasting platform behind £3.5B annual procurement, serving UK commercial and procurement leadership from the Bengaluru GCC.

**Strategy & Business Impact**
- Cut forecast error 12% (WMAPE) vs seasonal-naive baseline; buy-timing recommendations delivered £5M+ annual procurement value across £3.5B spend.
- Set platform strategy: ran the TAP vs Azure ML evaluation and standardised on Azure ML; framed AI investment on computed payback, not assumed value.
- Chose not to re-platform a stable forecasting estate where the value case was weak; redirected effort into governance and quality.
- Act as architecture authority beyond own remit: review enterprise AI PoCs across business units and mentor engineers into ML and platform ownership.
- Designed and delivered an "AI Architecture 101" programme for the enterprise ERP user community.

**Prescriptive Decision Loop: Architecture (End-to-End Ownership)**
- Architected a closed decision loop, not a dashboard: ingestion, features, multi-horizon forecasts, buy-timing and coverage recommendations, outcome capture into retraining.
- Owned every layer with no separate platform, ML or DevOps team: reference architecture, data contracts, schema evolution, pipelines, training, serving, governance.
- Built metadata-driven pipelines over LSEG and enterprise RDBMS: **commodity onboarding effort down 65%**.
- Rebuilt fragmented forecasting workflows into a reliable, auditable, production-grade architecture.
- Delivered dashboards and data enrichment giving UK commercial teams visibility of commodity trends and model outputs.

**Modelling Depth & MLOps Governance**
- Hands-on modelling: feature selection, leakage and multicollinearity checks, pruning features that didn't hold out of sample.
- Controlled overfitting with time-series CV, out-of-time holdouts and regularisation; no model promoted without beating naive/seasonal baselines on MAPE/WMAPE.
- SHAP explanations for buy recommendations; PSI drift on inputs and predictions, wired to champion-challenger promotion.
- Governed MLOps on Azure ML and MLflow: DQ gates, model registry, security scans, audit logs, Purview lineage, maker-checker deployment.
- Set engineering standards across DE and ML (typed interfaces, pipeline templates, pytest coverage gates): **deployment failures down 80%**.

**Agentic Framework Design & AI-Augmented Engineering**
- Designed a persona-based agentic framework (Data Engineering, ML Review, Security, MLOps Governance), one of the earliest enterprise role-based agent systems on a production data platform.
- Claude and GPT agents for code review, tests, documentation, scaffolding: **delivery velocity up 40%**.
- Authored AI-enforceable markdown standards automating coding, security and quality gates through context orchestration and RAG.
- Architecture consulting across enterprise PoCs and production adoption programmes, accelerating AI adoption across cross-functional teams.

### Paytm | Bengaluru & Noida, India | Jan 2022 – Jan 2025

Titles (reverse chronological, all same org):
- Data Engineering Manager — Jul 2024 – Jan 2025
- Senior Technical Data Engineering Lead — Apr 2023 – Jul 2024
- Technical Data Engineering Lead — Jan 2022 – Apr 2023

Scope line: Reported to the SVP. Built the incentives function from zero into a **22-person team** for one project (**14 direct reports, 2 of them team leads with their own pods**) and another lean team of 6 for merchant Data & AI function, owning charter, AOP, budget, hiring and delivery for leadership at Noida HQ.

**Business Ownership & Executive Leadership**
- Identified an unowned problem (FSE attrition from opaque, late payouts), won approval against initial business resistance, launched an incentive platform for 15,000+ FSEs and INR 100+ Cr annual payouts: attrition down 40%, payout SLA 15 days to 3, accuracy 97%+.
- Owned AOP, capacity and resource planning; ran the function on an SVP-agreed scorecard: 99.99% uptime, zero SLA breaches, cost within AOP.
- Challenged senior asks with cost and risk cases: real-time incentives (3x-daily adopted instead) and a Drools rule-engine rewrite (declined).
- Negotiated with a Japan-based enterprise customer: removed exclusivity and moved delivery to FY end in exchange for an added maintenance year.
- Held the go-live date when the pilot cohort went on strike by re-planning to another region.

**Greenfield Capability Build & Distributed Team Ownership**
- Defined charter, success metrics, reference architecture and year-one roadmap; shipped a production thin slice before scaling headcount.
- Sequenced hires against proven need: data engineers, then serving layer, then ML and rules specialists; deferred dedicated BI/analyst roles until volume justified them.
- Set the hiring bar: designed and ran live SQL, PySpark and system-design rounds at all levels.
- Ran a distributed model (Bengaluru engineering, Noida stakeholders): overlap hours, written decision records, sprint demo-and-signoff, single escalation path.
- Built outcome-owning pods with on-call and maker-checker; grew 6 engineers into senior/lead roles, including 2 into team leads with their own reports, plus an internal platform successor.
- Stayed hands-on: PySpark and SQL reviews, production debugging, hardest architecture calls.

**Incentive Management Platform**
- Built the high-throughput rule-engine platform behind results on Airflow, EMR, PySpark, MongoDB and DBT; cost down 50%+.
- Led the Databricks build-vs-buy evaluation for the payments OLAP estate (300+ consumers); recommended against it on lock-in, ~30 TB compaction failures and a ~USD 5M/month floor. The alternative cut cost ~80% (~USD 200K/yr) and absorbed a 16x spike (**110M to ~1.76B daily transactions** at Dream11 scale) within SLA.
- Built FSEBuddy (self-service data for Product, less engineering dependency) and CustomerEchoEase (GenAI customer insights).
- Implemented observability and process-level governance controls across the platform.

**Merchant Analytics Platform**
- Real-time merchant analytics and cross-sell: offline merchant sales up 40%, cross-sell up 30%.
- Kafka, NiFi, Spark, Hudi and Elasticsearch powering sub-second merchant dashboard APIs.

### Impetus Technologies | Gurgaon, India | Senior Software Engineer | Feb 2020 – Jan 2022
- US airline: architected ICON (Ingest, Catalog, Optimize, Notify) data lake governance: ingestion TAT down 40%+, errors down 90%+ (Lambda, Glue, Athena, RDS, PySpark) with automated access controls and quality scans on all ingested datasets; led agile delivery with US client teams.
- Intelligence search: latency down 99% (2s to 20ms) on Solr/ELK, tiering less-searched data to Cassandra on a Kafka backbone.
- Semiconductor: real-time sensor anomaly detection (Kafka, Flink, QuickSight, Redshift Spectrum, DBT, MWAA, Beam); NLTK sentiment analyser that beat VADER benchmarks.

### Cognizant Technology Solutions | Gurgaon, India | Associate, Big Data Engineer | Apr 2018 – Jan 2020
- European bank AML: cut false positives from 91% to 65%, clearing the monthly backlog within the 30-day SLA; LightGBM (Paylay) pipeline over Oracle and Teradata via Sqoop, Oozie, Hive/Impala and Spark.

### Accenture Solutions | Pune & Gurgaon, India | Software Engineering Analyst | Oct 2014 – Mar 2018
Promoted from Associate Software Engineer, Apr 2016.
- CDR/UDR ingestion pipelines for a US telecom client (Kafka, Spark, Hive).
- Led sprint, system and UAT testing across US and UK telecom clients; built MVNO mobile automation frameworks (Selenium, Appium, TestNG, Jenkins).

### Tolexo Online (IndiaMART subsidiary) | Noida, India | Associate Software Programmer | Apr 2014 – Sep 2014
- Started career at a B2B e-commerce startup, a subsidiary of IndiaMART InterMESH.

### Additional Experience (parallel to employment)

**Enterprise AI Capability Programmes | Independent Practice | 2015 – Present**
- Run the practice end to end: client development, programme design, pricing and delivery; ~2,000 hours in 5 years across pharma, healthcare, retail, consulting and IT services. *(sector-only, no client names — PDF itself names no clients here)*
- Authored a 9-week Level 1 AI Architect programme (18 sessions, 60% hands-on) and a Forward Deployed Engineer track with an Architect Review Board, five-dimension rubric and Kirkpatrick L1–L5 measurement model.
- Authored a 9-week AI Solution Architect cohort programme: 2 parallel batches, 108 hours, six tracked competencies, weekly graded work and peer scorecards.
- Delivered a 72-hour architecture intensive: C4, ADRs, GenAI patterns, eval harnesses, Responsible AI (ISO 42001, NIST CSF 2.0, SOC 2, EU AI Act), OWASP LLM Top 10, spec-driven development.
- Earlier cohorts on leading edtech platforms; PAN-India corporate workshops and university guest lectures.

**Forward-Deployed Client Engagements | Independent**
- Beverage distribution: took requirements directly from client leadership and delivered a GST-compliant distributor platform, live in production: 4,150+ invoices, 18,000+ stock movements, 686 outlets, INR 1.3 Cr invoiced, full audit trail. *(sector-only, no client name in PDF)*
- Hospitality group: building a management system across five properties with the owners. *(sector-only, no client name in PDF)*

**Author & Speaker**
- Author, *Forgotten By Design: The Silent Epidemic of Digital Dementia* (CleverFox Publishing, Oct 2025), Amazon India and US.
- Keynote panelist, Elastic CXO Fusion (GenAI track) and AWS Summit; podcast guest; Times of India contributor; weekly writing on enterprise AI on Substack and Medium.

## Projects

- **CompliSense AI** (complisenseai.com): agentic EU AI Act and DPDP compliance monitoring, alerting and remediation for finance, retail and healthcare.
- **Switchboard** (open source): provider-agnostic LLM routing across OpenAI, Anthropic and Google, with fallback chains and cost- and latency-aware model selection.
- **http-queryable** (open source): HTTP QUERY method (RFC 10008) for Node with body-aware caching; Express, Fastify and http adapters plus an isomorphic client.
- **AudioSummariser** (PyPI): audio-to-insight pipeline covering transcription, chunking, summarisation, sentiment and conversational RAG over a vector database.
- **CommodityBuddy**: natural-language GenAI layer over commodity forecasts for non-technical stakeholders.
- **Agentic AI Platform**: multi-agent orchestration with specialised personas, MCP integrations and autonomous workflow execution.

Note: PDF has no FSEBuddy "project" entry under PROJECTS (it's mentioned under Paytm experience bullets instead), and no Distributor Management / Hospitality Management project cards — those surface under "Forward-Deployed Client Engagements" above, sector-only.

## Education

- **Chief Technology Officer Programme** | Indian School of Business (ISB) | Technology Leadership and Strategy | **Sep 2026 – Apr 2027** *(future-dated — in progress/upcoming, not completed)*
- **B.Tech, Computer Science & Engineering** | Krishna Engineering College (UPTU) | 2010 – 2014

## Certifications (7, in this order)

1. Astronomer: DAG Authoring for Apache Airflow 3 — Oct 2025
2. Amazon Q Developer Fundamentals (AWS) — Oct 2025
3. Astronomer: Apache Airflow 3 Certification — Jul 2025
4. Databricks GenAI Fundamentals — Jul 2023
5. Databricks Spark Structured Streaming — Jul 2023
6. Databricks Certified Associate Developer, Spark 3.0 — Jul 2022
7. Azure Fundamentals (AZ-900) — Aug 2020

## Publications, speaking, open source

- Book: *Forgotten By Design: The Silent Epidemic of Digital Dementia* (CleverFox Publishing, Oct 2025)
- Speaking: Elastic CXO Fusion (GenAI track) keynote panelist, AWS Summit keynote panelist, podcast guest, Times of India contributor
- Writing: weekly on Substack (goelh.substack.com) and Medium (medium.com/@hardik.goel214)
- Open source: Switchboard, http-queryable, AudioSummariser (PyPI)

## Contact details and every URL

- Email: hardik.goel214@gmail.com
- Phone: +91-9650129605
- LinkedIn: linkedin.com/in/hardikgoelai
- GitHub: github.com/hardik-goel
- Medium: medium.com/@hardik.goel214
- Substack: goelh.substack.com
- Location: Bengaluru, India
- Product URL mentioned in Projects: complisenseai.com
