# Cross-Portfolio Enterprise Architecture Guide

This guide explains how the **13 independent engineering implementations** at [github.com/rlbsem](https://github.com/rlbsem) relate to recurring senior enterprise architecture, data platform, MarTech, M&A integration, revenue systems, and applied AI governance challenges.

> [!IMPORTANT]
> **Explicit Non-Integration Boundary:** Each of the 13 repositories is an **independent, self-contained engineering system** verified against its own pinned fixtures, databases, and tests. They do **not** share a live multi-repository runtime, shared production event bus, or unified commercial deployment. The companion [Enterprise Revenue Systems Lab](https://rlbsem.github.io/enterprise-revenue-systems-lab/) is a static, read-only browser explorer that imports pinned, hash-verified artifacts from eleven source repositories without executing live cross-repo calls.

---

## 1. Architecture Map by Enterprise Failure Mode

Senior enterprise systems fail less often from missing point tools than from broken boundaries between systems of record. The portfolio is organized around **four recurring architectural failure modes**:

```mermaid
flowchart LR
  subgraph M1["1. Multi-System Authority & Uncertain Execution"]
    CP["Enterprise MarTech / AI Control Plane\n(PostgreSQL, AWS RDS PITR, MCP)"]
    MIG["MarTech Migration Assurance\n(PostgreSQL pgoutput CDC)"]
    REL["MarTech Data Reliability\n(Multi-Source DuckDB & Readiness)"]
    TMP["Temporal Customer Audiences\n(Bitemporal + Activation Journal)"]
  end

  subgraph M2["2. Financial Grain & Multi-Warehouse Reconciliation"]
    RMP["Revenue Metrics Platform\n(BigQuery 37.4M Rows, Snowflake, dbt)"]
    FPM["First-Party Measurement Assurance\n(GA4 dbt-BigQuery MERGE, Consent)"]
    RIP["Enterprise Revenue Integrity Platform\n(Order-to-Cash, RLS, Adversarial Recovery)"]
  end

  subgraph M3["3. M&A Perimeter, Change Impact & Cost Governance"]
    ACQ["Enterprise Acquisition Onboarding\n(Databricks Spark/Delta, HubSpot, 50-Co)"]
    EST["MarTech Estate Impact\n(Dependency Graph & Readiness Gates)"]
    ECO["MarTech Stack Economics\n(1.2B-Event MILP Optimizer & Trials)"]
  end

  subgraph M4["4. Governed AI Proposals, GTM & Release Safety"]
    AGT["Enterprise Agent Runtime & Evaluation\n(Qwen3-14B, Canary & Rollback)"]
    GTM["GTM Pipeline Orchestration\n(Qwen3 Research + Native Salesforce Task)"]
    CSA["Customer Signal & Activation\n(Salesforce-Snowflake + Holdout Experiments)"]
  end
```

---

## 2. Senior Hiring Discipline Cross-Walk (All 9 Target Tracks)

| Hiring Discipline | Primary Portfolio Implementations | Key Verified Architectural Proof |
|---|---|---|
| **Enterprise & Solutions Architecture** | Control Plane, Estate Impact, Stack Economics, Acquisition Onboarding | PostgreSQL transactional control planes, AWS RDS PITR + Fargate fencing, 1.2B-event cost/capacity optimization, dependency-graph change readiness gates |
| **MarTech Architecture** | First-Party Measurement, Temporal Audiences, Data Reliability, Estate Impact | Consent-aware data layers, bitemporal audience history, brand-scoped activation journals, multi-source ingestion quarantine & readiness |
| **Data & Integration Architecture** | Migration Assurance, Control Plane, Acquisition Onboarding, Data Reliability | Native PostgreSQL `pgoutput` logical CDC, idempotent HTTP outbox & receipt reconciliation, 50-company failure isolation, multi-system schema normalization |
| **Applied AI & AI Governance** | Agent Runtime & Evaluation, Control Plane (MCP), GTM Orchestration, Customer Signal | Official Python SDK Streamable HTTP Control/Evidence MCP servers (53 security denials), Qwen3-14B shadow → canary → promotion → fault rollback (48/48 paired tasks) |
| **Analytics Engineering** | Revenue Metrics Platform, First-Party Measurement, Acquisition Onboarding | Native BigQuery partitioned/clustered dbt up to 37.38M rows (96/96 exact-cent parity), native dbt-BigQuery incremental `MERGE`, Databricks Spark 4.2.0 / Delta Lake CDF |
| **GTM & Revenue Systems** | Revenue Integrity, Customer Signal & Activation, GTM Orchestration, Revenue Metrics | Order-to-cash reconciliation with preserved \$1,500 ERP variance, native Salesforce ↔ Snowflake round-trip, native Salesforce Apex-guarded SDR Task, enforced holdout experiments |
| **Technical & Commercial Leadership** | Stack Economics, Estate Impact, Revenue Metrics, Acquisition Onboarding | Quantified architecture trade-offs (\$281.9K vs \$187.6K vs \$196.8K modeled annual spend), rejected performance optimization after end-to-end measurement, explicit synthetic-vs-commercial boundaries |
| **Digital Transformation** | Migration Assurance, Estate Impact, Data Reliability | Semantic cutover validation (failing equal-row-count migrations when subscription semantics drift), zero-downtime replacement readiness blockers, isolated Docker backup/restore |
| **M&A Systems Architecture** | Acquisition Onboarding, Revenue Integrity, Estate Impact, Control Plane | Legal-entity preservation under colliding local IDs (`100`), reviewed source crosswalks, acquisition-date reporting cutoffs, consolidated restatement bridges, native HubSpot readback |

---

## 3. Native Cloud / SaaS Execution vs. Local Synthetic Boundaries

| Execution Lane | Verified Scope | Repositories | Explicit Boundary |
|---|---|---|---|
| **Google Cloud (BigQuery + Terraform + IAM)** | Native partitioned/clustered BigQuery up to 37.38M synthetic fact rows, 96/96 exact-cent parity, authorized views, row-access policies, 1,566 reconciled jobs, verified teardown; separate native dbt-BigQuery `MERGE` (4 builds, 178 jobs) & read-only public GA4 SQL | `revenue-metrics-platform`, `first-party-measurement-assurance` | Synthetic commercial/GA4-shaped data + bounded public GA4 cohort; Free Trial credits; not production client traffic |
| **Amazon Web Services (RDS PITR + ECS/Fargate + Terraform)** | Two sequential native RDS PostgreSQL point-in-time restores: earlier 3/5 intent-receipt mismatch blocked; later restore resumed under fresh consent/approval with 6/6 independent reconciliation & zero duplicates | `enterprise-martech-ai-control-plane` | Isolated one-off Fargate tasks with synthetic effects; not full production Multi-AZ/HTTPS ECS acceptance |
| **Databricks (Spark 4.2.0 / Delta Lake)** | Three-company synthetic finance fixture: 9-metric independent oracle parity, replay, incremental/full-snapshot equivalence, time travel, CDF checkpoint restart, restricted service-principal denials | `enterprise-acquisition-onboarding` | Three-company fixture scope; separate from local 50-company failure-isolation workload |
| **Snowflake & Salesforce / HubSpot Native APIs** | Native Snowflake fixture (`revenue-metrics-platform`), native Salesforce ↔ Snowflake round-trip (`customer-signal-activation`), 128-request Qwen3 → Apex-guarded Salesforce Task (`gtm-pipeline-orchestration`), native HubSpot 2026-09 GET readback (`enterprise-acquisition-onboarding`) | `revenue-metrics-platform`, `customer-signal-activation`, `gtm-pipeline-orchestration`, `enterprise-acquisition-onboarding` | Isolated Developer Edition / sandbox / test accounts with synthetic records; no customer outreach or commercial revenue |
| **Local Synthetic & Containerized Acceptance** | PostgreSQL 17.11, DuckDB, dbt, Docker Compose (non-root, read-only root, `network=none` adversarial containers), Playwright/axe browser checks, local Qwen3-14B inference, `pip_audit --strict` | All 13 core repositories + `enterprise-revenue-systems-lab` | Synthetic fixtures and local vendor-contract emulators; no live production SLA or third-party human security audit claimed |

---

## 4. Recommended Evaluation Paths by Reviewer Persona

- **VP Engineering / Enterprise & Solutions Architect (10 min):** Start with [Enterprise MarTech / AI Control Plane](https://github.com/rlbsem/enterprise-martech-ai-control-plane) (AWS PITR + Governed MCP) → [MarTech Estate Impact](https://github.com/rlbsem/martech-estate-impact) (change readiness & dependency graph) → [MarTech Stack Economics](https://github.com/rlbsem/martech-stack-economics) (cost/capacity optimization).
- **Staff/Principal Data & Analytics Engineer (10 min):** Start with [Revenue Metrics Platform](https://github.com/rlbsem/revenue-metrics-platform) (37.38M-row native BigQuery + Snowflake + dbt parity) → [Enterprise Acquisition Onboarding](https://github.com/rlbsem/enterprise-acquisition-onboarding) (Databricks Spark/Delta + 50-company isolation) → [MarTech Migration Assurance](https://github.com/rlbsem/martech-migration-assurance) (native PostgreSQL `pgoutput` CDC).
- **AI Platform / AI Governance Leader (10 min):** Start with [Enterprise Agent Runtime & Evaluation](https://github.com/rlbsem/enterprise-agent-runtime-evaluation) (Qwen3-14B 48/48 paired evaluation + canary/rollback) → [Control Plane MCP Architecture](https://github.com/rlbsem/enterprise-martech-ai-control-plane/blob/main/docs/mcp-architecture.md) (53 security denials, Streamable HTTP) → [GTM Pipeline Orchestration](https://github.com/rlbsem/gtm-pipeline-orchestration) (bounded citation checks + native Salesforce Task).
- **RevOps / MarTech / M&A Integration Leader (10 min):** Start with [Enterprise Revenue Systems Lab](https://rlbsem.github.io/enterprise-revenue-systems-lab/) (14 interactive investigations, zero install) → [Enterprise Revenue Integrity Platform](https://github.com/rlbsem/enterprise-revenue-integrity-platform) (order-to-cash recovery & adversarial RLS) → [First-Party Measurement Assurance](https://github.com/rlbsem/first-party-measurement-assurance) (consent + GA4 dbt-BigQuery `MERGE`).
