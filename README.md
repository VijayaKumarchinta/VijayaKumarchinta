<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg" />
  <img src="assets/hero-light.svg" alt="Runbook-style banner for Vijayakumar Chinta" width="100%" />
</picture>

# Vijayakumar Chinta

**Backend Developer · APIs, data pipelines and IIoT systems**

Open to opportunities · Hyderabad, India

[GitHub profile](https://github.com/VijayaKumarchinta) · [LinkedIn](https://www.linkedin.com/in/vijaya-kumar-chinta-4a9551251/) · [Portfolio](https://vijayakumarchinta-portfolio.pages.dev) · [Email](mailto:vijayakumar.chinta15@gmail.com)

</div>

I build backend systems and data-driven applications: REST APIs on Flask and PostgreSQL, industrial IoT telemetry over MQTT, RAG pipelines, and machine learning services. I am currently an intern at Triniti Advanced Software Labs.

## Engineering identity

### What I build

- Backend APIs and data models with Python, Flask, FastAPI and PostgreSQL.
- Industrial IoT data flows: MQTT ingestion, validation, storage and live dashboards.
- RAG and machine learning services: document ingestion, vector search, model tracking and inference APIs.
- Analytics dashboards with Vue 3, React, Streamlit and Cloudflare Workers.

### What problems I solve

- Importing sensor data with validation, batched inserts and duplicate protection.
- Securing machine messaging with TLS and mTLS.
- Answering questions over documents with cited sources.
- Enforcing order rules with role-based access and a strict order state machine.
- Running churn models as reproducible pipelines with a feature store, tracking and explainability.

### Core engineering interests

- Reliable data ingestion and validation
- API design and relational database modelling
- Industrial IoT and edge messaging
- Retrieval-augmented generation and applied machine learning
- Observability and production operations (in progress)

## Featured engineering work

### 01 · PlantView — Line 30 process monitoring

Real-time industrial telemetry dashboard for production Line 30. It receives process data over MQTT, stores readings in PostgreSQL, and shows live KPIs, trend charts, hourly summaries and event history in a Vue 3 front end. A replay publisher sends recorded line data through MQTT for testing.

`Python` `Flask` `Socket.IO` `MQTT` `PostgreSQL` `Vue 3`

[PlantView repository](https://github.com/VijayaKumarchinta/Plant_view)

### 02 · Machine Sensor API

Layered Flask REST API for industrial machines and their sensor readings. A bulk importer loads about 55,918 readings across 12 machines in batches of 5,000 with per-row validation and a hash-based import ledger. Hardened with connection pooling, timeouts, a Waitress WSGI server and a pytest suite.

`Python` `Flask 3` `PostgreSQL` `pytest`

[Machine Sensor API repository](https://github.com/VijayaKumarchinta/Machine_Sensor_API)

### 03 · Document RAG Chatbot

Multi-format RAG application. Users upload PDF, Excel or CSV files and ask questions about their contents. Embeddings are stored in PostgreSQL with pgvector. A locally hosted Ollama model (`qwen3:1.7b`) generates answers with source citations, and `Qwen/Qwen3-Embedding-0.6B` creates the embeddings.

`Python` `PostgreSQL` `pgvector` `Ollama` `Qwen`

[Document RAG Chatbot repository](https://github.com/VijayaKumarchinta/Doc_Rag_Bot)

### 04 · OrderSync — Order & Sales Management

Full-stack order and sales application with Vue 3 and Vite on the front end and Flask, SQLAlchemy and PostgreSQL on the back end. It includes OTP registration, JWT login, role-based access, a strict order-status state machine, duplicate-order detection, customer tenancy and product and date sales reports.

`Vue 3` `Vite` `Flask` `SQLAlchemy` `PostgreSQL` `JWT`

[OrderSync repository](https://github.com/VijayaKumarchinta/Order-Sales_Management)

### 05 · Haett Churn Prediction — MLOps

End-to-end churn prediction pipeline for a meal subscription platform. Data preparation, feature engineering and model training feed MLflow tracking and a model registry. Feast serves features, Airflow runs the workflow, FastAPI serves predictions, SHAP explains the output, and Prometheus collects metrics. Local inference runs in Docker.

`Python` `MLflow` `Feast` `Airflow` `FastAPI` `SHAP` `Docker`

[Haett Churn Prediction repository](https://github.com/VijayaKumarchinta/Haett_MLOps_Intern_Assessment_)

## Applications & products

- **Haett Partner Portal** — Partner management system with a Vue 3 front end, Cloudflare Workers API, D1 database and JWT auth. It covers the partner lifecycle and discount codes. [Haett Partner Portal repository](https://github.com/VijayaKumarchinta/HaettAssessment)
- **Sales Analytics Platform** — Sales dashboards with Vue 3, Pinia, ApexCharts, Cloudflare Workers and D1. It covers sales performance, profitability, customer behaviour, product performance and regional reports. [Sales Analytics Platform repository](https://github.com/VijayaKumarchinta/Sales_analytics)
- **Gold & Silver Dashboard** — Bullion market dashboard with a Vue and ECharts front end. A Cloudflare Worker uses Durable Objects and WebSockets to stream live quotes from gold-api.com. [Gold & Silver Dashboard repository](https://github.com/VijayaKumarchinta/goldsilver)
- **AI Profile Builder** — React 19 and TypeScript app that builds structured profiles of famous people from public web sources (DuckDuckGo Lite and Wikipedia through a Cloudflare Worker proxy). It exports PDF and JSON and stores data only in the browser. [AI Profile Builder repository](https://github.com/VijayaKumarchinta/famous-person-profile-agent)
- **Customer Segmentation Dashboard** — Streamlit app on 1M+ transactions from the UCI Online Retail II dataset. It runs RFM analysis and K-Means clustering and shows Plotly charts and business recommendations. [Customer Segmentation repository](https://github.com/VijayaKumarchinta/Customer_seg) · [Customer Segmentation live demo](https://customersegme.streamlit.app/)
- **Portfolio Website** — Personal site built with Vue 3, Vite, Tailwind CSS and Three.js. [Portfolio website repository](https://github.com/VijayaKumarchinta/portfolio) · [Live portfolio](https://vijayakumarchinta-portfolio.pages.dev)

## Technical capabilities

| Area | Tools |
|---|---|
| Languages | Python, JavaScript, TypeScript, SQL |
| Backend | Flask, FastAPI, REST APIs, SQLAlchemy, Socket.IO |
| Frontend | Vue 3, React, Vite, Tailwind CSS, Pinia, ECharts, Plotly |
| Databases | PostgreSQL, pgvector, Cloudflare D1 |
| AI / ML | Pandas, NumPy, Scikit-learn, MLflow, Feast, Airflow, Ollama, SHAP |
| Industrial IoT | MQTT, Mosquitto, Paho, TLS/mTLS |
| Infrastructure | Cloudflare Workers, Durable Objects, Docker, GitHub Actions, Git, Postman |

## Experience

### Triniti Advanced Software Labs — Intern

`August 2026 – Present`

- Build Flask and PostgreSQL workflows for sensor data.
- Secure MQTT messaging with TLS/mTLS using Mosquitto and Paho.
- Built the Machine Sensor API, PlantView and OrderSync as production-shaped backend projects.
- Apply connection pooling, timeouts and structured logging; validate APIs and test backend services.

### Bean Infosystems — Software Development Intern

`May 2024 – June 2024`

- Learned JavaScript, Java, HTML and CSS basics.
- Debugged code and supported database development tasks.
- Wrote implementation notes and technical documentation.

## Education & certifications

### Education

- **B.Tech, Data Science and Big Data Analytics** — Koneru Lakshmaiah Education Foundation (KL University), July 2022 – May 2026. CGPA 8.8.
- **Intermediate (MPC)** — Tirumala Junior College, Rajahmundry, 2020 – 2022.

### Certifications

- AWS Certified Cloud Practitioner — AWS, September 2024
- Salesforce Certified AI Associate — Salesforce, October 2024
- Automation Anywhere Certified Essentials RPA Professional — 2023

## Development foundations

- [EDA Analysis repository](https://github.com/VijayaKumarchinta/EDA_Analysis) — Exploratory data analysis with box plots, scatter and pair plots, histograms and a correlation heatmap.
- [Data Preprocessing repository](https://github.com/VijayaKumarchinta/DataPreprocessing) — Preprocessing exercises with correlation heatmaps, feature importance and PCA variance charts.
- [Data Visualization repository](https://github.com/VijayaKumarchinta/Data_Visualization) — Chart exercises on a FIFA player dataset: histograms, box plots, pie charts and line charts.
- [Netflix data cleaning pipeline](https://github.com/VijayaKumarchinta/TASK1) — A 12-step Pandas cleaning pipeline for the Netflix Movies and TV Shows dataset (about 8,800 titles).
- [Linked list implementation](https://github.com/VijayaKumarchinta/LinkedList) — Linked list exercise in Python.
- [Pattern printing exercise](https://github.com/VijayaKumarchinta/Pattern) — Triangle pattern printing in Python.
- [Internship learning archive](https://github.com/VijayaKumarchinta/Intern_Training) — Notes and exercises on programming principles, OOP, SQL, Pandas, MQTT, networking, regular expressions, file handling, cron jobs and log rotation.

## GitHub activity

The contribution graph lives on my GitHub profile: [view contribution graph and repository activity](https://github.com/VijayaKumarchinta).

As of December 2026, the account has 19 public repositories: 18 project repositories listed above and this profile repository. This README links to GitHub instead of embedding live widgets, so the page stays readable if an external service fails.

## Contact

- **GitHub:** [github.com/VijayaKumarchinta](https://github.com/VijayaKumarchinta)
- **LinkedIn:** [Vijayakumar Chinta on LinkedIn](https://www.linkedin.com/in/vijaya-kumar-chinta-4a9551251/)
- **Portfolio:** [vijayakumarchinta-portfolio.pages.dev](https://vijayakumarchinta-portfolio.pages.dev)
- **Email:** [vijayakumar.chinta15@gmail.com](mailto:vijayakumar.chinta15@gmail.com)

<div align="center">

<sub>Building systems. Solving problems. Improving continuously.</sub>

</div>
