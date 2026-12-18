# Emmanuel Fle Chea

**Clinical AI / Applied AI Engineer building measured systems, evaluation infrastructure, and advanced agent workflows, grounded in clinical data science and CDISC/ADaM programming.**

**R/Pharma 2026 Speaker · RConsortium pharma-skills Contributor · Kaggle AGI Benchmark · HeatMap 2026 1st Place · TAC Member, MN Community Health Worker Alliance**

> *"Equity lives in the data. I build systems that make it measurable, and build agents that can be trusted to act on it."*

📍 California, USA  |  🌍 Liberian-rooted  |  🏥 Building clinical AI and statistical programming tools that actually work in production

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Emmanuel_Fle_Chea-0077B5?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/emmanuel-fle-chea)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Profile-4285F4?logo=google-scholar&logoColor=white)](https://scholar.google.com/citations?user=UeIJ3uQAAAAJ)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0005--1563--2558-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0005-1563-2558)
[![Email](https://img.shields.io/badge/Email-emmanuelf.chea@gmail.com-D14836?logo=gmail&logoColor=white)](mailto:emmanuelf.chea@gmail.com)

---

## 👋 About me

I’m a **clinical AI / applied AI engineer** working at the intersection of clinical trial data, agentic AI systems, and evaluation infrastructure. My work spans:

- **clinical statistical programming** (CDISC ADaM/SDTM, pharmaverse ecosystem)
- **AI evaluation** (calibration, equity gaps, silent failures, metacognition)
- **agent engineering** (LangGraph, MCP, Radar, autonomous refinement loops)
- **clinical policy automation** (Lexify Health)

I build systems that are **measured**, **auditable**, and **reproducible**, whether they’re clinical trial eligibility engines, multi-agent research workflows, or reliability radars for high‑stakes AI.

Before founding Lexify Health, I built automated QC pipelines across millions of EHR records, wrote Medicaid claims logic for large patient populations, and developed evaluation frameworks for healthcare LLMs.

**How I work:** every project documents what broke, how I fixed it, and how the results were validated. Accuracy and equity must be measurable — not assumed.

---

## 📌 Featured projects

### 🧬 ProtoScreen: clinical‑trial eligibility with equity, calibration & silent‑failure detection
**[Live app](https://protoscreen.streamlit.app/) · [Repository](https://github.com/efchea1/protoscreen)**

Clinical‑trial screeners often look accurate on paper but fail in ways that matter: they miss eligible patients, behave differently across subgroups, or give confidence scores that don’t reflect reality. **ProtoScreen** is a synthetic, fully reproducible evaluation engine built to measure those failure modes directly - accuracy, equity, calibration, and reliability - under real protocol logic.

It generates a controlled cohort of **3,500 synthetic patients**, applies **three original SGLT2‑style protocols** (heart failure, chronic kidney disease, type 2 diabetes), and evaluates multiple screening paths - **rule‑based, template‑based, and LLM‑based** - on a **frozen 500‑patient hold‑out set**. Every decision is scored for accuracy, false‑negative rate, subgroup equity gaps, and calibration error, with isotonic regression fit only on development data.

**Checked, not just built**
A frozen evaluation contract ensures that extractors and screeners are scored once on the same 500 patients, without relabeling gold.
The precise extractor is validated against gold labels on a fresh 400‑patient draw, and the synthetic cohort is reproducible byte‑for‑byte (`--check-only`).
The test suite covers generation bounds, extractor citations, EGFR/eGFR traps, calibration, equity metrics, template vs precise screening, and mocked LLM extraction.

**Honest about failures**
ProtoScreen documents where screeners break, including the FDA‑noted **template problem**, where binary disease flags (CKD, obesity) silently replace numeric thresholds (eGFR ranges, BMI cutoffs), producing subgroup FNR gaps even in a race‑blind generator.
It also surfaces calibration errors from fixed confidence schedules and shows how isotonic regression corrects them.

**What’s included**
- Synthetic cohort generator (3,500 patients, reproducible seeds)
- Three original SGLT2‑style protocols (HF, CKD, T2D)
- Rule‑based and LLM extractors with citation validation
- Precise vs template screening paths for equity and calibration analysis
- Frozen 500‑patient hold‑out set for reproducible model scoring
- Full evaluation harness: accuracy, FNR, equity gaps, calibration, isotonic regression
- Development‑only LLM prompt‑tuning workflow
- Optional second‑model (LLM2) comparison on the frozen hold‑out
- Approval‑gated CLI, FastMCP server, and a polished Streamlit demo
- Schema‑validated inputs, strict Pydantic outputs, and reproducible reports

**Why synthetic?**
ProtoScreen uses synthetic patients only - controlled logits, fixed seeds, and no real PHI - so protocol logic, extraction reliability, and equity gaps can be studied without clinical data access or privacy constraints.

**Tech:** Python · Synthetic cohort generation · Protocol parsing · Calibration/ECE · Equity metrics · Reliability analysis · MCP · Streamlit · GitHub Actions · pytest

### 🩺 LeftOut: see who clinical trials shut out
**[Live app](https://leftout.amplify.app/) · [Repository](https://github.com/efchea1/trial-eligibility-lens)** · Built for the AWS Amplify Your Ideas hackathon

Clinical trial eligibility rules often exclude older adults, people with kidney or liver disease, people living with HIV and people with a past cancer, often without strong justification, as FDA's own guidance notes. LeftOut measures how often this happens. It reads the eligibility criteria of about 6,400 phase 2 and 3 trials on ClinicalTrials.gov across five conditions (lung cancer, heart failure, type 2 diabetes, Alzheimer's disease and depression), detects 13 kinds of exclusion, and shows the share of trials excluding each group, with 95% confidence intervals and breakdowns by phase, sponsor, start date and recruiting status.

- **Checked, not just built:** blind validation against hand-labelled trials (60 lung cancer, 30 Alzheimer's, 30 type 2 diabetes), with predictions committed before labelling and every disagreement published.
- **Honest about errors:** separates exclusions with a numeric threshold from vague ones ("adequate renal function"), and documents bugs it caught, such as the EGFR gene being read as the eGFR kidney test.
- **Production habits:** 67 unit tests, a weekly GitHub Actions data refresh that blocks publishing if numbers jump or tests fail, and a page readable without JavaScript.

**Tech:** Python · ClinicalTrials.gov API v2 · Wilson confidence intervals · React · TypeScript · Vite · AWS Amplify Gen 3 · AWS Agent Toolkit · GitHub Actions · pytest

---

### 🧪 RConsortium pharma-skills: AI benchmark contributions
**[Repository](https://github.com/efchea1/pharma-skills-benchmarks) · [PR #152](https://github.com/RConsortium/pharma-skills/pull/152) · [PR #187](https://github.com/RConsortium/pharma-skills/pull/187)**

Designed 15 silent-failure benchmark cases (#36–40, #165–169, #171–175) that test AI coding agents on the {admiral} ADaM ecosystem, group-sequential trial design, Bayesian adaptive simulation and r2rtf reporting. Then diagnosed the root causes and shipped two merged pull requests:

- **PR #152:** fixed `derive_vars_merged_lookup` enforcement, confirmed by four independent re-runs; the score improved from 94.4% to 98.9%.
- **PR #187:** implemented a previously dead-stubbed PPROTFL derivation in admiral-adsl, including SAS XPT 8-character variable-name compliance. Both the AI agent and the baseline model had failed identically on this assertion before the fix.

Acknowledged by project lead Yilong Zhang (Meta) and reviewed by core contributors. Presented at **R/Pharma 2026**: *"Benchmarking AI for Clinical Trial Design: Silent Failures in the RConsortium pharma-skills Skill."*

**Tech:** R · {admiral}/{admiralonco} · gsDesign/gsDesign2 · r2rtf · CDISC ADaM/SDTM · SAS XPT · Claude Code

---

### 🎯 Calibration Blindspot Benchmark
**[Repository](https://github.com/efchea1/calibration-blindspot-benchmark) · [Kaggle write-up](https://www.kaggle.com/competitions/kaggle-measuring-agi/writeups/calibration-blindspot-benchmark-cbb)**

AI safety research on whether frontier language models know when they are wrong. Core finding: models expressed 100% confidence while failing to predict their own errors, yet detected externally planted errors near-perfectly (Anti-Confab Score 0.972–1.000). Kaggle AGI Hackathon 2026; presented at MinneAnalytics DataTech 2026.

**Tech:** Python · LLM evaluation · Anthropic/OpenAI APIs

---

### 🧠 Alzheimer's plasma biomarker series (three linked studies)

Three analyses of plasma biomarkers in 4,465 Health and Retirement Study participants:

| Study | What it asks | Output |
|---|---|---|
| [Equity & Transportability of Plasma ATN Phenotypes](https://github.com/efchea1/Equity-Transportability-Plasma-ATN-Phenotypes) | Do biomarker classifications work equally well across racial and ethnic groups? Fairness metrics with confidence intervals, calibration and transportability. | [Preprint](https://doi.org/10.64898/2026.01.31.26344775) |
| [ATN vs Machine-Learned Phenotypes](https://github.com/efchea1/ATN-vs-Machine-Learned-Plasma-Biomarker-Phenotypes) | Does the theory-driven ATN framework or data-driven clustering (k-means, GMM, PCA, VAE) describe patients better? | [Preprint](https://doi.org/10.64898/2026.01.02.26343331) · Poster, 5th African Symposium on Big Data, Analytics & Machine Intelligence |
| [Scalable Plasma Biomarker Phenotyping](https://github.com/efchea1/Scalable-Plasma-Biomarker-Phenotyping-for-Alzheimer-s-Disease) | Large-scale heterogeneity analysis with ATN endotyping, clustering and variational autoencoders. | Analysis report |

**Tech:** R · Unsupervised ML · GMM · PCA · VAE · Keras/TensorFlow · Fairness metrics · Calibration

---

### 🩸 RBC Storage Duration and Prostate Cancer Recurrence
**[Repository](https://github.com/efchea1/Evaluation-of-RBC-Storage-Duration-on-Prostate-Cancer-Recurrence-Post-Prostatectomy)**

Survival analysis of whether the age of transfused red blood cells affects cancer recurrence after prostatectomy, using public data. On re-running the analysis, I found the original results came from reversed censoring coding. I corrected the SAS program (Cox models with proportional-hazards checks, plus sensitivity and trend models) and reproduced it independently in Python, with Kaplan–Meier curves and a forest plot.

**Tech:** SAS (PROC PHREG) · Python (statsmodels) · Survival analysis

---

### 🤖 RAG Automation Agent: enterprise IT operations
**[Live demo](https://rag-automation-agent.onrender.com/) · [Repository](https://github.com/efchea1/rag-automation-agent)**

A deployed RAG agent that ingests PDF, DOCX, HTML and text documents, retrieves passages with hybrid BM25 + TF-IDF search, and writes cited answers. It triages issues and proposes remediation behind human-approval gates. Available as a Python library, CLI, authenticated REST API and Streamlit demo; ServiceNow, Microsoft Graph and Power Automate are simulated in the demo. 56 offline tests run on every push, with measured retrieval evaluation. Governance layer with PII redaction, a structured audit log, API-key authentication and rate limiting. (A ChromaDB vector store is built and tested but not yet connected to the query path.)

**Tech:** Python · FastAPI · Streamlit · BM25/TF-IDF hybrid retrieval · ChromaDB · Anthropic/OpenAI/Azure OpenAI · pytest

---

## 🏢 Lexify Health: clinical policy intelligence

**I founded [Lexify Health](https://lexify.health) to solve a problem I lived for 7 years.**

Clinical data scientists spend hours, sometimes days, manually translating a medical policy document into production SQL. Lexify drafts the SQL and supporting documents within minutes, ready for expert review.

- **Supports:** OMOP CDM · Epic Clarity · PostgreSQL · Snowflake · Databricks SQL · Microsoft SQL Server · Google BigQuery · Oracle Health (Cerner)
- **Outputs:** Production SQL · Logic Spec · Test Cases · QC Report · Python Wrapper · Policy Metadata · Narrative

> Selected to pitch Lexify Health at **Walleye Tank 2026** · MN Cup 2026 Applicant (Life Science/Health IT) · VIP Invitation, Convene Conference

---

## 🏆 Recognition

| Recognition | Details |
|---|---|
| **R/Pharma 2026, Speaker** | *Benchmarking AI for Clinical Trial Design: Silent Failures in the RConsortium pharma-skills Skill* ([R/Pharma](https://rinpharma.com)) |
| **HeatMap Hackathon 2026, 1st Place** | Geospatial analysis of burn care access across all 50 U.S. states and county-level gaps; 19 teams, 90+ participants; sponsored by the American Burn Association, BData and HealthcareMN ([repository](https://github.com/efchea1/HeatMap_Burn_2026_Hackathon_Burn_Care_Access_Analysis)) |
| **Kaggle AGI Hackathon 2026** | Calibration Blindspot Benchmark (Metacognition track); presented at MinneAnalytics DataTech 2026 |
| **Walleye Tank 2026** | Selected to pitch Lexify Health |
| **MN Community Health Worker Alliance** | Member, Technology Advisory Committee |

---

## 🗂️ More projects

| Project | Description | Tech |
|---|---|---|
| [CDC PLACES Health Mapping](https://github.com/efchea1/Analytic_Project_Regional-Health-Mapping-Harnessing-CDC-PLACES-Data-for-Minnesota-Community-Health-) | County-level chronic disease surveillance and health equity analytics for Minnesota, with an interactive dashboard | R · R Shiny |
| [Prostate Cancer Recurrence](https://github.com/efchea1/Biomarkers-and-Clinical-Covariates-for-Predicting-Prostate-Cancer-Recurrence) | 40 biomarkers with clinical covariates for 5-year recurrence prediction after prostatectomy | R |
| [Cardiovascular Risk Prediction](https://github.com/efchea1/Predictive-Analytics-for-Cardiovascular-Disease-Prevention) | Chronic disease risk prediction on BRFSS 2021 (400k+ records), comparing logistic regression, decision trees, KNN and random forest | R |
| [Stroke Prediction Models](https://github.com/efchea1/Build-and-deploy-stroke-prediction-models-using-R) | Predictive modelling and deployment for stroke risk | R · R Shiny |
| [Liver Disease Prediction](https://github.com/efchea1/Liver-Disease-Prediction-Project) | Machine-learning classification from clinical and biochemical features | Python · scikit-learn |

---

## 🛠️ Technical skills

**Clinical statistical programming**
![CDISC](https://img.shields.io/badge/CDISC-SDTM%20%7C%20ADaM-005A9C)
![admiral](https://img.shields.io/badge/pharmaverse-admiral-276DC3)
![gsDesign](https://img.shields.io/badge/gsDesign-Group_Sequential-276DC3)
![r2rtf](https://img.shields.io/badge/r2rtf-TLFs-276DC3)
![SAS](https://img.shields.io/badge/SAS-Base_Certified-1F4788)
![Survival Analysis](https://img.shields.io/badge/Survival_Analysis-E97451)
![Mixed Models](https://img.shields.io/badge/Mixed_Models-52B788)

**Statistical computing and data**
![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4169E1?logo=postgresql&logoColor=white)
![OMOP CDM](https://img.shields.io/badge/OMOP_CDM-0D9488)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?logo=snowflake&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?logo=databricks&logoColor=white)

**AI, evaluation and machine learning**
![RAG](https://img.shields.io/badge/RAG-6E56CF)
![LLM Evaluation](https://img.shields.io/badge/LLM-Evaluation-6E56CF)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F61)
![Anthropic API](https://img.shields.io/badge/Anthropic_API-D97757)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?logo=openai&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-337AB7)

**Web apps, cloud and MLOps**
![AWS Amplify](https://img.shields.io/badge/AWS_Amplify-FF9900?logo=awsamplify&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonaws&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?logo=microsoftazure&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![HIPAA](https://img.shields.io/badge/HIPAA-Aware_Design-DC143C)

**Visualization**
![Tableau](https://img.shields.io/badge/Tableau-E97627?logo=tableau&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?logo=powerbi&logoColor=black)
![R Shiny](https://img.shields.io/badge/R_Shiny-276DC3?logo=r&logoColor=white)

---

## 🎓 Education and certifications

- **MPH, Public Health Data Science**, University of Minnesota School of Public Health
- **BA, Physics, with a minor in Mathematics**, Wells College
- **Certifications:** SAS Base Certified · Tableau Desktop Specialist · Microsoft Power BI Data Analyst (PL-300)

---

## 🌍 Mission

Rooted in Liberia, building in California. I bridge public health, clinical trial data science, AI safety and technology governance to build systems that are fast, auditable and equitable: from CDISC-aligned clinical programming, to tools like LeftOut that show who trials leave behind, to benchmarks that test whether AI systems can be trusted at all.

**Building systems where equity is not aspirational: it's measurable.**

---

## 📄 License

Licensing varies by project:

- **Lexify Health** is proprietary software. All rights reserved.
- **LeftOut** is open source under the **Apache 2.0** license.
- **RAG Automation Agent** is public for demonstration and evaluation only. All rights reserved; see its [LICENSE](https://github.com/efchea1/rag-automation-agent/blob/main/LICENSE).
- Most research repositories are licensed under **MIT**; a subset uses [Creative Commons Attribution-NonCommercial 4.0](https://creativecommons.org/licenses/by-nc/4.0/). See each repository for its license.

---

<div align="center">

**[lexify.health](https://lexify.health) · [LinkedIn](https://www.linkedin.com/in/emmanuel-fle-chea) · [Google Scholar](https://scholar.google.com/citations?user=UeIJ3uQAAAAJ) · [X](https://x.com/EmmanuelFleChea)**

</div>
