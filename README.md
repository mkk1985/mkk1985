# Kalyan Maruvada

**Azure Cloud & Enterprise GenAI Architect | AI Engineering & Technology Leadership**

I bring 19 years of technology experience to designing secure, resilient enterprise platforms and translating business requirements into practical cloud and AI solutions. My focus is on Azure-native architectures, generative AI, governed agentic workflows, and the engineering disciplines that make AI systems reliable and maintainable.

[**Explore my portfolio website**](https://mkk1985.github.io/) · [LinkedIn](https://www.linkedin.com/in/kalyanmk/)

## Architecture & leadership focus

- **Enterprise AI strategy:** Use-case discovery, architecture roadmaps, risk assessment, governance and measurable delivery outcomes.
- **Generative AI & agentic systems:** RAG, graph-enhanced retrieval, model integration, orchestration, human-in-the-loop workflows and evaluation-driven engineering.
- **Azure platform architecture:** Azure OpenAI, Azure AI Search, Azure Container Apps, API Management, Key Vault, managed identities, Microsoft Entra ID and infrastructure as code.
- **AI assurance & operations:** Responsible AI, authorization boundaries, prompt-injection mitigation, grounded responses, observability, CI/CD, DevSecOps and LLMOps.
- **Data & financial services:** Enterprise data platforms, Snowflake, investment operations and governed decision-support architecture.

## Featured architecture portfolio

These runnable reference implementations use synthetic data and demonstrate how architectural decisions translate into code, security controls, repeatable tests and CI quality gates.

| Project | Architecture focus | GitHub Actions |
| --- | --- | --- |
| [**Enterprise RAG Copilot**](https://github.com/mkk1985/azure-enterprise-rag-copilot) | Entitlement-aware retrieval, grounded answers, graph retrieval, prompt and credential guardrails | [![Test](https://github.com/mkk1985/azure-enterprise-rag-copilot/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/mkk1985/azure-enterprise-rag-copilot/actions/workflows/ci.yml) |
| [**Agentic Investment Operations**](https://github.com/mkk1985/azure-agentic-investment-ops) | LangGraph orchestration, policy enforcement, human approval and auditable decision support | [![Test](https://github.com/mkk1985/azure-agentic-investment-ops/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/mkk1985/azure-agentic-investment-ops/actions/workflows/ci.yml) |
| [**Azure GenAI Platform IaC**](https://github.com/mkk1985/azure-genai-platform-iac) | Bicep, Container Apps, managed identity, keyless authentication and infrastructure validation | [![Validate infrastructure](https://github.com/mkk1985/azure-genai-platform-iac/actions/workflows/validate.yml/badge.svg?branch=main)](https://github.com/mkk1985/azure-genai-platform-iac/actions/workflows/validate.yml) |
| [**Enterprise AI Gateway**](https://github.com/mkk1985/azure-ai-gateway) | Tenant-scoped quotas, Entra authorization, risk-aware routing, bounded fallback, redacted auditing | [![Test](https://github.com/mkk1985/azure-ai-gateway/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/mkk1985/azure-ai-gateway/actions/workflows/ci.yml) |
| [**LLMOps & Evaluation Platform**](https://github.com/mkk1985/azure-llmops-evaluation-platform) | Versioned evaluation datasets, quality and safety gates, latency/cost thresholds, regression controls | [![Test](https://github.com/mkk1985/azure-llmops-evaluation-platform/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/mkk1985/azure-llmops-evaluation-platform/actions/workflows/ci.yml) |
| [**Regulatory & Risk Intelligence**](https://github.com/mkk1985/azure-ai-regulatory-risk-intelligence) | Evidence provenance, fictional regulatory notices, deterministic risk triage and independent human approval | [![Test](https://github.com/mkk1985/azure-ai-regulatory-risk-intelligence/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/mkk1985/azure-ai-regulatory-risk-intelligence/actions/workflows/ci.yml) |

### Engineering evidence

| Project | Unit / static tests | Evaluation cases / checks | Evidence |
| --- | ---: | ---: | --- |
| Enterprise RAG Copilot | 19/19 | 12/12 | [Tests](https://github.com/mkk1985/azure-enterprise-rag-copilot/tree/main/tests) · [Evaluations](https://github.com/mkk1985/azure-enterprise-rag-copilot/tree/main/evals) · [CI run](https://github.com/mkk1985/azure-enterprise-rag-copilot/actions/runs/51752431067) |
| Agentic Investment Operations | 15/15 | 11/11 | [Tests](https://github.com/mkk1985/azure-agentic-investment-ops/tree/main/tests) · [Evaluations](https://github.com/mkk1985/azure-agentic-investment-ops/tree/main/evals) · [CI run](https://github.com/mkk1985/azure-agentic-investment-ops/actions/runs/51752432661) |
| Azure GenAI Platform IaC | 12/12 | 18/18 | [Tests](https://github.com/mkk1985/azure-genai-platform-iac/tree/main/tests) · [Evaluations](https://github.com/mkk1985/azure-genai-platform-iac/tree/main/evals) · [CI run](https://github.com/mkk1985/azure-genai-platform-iac/actions/runs/51752428985) |
| Enterprise AI Gateway | 19/19 | 13/13 | [Tests](https://github.com/mkk1985/azure-ai-gateway/tree/main/tests) · [Evaluations](https://github.com/mkk1985/azure-ai-gateway/tree/main/evals) · [CI run](https://github.com/mkk1985/azure-ai-gateway/actions/runs/52003533643) |
| LLMOps & Evaluation Platform | 19/19 | 19/19 | [Tests](https://github.com/mkk1985/azure-llmops-evaluation-platform/tree/main/tests) · [Evaluations](https://github.com/mkk1985/azure-llmops-evaluation-platform/tree/main/evals) · [CI run](https://github.com/mkk1985/azure-llmops-evaluation-platform/actions/runs/52003539320) |
| Regulatory & Risk Intelligence | 19/19 | 14/14 | [Tests](https://github.com/mkk1985/azure-ai-regulatory-risk-intelligence/tree/main/tests) · [Evaluations](https://github.com/mkk1985/azure-ai-regulatory-risk-intelligence/tree/main/evals) · [CI run](https://github.com/mkk1985/azure-ai-regulatory-risk-intelligence/actions/runs/52003545865) |
| **Total** | **103/103** | **87/87** | **11/11 CI jobs passed** |

*Verified on GitHub Actions on 26–27 December 2026. Counts represent distinct test and evaluation cases/checks, not duplicated matrix executions. RAG, agentic, gateway, LLMOps and regulatory intelligence tests ran on Python 3.11 and 3.12; agentic evaluations ran using both local and LangGraph engines. Bicep compilation and compiled ARM configuration validation passed. These are offline, synthetic-data checks—not live Azure deployments, production benchmarks or security certifications.*

## How I approach enterprise AI architecture

| Design principle | Engineering practice |
| --- | --- |
| Security by design | Least privilege, identity-first access, secrets management, document entitlement checks and fail-closed controls |
| Governance by design | Policy gates, auditable workflows, human review and explicit responsibility boundaries |
| Quality by design | Groundedness and citation checks, adversarial cases, regression datasets and CI evaluation gates |
| Operational readiness | Infrastructure as code, monitoring, resilience, cost awareness and repeatable delivery |
| Business alignment | Clear problem definition, measurable success criteria, architecture trade-offs and risk-managed delivery |

## Technology toolkit

| Domain | Technologies and practices |
| --- | --- |
| Cloud & platform | Microsoft Azure, Azure Container Apps, Azure API Management, Key Vault, Entra ID, Bicep |
| AI engineering | Azure OpenAI, Azure AI Search, Microsoft Foundry, RAG, LangGraph, Python, FastAPI |
| Data architecture | Snowflake, enterprise data integration, vector retrieval, data governance |
| Engineering & operations | GitHub Actions, Azure DevOps, OpenTelemetry, Application Insights, CI/CD, DevSecOps |
| Architecture leadership | Enterprise architecture, architecture decision records, security and risk governance, delivery planning |

---

**Build AI systems that are secure by design, measurable by evidence, and aligned to business outcomes.**
