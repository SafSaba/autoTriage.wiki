# AutoTriage Enterprise Wiki & Architecture Portal

Welcome to the AutoTriage Enterprise Knowledge Portal. AutoTriage is an enterprise-grade autonomous incident triage, root-cause localization, and closed-loop self-healing platform. Built with Python (LangGraph, FastMCP, Google Gemini 3 Flash), Java 21 (Spring Boot 3.4, PostgreSQL, Flyway), and React 18 (TypeScript, Vite, Playwright), AutoTriage bridges autonomous agentic AI with modern enterprise release engineering across a verified 3-tier cloud infrastructure (DEV -> QA -> PROD on Azure Container Apps).

Operating directly between continuous integration pipelines, cloud observability streams, and enterprise issue-tracking backlogs (Azure DevOps, Atlassian Jira), AutoTriage isolates environmental drift from genuine software regressions, pinpoints deterministic root causes to physical Abstract Syntax Tree (AST) line coordinates, and synthesizes verified pull requests without human intervention.

---

## 1. Verified Live Cloud Endpoints

To guarantee operational isolation from portfolio hosts, all AutoTriage production tiers execute on dedicated Microsoft Azure cloud infrastructure:

| Environment | Purpose | Cloud Platform | Live Verified Link |
| :--- | :--- | :--- | :--- |
| **Mission Control HUD** | Autonomous Triage Cockpit & Visual Runner | Azure Static Web Apps | [Open Mission Control Cockpit](https://white-pebble-0af89600f.1.azurestaticapps.net/mission-control) |
| **DEV Storefront** | E-Automate System Under Test (SUT) | Azure Static Web Apps | [Open DEV Storefront](https://white-pebble-0af89600f.1.azurestaticapps.net/) |
| **DEV Backend API** | Spring Boot 3.4 REST Services | Azure Container Apps | [DEV API Health Check](https://autotriage-backend-dev.graytree-645df5bf.eastus.azurecontainerapps.io/api/health) |
| **QA Staging** | Automated Canary & Regression Gate | Azure Static Web Apps | [Open QA Staging](https://jolly-sky-018d2b40f.1.azurestaticapps.net/) |
| **QA Backend API** | Spring Boot 3.4 REST Services | Azure Container Apps | [QA API Health Check](https://autotriage-backend-qa.graytree-645df5bf.eastus.azurecontainerapps.io/api/health) |
| **PROD Release** | Release v1.1.0 Baseline Storefront | Azure Static Web Apps | [Open PROD Release](https://happy-coast-030e3060f.1.azurestaticapps.net/) |
| **PROD Backend API** | Spring Boot 3.4 REST Services | Azure Container Apps | [PROD API Health Check](https://autotriage-backend-prod.graytree-645df5bf.eastus.azurecontainerapps.io/api/health) |
| **Azure DevOps** | Sprint Boards, Epics & Work Item Audit | Azure DevOps Services | [AutoTriage Backlog & Board](https://dev.azure.com/isafwan/AutoTriage) |

---

## 2. Problem Statement & Operational Context

Modern engineering organizations face three compounding challenges during continuous deployment:

1. **Alert Fatigue & Environmental Flakiness**:
   Up to 25% of engineering sprint capacity is wasted investigating non-deterministic test failures caused by ephemeral network hiccups, test container drift, and database state desynchronization.
2. **Un-Grounded LLM Hallucination**:
   Off-the-shelf generative AI assistants lack runtime AST grounding, live environmental execution, and specification contract validation. When presented with stack traces, they frequently suggest syntactically invalid code or hallucinate non-existent files.
3. **Multi-Hour Triage Latency**:
   When real regressions occur, on-call engineers must manually cross-reference distributed telemetry traces, container logs, database transaction snapshots, and historical requirements documents (PRDs, ADRs) before drafting a patch.

AutoTriage resolves this through:
* **AST-Aware Retrieval Augmented Generation (AST RAG)**: Combines BM25 lexical ranking with Java AST syntax parsers to bind incident symptoms directly to exact Java controller methods and PRD requirement clauses.
* **Dynamic Playwright Runtime Reproduction**: Executes targeted headless or headed browser test harnesses against live systems under test to verify failures before assigning engineering blame.
* **Structured Gemini 3 Flash Reasoning**: Utilizes strict schema-enforced LLM inference to perform root-cause analysis, calculate blast radius, and determine code ownership.
* **Isolated Git Worktree Patch Synthesis**: Synthesizes surgical hotfixes inside ephemeral Git worktrees, compiles and tests them via Maven, and opens authenticated pull requests without modifying the developer working tree.
* **Multi-Tier Release Verification**: Governs promotion across DEV, QA, and PROD with automated canary rollback gates and live bytecode telemetry verification.

---

## 3. End-to-End System Architecture

```mermaid
flowchart TD
    subgraph Ingestion["Ingestion & Security Gateway"]
        I1["Cloud Alerts & Webhooks"] --> I2["Secret Scrubber & Regex Sanitizer"]
        I2 --> I3["Prompt-Injection Firewall (Score >= 0.70 Quarantine)"]
    end

    subgraph LangGraph["5-Node LangGraph Glassbox Triage Engine (agent/)"]
        I3 --> N1["Node 1: Intake & AST RAG Retrieval"]
        N1 -->|"WAD Match (>= 0.85)"| OUT_WAD["Close as Working As Designed"]
        N1 -->|"Specification Drift"| N2["Node 2: Playwright E2E Reproduction"]
        N2 -->|"Execution Passed"| OUT_ENV["P8: Auto-Remediate Env Drift"]
        N2 -->|"Assertion Failed"| N3["Node 3: Gemini 3 Flash Fault Localization"]
        N3 --> N4["Node 4: Enterprise Backlog Sync (ADO / Jira)"]
        N4 --> N5["Node 5: Git Worktree Patch Synthesis & Canary Gate"]
    end

    subgraph FastMCP["FastMCP Tooling Layer (mcp_servers/)"]
        M1["rag: BM25 + Java AST Method Chunk Retriever"]
        M2["playwright_runner: Browser & API Test Harness"]
        M3["workitems: Azure DevOps & Jira REST Client"]
        M4["observability: App Insights KQL & W3C Traces"]
        M5["notify: Slack & Microsoft Teams Dispatcher"]
    end

    subgraph SUT["System Under Test & Telemetry (sut/)"]
        S1["sut/backend-spring (Java 21, Spring Boot 3.4, Flyway)"]
        S2["sut/frontend-react (React 18, Vite, Mission Control)"]
        S3["sut/e2e (Playwright + Pytest Test Suite)"]
        S4["Neon Serverless PostgreSQL (DEV / QA / PROD Isolated Branches)"]
    end

    LangGraph <--> FastMCP
    FastMCP <--> SUT
```

---

## 4. Documentation Directory

Browse the dedicated enterprise guides below:

* **[Architecture and Tech Stack](Architecture-and-Tech-Stack)**: Full directory component mapping, runtime frameworks, persistence schemas, and port allocation.
* **[FDE Operations and Incident Triage](FDE-Operations-and-Incident-Triage)**: The four zero-hallucination guardrails, running the platform locally, the 6 controlled fault injection vectors, and 1-click cluster self-healing.
* **[CI/CD Pipeline and Deployment Runbook](CI-CD-Pipeline-and-Deployment-Runbook)**: 4-stage Azure Pipelines multi-artifact promotion, JUnit and Golden benchmark reports, anti-flake quorum strategy, and troubleshooting playbooks.
* **[Safe Agile and BDD Governance](Safe-Agile-and-BDD-Governance)**: Scaled Agile Framework (SAFe) persona roster, board-first operating protocol, DoR/DoD checklists, and Gherkin BDD templates.
* **[Code Standards and Engineering Practices](Code-Standards-and-Engineering-Practices)**: Engineering principles, strict single-way architecture, uv dependency rules, TypeScript strict typing, and security conventions.
