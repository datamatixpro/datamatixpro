<p align="center">
  <a href="https://datamatix.pro/"><img src="./assets/hero-banner.svg" alt="DATAMATIX.PRO — Forward-Deployed AI Engineering · Production Agentic Systems" width="100%"/></a>
</p>

<p align="center">
  <a href="https://datamatix.pro/"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="#new-releases"><b>New Releases</b></a> &nbsp;·&nbsp;
  <a href="#the-9-repository-open-core-stack"><b>Open-Core Stack</b></a> &nbsp;·&nbsp;
  <a href="#reference-architecture"><b>Architecture</b></a> &nbsp;·&nbsp;
  <a href="#commercial-pro-suites-dmx-packs--14-day-fde-sprints"><b>Pro Packs &amp; FDE Sprints</b></a> &nbsp;·&nbsp;
  <a href="mailto:info@datamatix.pro"><b>Contact Engineering</b></a>
</p>

## Build agents your business can trust in production.

**The Forward-Deployed AI Engineering & Agentic Infrastructure Lab — zero-dependency production primitives built for teams shipping autonomous systems at scale.**

An AI demo becomes a production system when it stays within budget, remembers the right context, returns valid data, respects human approvals, and leaves a trace engineers can inspect. Datamatix.pro builds each of those capabilities as a focused, self-hostable engine. Adopt one to fix a specific problem, or compose several of them into your agent stack.

**12 independent engines · No mandatory third-party runtime dependencies · Apache-2.0 and MIT**

## New Releases

