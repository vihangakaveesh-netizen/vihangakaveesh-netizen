# Hi, I'm Vihanga Kaveesh 👋

**Software Engineer | IT Operations, ITSM & DevOps | Full-Stack & AI Automation**  
📍 Colombo, Sri Lanka · 📧 [vihangapalliyage@gmail.com](mailto:vihangapalliyage@gmail.com)

![Java](https://img.shields.io/badge/Java_21-Spring_Boot_3.4-6DB33F?logo=springboot&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-19-DD0031?logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-React_19_%7C_NestJS_%7C_Next.js-3178C6?logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-FastAPI_%7C_Flask-3776AB?logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Kubernetes-2496ED?logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-AWS-7B42BC?logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI-GitHub_Actions_+_Gitleaks-2088FF?logo=githubactions&logoColor=white)

---

### About Me

First-Class **BSc (Hons) Software Engineering** graduate and extended **Software Engineering Intern at Virtusa**, experienced in supporting large-scale enterprise Telecommunications (Telco) applications in **Java** and **Angular**, **Change Request (CR)** delivery, **KTLO** maintenance, root-cause defect resolution, **REST/SOAP API** validation, and **CI/CD** automation.

I work across **Software Engineering**, **ITSM/Operations** and **DevOps**: observable, containerized, security-hardened systems and AI-assisted internal workflow tools.

---

### Start Here: [Portfolio Hub (Live)](https://vihanga-portfolio-hub.web.app) · [Repo](https://github.com/vihangakaveesh-netizen/portfolio-hub)

One page with every project below, a skills filter, and a live `/health` status board (`UP` / `COLD-STARTING` / `OFFLINE`) for each deployed service. Every app has 1-click demo logins or sample presets so it can be evaluated in under 15 seconds.

> **Live demos are hosted on Google Cloud Run + Firebase Hosting** (with MongoDB Atlas & Neon PostgreSQL). Scale-to-zero free-tier backends may take ~10–30 seconds on the very first request.

---

### Featured Portfolio Projects

| Project | What It Does | Tech Stack | Engineering & DevOps Highlights | Live Demo |
|---|---|---|---|---|
| **[portfolio-hub](https://github.com/vihangakaveesh-netizen/portfolio-hub)** | CV entry point and live SRE-style status page | React 19, TypeScript, Vite | Parallel `/health` pings with cold-start detection, env-driven config, Firebase Hosting, CI | **[Live](https://vihanga-portfolio-hub.web.app)** |
| **[PM-Tool](https://github.com/vihangakaveesh-netizen/PM-Tool)** *(Flagship)* | AI standup-to-status tracker with human-in-the-loop approval | FastAPI, MongoDB, Beanie, React 19, TypeScript, `@dnd-kit`, Recharts | Immutable audit trail, Prometheus `/api/metrics`, **Playwright E2E**, **AWS Terraform** (ECS Fargate) blueprint, Gitleaks CI | **[Live](https://vihanga-pm-tool.web.app)** |
| **[Watt-wise](https://github.com/vihangakaveesh-netizen/Watt-wise)** | Household kWh forecasting, 2025 CEB tariff simulator and budget optimizer | React 19, Express 5, FastAPI, scikit-learn, MongoDB | 2-service architecture, K8s manifests + HPA, **AWS Terraform** blueprint, reproducible training CLI with published metrics (honest note: synthetic appliance data) | **[Live](https://vihanga-wattwise.web.app)** |
| **[mini-job-board](https://github.com/vihangakaveesh-netizen/mini-job-board)** | Role-based job board with skill-match scoring and applicant pipeline | Next.js 15, TypeScript, Prisma, PostgreSQL (Neon), Tailwind | IDOR fix, OpenAPI 3.0, CSV export, **Newman** suite vs. Postgres in CI, **Playwright E2E** | *CI Verified (Repo)* |
| **[fake-news-detection](https://github.com/vihangakaveesh-netizen/fake-news-detection)** | Explainable fake-news classifier: text, URL and batch CSV | Flask, PyTorch, Transformers, React 19 + TypeScript SPA | 3-tier model loader (HF Hub → local BERT → heuristic), SSRF-guarded URL fetch, p50/p95 telemetry, Cloud Run Docker | **[Live](https://fake-news-app-157451883219.us-central1.run.app)** |
| **[cab-service-management](https://github.com/vihangakaveesh-netizen/cab-service-management)** | Cab booking, nearest-driver dispatch and fare quoting | Spring Boot 3.4, Java 21, Angular 19, PostgreSQL (Neon), Flyway | **Migrated from Servlet/JSP + MySQL** (kept on `legacy-jsp`) with REST + **SOAP 1.1/WSDL** contracts unchanged, JWT RBAC, booking state machine, JUnit 5 | **[Live](https://vihanga-cab-service.web.app)** |
| **[SmartAttentTest](https://github.com/vihangakaveesh-netizen/SmartAttentTest)** | QR attendance with anti-proxy checks | NestJS, Prisma, PostgreSQL (Neon), React 19 PWA | **Migrated from PHP + MySQL** (kept on `legacy-php`), **HMAC-SHA256 rotating QR**, server-side Haversine geofencing, proxy flags, Swagger, Jest | *CI Verified (Repo)* |
| **[news-portal-cms](https://github.com/vihangakaveesh-netizen/news-portal-cms)** *(Optional)* | News portal with editorial governance CMS | Next.js 15, Express, MongoDB, Tiptap, Cloudinary | `draft → in_review → published` workflow with reviewer stamps, request-ID JSON logs, rate limiting, Node tests | *CI Verified (Repo)* |
| **[business-scrapper](https://github.com/vihangakaveesh-netizen/business-scrapper)** | Location-agnostic lead-discovery pipeline & outreach `.xlsx` exporter | Python 3.11, Playwright, Pydantic v2, httpx, SQLite, Streamlit | DNS-pinned SSRF protection, formula-injection-safe Excel export, strict `mypy`/`ruff` (Bandit), offline `pytest` suite | *CLI & Local UI* |
| **[tourism-portal](https://github.com/vihangakaveesh-netizen/tourism-portal)** *(Serendib Trails)* | Sri Lanka private tour & chauffeur-guide booking portal | Next.js 16, React 19, TypeScript, Firebase, MapLibre GL, Vitest | Firestore & Storage security-rules emulator tests, transactional email previews, Firebase App Hosting launch guide | *Deploying Soon* |

---

### Core Skills & Tooling

- **ITSM & Enterprise Operations:** Change Request (CR) Management, KTLO Maintenance, Incident & Defect Resolution, Root-Cause Analysis, Release Validation, Jira, Confluence, ClickUp, Micro Focus Dimensions CM
- **DevOps, Cloud & Containers:** GitHub Actions (CI/CD, Gitleaks), Docker, Docker Compose, Kubernetes (Deployments, Probes, HPA), Terraform (AWS VPC, ALB, ECS Fargate, ECR, Secrets Manager), Firebase Hosting & App Hosting (Firestore/Storage Rules), Prometheus Metrics, Render, Vercel, Hugging Face Spaces, AWS (CLF-C02 In Progress), Linux, Bash
- **APIs, Testing & Automation:** REST & SOAP/WSDL APIs, Postman / Newman, SoapUI, OpenAPI 3.0 / Swagger, Playwright (Scraping & E2E), Vitest, JUnit 5, Jest, `pytest`, `mypy` / `ruff` (Bandit), Python `unittest`, Node `node:test`, AI & Workflow Automation
- **Languages & Frameworks:** Java 21 (Spring Boot 3.4), Python (FastAPI / Flask / Streamlit / Typer), TypeScript / JavaScript (Angular 19, React 19, NestJS, Next.js 15/16, Express), PHP 8.2
- **Databases & Data:** PostgreSQL (Neon) with Prisma / Flyway, MongoDB Atlas, Firestore, SQLite, MySQL, SQL Server, Power BI / Excel (`.xlsx` & CSV exports)

---

### Current Focus & Certifications (In Progress)

- ☁️ **AWS Certified Cloud Practitioner (CLF-C02)** — Exam Candidate
- 🛠️ **Jira Service Management & Atlassian Administration** — ITSM workflows, SLAs, queues, RBAC
- 📊 **Business Process & Reporting** — Microsoft Learn Power BI, Camunda BPMN 2.0