| Repository | Category | Runtime | License | Core problem solved |
|---|---|---|---|---|
| [**agent-eval-arena**](https://github.com/datamatixpro/agent-eval-arena) | Evaluation & CI | Python 3.10+ | MIT | Compares baseline and candidate agent runs and flags regressions before release |
| [**mcp-doctor**](https://github.com/datamatixpro/mcp-doctor) | MCP configuration | Python 3.10+ | MIT | Audits MCP configurations for security issues and excessive tool-definition context |
| [**agent-cost-graph**](https://github.com/datamatixpro/agent-cost-graph) | AI FinOps | Python 3.10+ | MIT | Maps AI agent architecture and finds wasted tokens with interactive cost graphs |

## The 9-Repository Open-Core Stack

| Repository | Category | Runtime | Tests | Core problem solved |
|---|---|---|:---:|---|
| [**fde-blueprint-spec**](https://github.com/datamatixpro/fde-blueprint-spec) | Architecture & readiness | Python 3.10+ | 5 | Scores deployment readiness and catches incomplete AI pilots before production |
| [**llm-router-lite**](https://github.com/datamatixpro/llm-router-lite) | Model routing & FinOps | Python 3.10+ | 10 | Routes requests by complexity, with fallback and latency circuit breakers |
| [**agent-economics**](https://github.com/datamatixpro/agent-economics) | AI FinOps | Python 3.10+ | 9 | Enforces per-tenant and per-run spending limits and models ROI |
| [**agent-memory-kit**](https://github.com/datamatixpro/agent-memory-kit) | Memory | Python 3.10+ · SQLite | 6 | Stores tenant-isolated working and episodic memory with full-text retrieval and expiration |
| [**structured-output-guard**](https://github.com/datamatixpro/structured-output-guard) | Output reliability | Python 3.10+ | 7 | Extracts, repairs, and validates model JSON against a schema with bounded retries |
| [**mcp-forge**](https://github.com/datamatixpro/mcp-forge) | Tool integration | Node.js 20+ | 6 | Compiles OpenAPI 3.x specifications into MCP servers that distinguish reads from gated writes |
| [**workflow-handoff**](https://github.com/datamatixpro/workflow-handoff) | Human oversight | Python 3.10+ · SQLite | 5 | Persists human approval requests, escalations, and HMAC-signed webhook notifications |
| [**agent-flight-recorder**](https://github.com/datamatixpro/agent-flight-recorder) | Observability | Python 3.10+ | 8 | Records agent traces for offline replay, run comparison, and HTML waterfall debugging |
| [**agent-sla**](https://github.com/datamatixpro/agent-sla) | Evaluation & CI | Python 3.10+ | 6 | Checks tool accuracy, latency, and cost, and gates releases on regressions |

## Reference Architecture

The engines are independent libraries and CLIs. The diagram below shows a reference integration; connect them through your application's own orchestration code.

```mermaid
flowchart TB
    FDE["fde-blueprint-spec<br/>Design and production-readiness review"] --> AGENT["Your AI Agent"]
    AGENT <--> MEM["agent-memory-kit<br/>Tenant-isolated persistent memory"]
    AGENT --> ECON["agent-economics<br/>Budget and spend controls"]
    ECON --> ROUTER["llm-router-lite<br/>Complexity routing and fallback"]
    ROUTER --> LLM["Model providers"]
    LLM --> GUARD["structured-output-guard<br/>JSON repair and schema validation"]
    GUARD --> AGENT
    AGENT --> HANDOFF["workflow-handoff<br/>Human approvals and escalation"]
    AGENT --> MCP["mcp-forge<br/>OpenAPI to guarded MCP tools"]
    HANDOFF -->|Approved actions| MCP
    MCP --> SYSTEMS["Enterprise APIs and business systems"]
    AGENT -.-> REC["agent-flight-recorder<br/>Traces, replay, and debugging"]
    ROUTER -.-> REC
    MCP -.-> REC
    HANDOFF -.-> REC
    REC -.-> SLA["agent-sla<br/>Evaluation and CI release gates"]
    SLA -.-> FDE

    classDef core fill:#FC4F00,stroke:#FC4F00,color:#09090B,font-weight:bold
    classDef engine fill:#111114,stroke:#52525B,color:#FFFFFF
    classDef external fill:#27272A,stroke:#94A3B8,color:#FFFFFF
    class AGENT core
    class FDE,MEM,ECON,ROUTER,GUARD,HANDOFF,MCP,REC,SLA engine
    class LLM,SYSTEMS external
```

## Quick Start

```bash
# Python: record and replay an agent run
git clone https://github.com/datamatixpro/agent-flight-recorder.git
cd agent-flight-recorder
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
pytest -q
python examples/demo_agent_workflow.py
```

```bash
# Node.js: turn an OpenAPI specification into a guarded MCP server
git clone https://github.com/datamatixpro/mcp-forge.git
cd mcp-forge
npm test
node src/cli.mjs inspect --spec examples/sample-erp-openapi.json --readonly-default
```

## Commercial Pro Suites, DMX Packs & 14-Day FDE Sprints

**Start with open source. Scale with Datamatix.pro.** Every engine above remains available under Apache-2.0. For teams that want a faster path to deployment, [Datamatix.pro](https://datamatix.pro/) offers commercial agent packs and hands-on engineering.

### Enterprise Pro Packs

| Pro suite | Foundation | What we help your team deploy |
|---|---|---|
| **AI FinOps Cost-Cutter** | [agent-economics](https://github.com/datamatixpro/agent-economics) + [llm-router-lite](https://github.com/datamatixpro/llm-router-lite) | Team-wide cost dashboards, live provider telemetry, routing analysis, and executive ROI reporting |
| **Production Observability & SLA** | [agent-flight-recorder](https://github.com/datamatixpro/agent-flight-recorder) + [agent-sla](https://github.com/datamatixpro/agent-sla) | Shared observability, team alerting, and CI release gates tailored to your reliability requirements |
| **Enterprise MCP Connectors** | [mcp-forge](https://github.com/datamatixpro/mcp-forge) + [workflow-handoff](https://github.com/datamatixpro/workflow-handoff) | Governed connectors for CRM, ERP, payments, and commerce systems, with enterprise approval workflows |

Contact [info@datamatix.pro](mailto:info@datamatix.pro?subject=Enterprise%20Pro%20Packs) to discuss availability and scope for your environment.

### 14-Day Forward-Deployed Engineering Sprints

Work directly with our engineers to take one scoped business workflow from discovery to production:

1. **Days 1–3 — Discover:** Map the workflow, data, permissions, success metrics, and budget.
2. **Days 4–10 — Build:** Integrate models, tools, memory, and human approvals.
3. **Days 11–14 — Validate & hand over:** Run evaluations, review production readiness, and hand the system to your team.

**[Start a 14-day FDE sprint →](mailto:info@datamatix.pro?subject=14-Day%20Forward-Deployed%20Engineering%20Sprint)**

### Governed Agentic DMX Packs

Ready-made commercial packs for sales, support, finance, knowledge, and agent infrastructure. Browse the full catalog at **[datamatix.pro](https://datamatix.pro/)**.

| Pack | Product |
|---|---|
| **DMX-01** | [LinkedIn Automation Agentic System (Plug-and-Play)](https://datamatix.pro/product/linkedin-automation-agentic-system/) |
| **DMX-02** | [Autonomous Lead-to-CRM Revenue Agent Pack (HubSpot & Salesforce Ready)](https://datamatix.pro/product/lead-to-crm-revenue-agent-pack/) |
| **DMX-03** | [AI Voice SDR & Appointment Setter Pack (Low-Latency & Compliant)](https://datamatix.pro/product/ai-voice-sdr-appointment-setter-pack/) |
| **DMX-04** | [Tier-1 Support & Escalation Agent Pack (Policy-Grounded & SLA-Safe)](https://datamatix.pro/product/tier-1-support-agent-pack/) |
| **DMX-05** | [Finance Ops & Invoice-to-ERP Agent Pack (3-Way Match & Audit-Ready)](https://datamatix.pro/product/invoice-to-erp-agent-pack/) |
| **DMX-06** | [WhatsApp Slack Concierge Pack (RBAC-Scoped Ops & Support Agent)](https://datamatix.pro/product/whatsapp-slack-concierge-pack/) |
| **DMX-07** | [Agentic Cybersecurity & Prompt-Injection Defense Suite](https://datamatix.pro/product/agentic-cybersecurity-defense-suite/) |
| **DMX-08** | [Agentic Evals & Benchmark Harness](https://datamatix.pro/product/agentic-evals-benchmark-harness/) |
| **DMX-09** | [AI Guardrails Kit: PII Redaction, Policy Gates & Audit Logs](https://datamatix.pro/product/ai-guardrails-kit/) |
| **DMX-10** | [MCP Server Starter Pack (12 Production Connectors)](https://datamatix.pro/product/mcp-server-starter-pack-12-connectors/) |
| **DMX-11** | [Permission-Aware RAG Pipeline Pack (ACL-Filtered & Cited Answers)](https://datamatix.pro/product/permission-aware-rag-pipeline-pack/) |
| **DMX-12** | [HITL Approval SDK & Agent Kill-Switch (Budget Caps & Circuit Breakers)](https://datamatix.pro/product/hitl-approval-sdk/) |
| **DMX-13** | [Competitor Intel Agent Pack (Daily Diffs, Battlecards & Exec Briefs)](https://datamatix.pro/product/competitor-intel-agent-pack/) |
| **DMX-14** | [FDE Discovery & System-Mapping Kit](https://datamatix.pro/product/fde-discovery-kit/) |
| **DMX-15** | [Agentic ROI Calculator & Unit-Economics Kit (CFO-Ready NPV & Payback)](https://datamatix.pro/product/agentic-roi-calculator/) |
| **DMX-16** | [Multi-Agent LangGraph Blueprint + MCP Gateway (State & Traces)](https://datamatix.pro/product/multi-agent-langgraph-blueprint/) |
| **DMX-17** | [Datamatix Plug-and-Play Agentic AI Operating System (White-Label Ready)](https://datamatix.pro/product/datamatix-agentic-ai-operating-system/) |
| **DMX-18** | [Complete Agentic Vault — All 17 Production AI Agent Packs](https://datamatix.pro/product/complete-agentic-vault/) |

---

<p align="center">
  <b>Have an AI workflow that needs to reach production?</b><br/>
  <a href="https://datamatix.pro/">datamatix.pro</a> &nbsp;·&nbsp; <a href="mailto:info@datamatix.pro">info@datamatix.pro</a><br/><br/>
  <sub>Found a bug or have a feature request? Open an issue in the relevant repository. Please do not post credentials or sensitive data in public issues.</sub>
</p>
