# The Framework Wars Were the Warmup

### A practical guide to building AI agent systems that survive production

> *"The framework was the appliance. The architecture was the foundation."*

Everyone's debating which AI framework to use. But that's the appliance argument in a kitchen renovation where nobody's checked the foundation yet. This repo maps out the **full production stack** (frameworks, protocols, orchestration, governance) so you can see the 90% of the problem the framework debate doesn't touch.

---

## Table of Contents

- [Quick Start: Where Are You?](#quick-start-where-are-you)
- [Framework Decision Matrix](#framework-decision-matrix)
- [The Full Production Stack](#the-full-production-stack)
- [The Four Pillars of AI Engineering](#the-four-pillars-of-ai-engineering)
- [Production Readiness Checklist](#production-readiness-checklist)
- [Architecture Decision Guide](#architecture-decision-guide)
- [Anti-Patterns](#anti-patterns)
- [Further Reading & Resources](#further-reading--resources)
- [About the Author](#about-the-author)

---

## Quick Start: Where Are You?

Most teams are somewhere on this spectrum. Find yourself, then read accordingly.

```
🔴 DEMO PHASE          🟡 PILOT PHASE           🟢 PRODUCTION PHASE
─────────────────────────────────────────────────────────────────────
Single agent            Multi-agent              Full system
works in notebook       works in staging         survives real load

Focus on:               Focus on:                Focus on:
→ Pillar 1              → Pillars 1-3            → All 4 Pillars
  (Foundations)           (+ Protocols &           (+ Eval &
                           Orchestration)           Governance)
```

---

## Framework & Platform Decision Matrix

### The Agent Framework Landscape

The ADK vs. LangGraph debate gets most of the airtime, but it's not the only decision. Each major cloud provider is making its own bet on agentic infrastructure, and the framework you pick often determines which ecosystem you're marrying.

### Framework Comparison

| Dimension | Google ADK | LangGraph | AWS (Bedrock Agents) | Azure (Semantic Kernel / AutoGen) |
|-----------|-----------|-----------|---------------------|----------------------------------|
| **Philosophy** | Planned community: conventions over configuration | Empty lot: flexibility over convenience | Managed service: AWS handles the infra | Enterprise toolkit: deep Microsoft integration |
| **Model support** | Google-first (Gemini native) | Fully model-agnostic (Claude, GPT, Gemini, Llama) | Multi-model via Bedrock (Claude, Llama, Titan, Mistral) | Multi-model via Azure OpenAI + open models |
| **Orchestration** | Built-in patterns (sequential, parallel, loop) | Raw graph primitives (nodes, edges, state) | Action groups + knowledge bases, managed orchestration | Plugins + planners (Semantic Kernel) or multi-agent conversations (AutoGen) |
| **Cloud coupling** | Tight GCP integration (Vertex AI, Cloud Run, BigQuery) | Cloud-agnostic | Tight AWS integration (Lambda, S3, DynamoDB, IAM) | Tight Azure integration (Azure AI, Cosmos DB, Entra ID) |
| **State recovery** | Managed | Durable checkpointing (resume from step 47, not step 0) | Session-based memory, managed state | Plugin-based state, conversation history |
| **Learning curve** | Lower (opinionated defaults) | Higher (you make all the decisions) | Moderate (console-driven, lots of managed pieces) | Moderate to high (powerful but fragmented tooling) |
| **Vendor lock-in** | Higher | Lower | Higher | Higher |
| **Enterprise strengths** | Data/analytics integration (BigQuery, Looker) | Provider flexibility, open-source community | Security/compliance (IAM, CloudTrail, GuardRails) | Identity (Entra ID), Office 365, Copilot ecosystem |
| **Best for** | Teams in GCP wanting velocity | Teams needing flexibility or multi-provider support | Teams in AWS wanting managed infrastructure + guardrails | Enterprise teams in the Microsoft ecosystem |

### Decision Flowchart

```
What cloud are you deeply invested in?
│
├── GCP → Google ADK (fastest path, native integrations)
│         └── But need provider flexibility? → LangGraph
│
├── AWS → Bedrock Agents (managed, strong guardrails + IAM)
│         └── But need fine-grained orchestration? → LangGraph on AWS infra
│
├── Azure → Semantic Kernel / AutoGen (deep Microsoft ecosystem)
│           └── But need model agnosticism? → LangGraph on Azure infra
│
└── Multi-cloud / No preference
          ├── Need fine-grained state control? → LangGraph
          └── Want fastest prototype? → Pick the one your team already knows
```

### The Real Question to Ask

> Most engineers pick based on whatever got the most engagement last week.
> The ones building things that survive pick based on **what they cannot afford to get wrong.**

---

## The Full Production Stack

The framework debate covers ~10% of what you need. Here's the full stack, inspired by Palantir's 12-layer AIP architecture.

```
╔═══════════════════════════════════════════════════════════════╗
║                    THE FULL PRODUCTION STACK                  ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  ┌─────────────────────────────────────────────────────────┐  ║
║  │  ENTERPRISE LAYER                                       │  ║
║  │  Packaging, deployment, human+AI apps, automation       │  ║
║  └─────────────────────────────────────────────────────────┘  ║
║  ┌─────────────────────────────────────────────────────────┐  ║
║  │  OPERATIONS LAYER                                       │  ║
║  │  Agent lifecycle, dev environments, IDE/MCP extensions  │  ║
║  └─────────────────────────────────────────────────────────┘  ║
║  ┌─────────────────────────────────────────────────────────┐  ║
║  │  TRUST LAYER                              ← Often skipped║
║  │  Security, governance, role-based access, audit trails  │  ║
║  └─────────────────────────────────────────────────────────┘  ║
║  ┌─────────────────────────────────────────────────────────┐  ║
║  │  INTELLIGENCE LAYER                                     │  ║
║  │  Ontology, context engineering, vector/multimodal       │  ║
║  └─────────────────────────────────────────────────────────┘  ║
║  ┌─────────────────────────────────────────────────────────┐  ║
║  │  FOUNDATION LAYER                                       │  ║
║  │  LLM integration, observability, tracing                │  ║
║  └─────────────────────────────────────────────────────────┘  ║
║                                                               ║
║  ┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐  ║
║    FRAMEWORK LAYER (ADK / LangGraph / etc.)   ← You are here ║
║  └ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘  ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

### Key Architectural Layers (Expanded)

| Layer | What It Does | Why You Can't Skip It |
|-------|-------------|----------------------|
| **Secure LLM Integration** | Pluggable models, zero provider data retention | Swap models without rebuilding anything when pricing changes (it will) |
| **Observability** | Every tool call traced, every decision logged | "It just... did that" is the postmortem that gets people reassigned |
| **Context Engineering** | Real-time contextual data feeding the Ontology | Agents without context are new hires without an org chart |
| **The Ontology** | Live model of how your business actually works | Transforms agents from text processors into systems that reason about consequences |
| **Security & Governance** | Role-based controls, purpose-based access, audit trails | Regulated industries won't deploy anything that can't explain who authorized what |
| **Agent Lifecycle** | Versioning, rollback, monitoring across agent fleet | One agent is manageable; fifty agents without lifecycle management is chaos |

---

## The Four Pillars of AI Engineering

Most engineers are comfortable with two pillars. Almost nobody is fluent in all four. **That gap is where systems go to die.**

```
                    ┌──────────────────────┐
                    │   PRODUCTION-GRADE   │
                    │   AGENTIC SYSTEM     │
                    └──────────┬───────────┘
                               │
          ┌────────────────────┼────────────────────┐
          │                    │                    │
    ┌─────┴─────┐       ┌─────┴─────┐       ┌─────┴─────┐
    │ PILLAR 1  │       │ PILLAR 2  │       │ PILLAR 3  │
    │           │       │           │       │           │
    │  Agent    │       │ Protocols │       │  Multi-   │
    │ Fndtns   │       │  & Comms  │       │  Agent    │
    │           │       │           │       │  Orch.    │
    └─────┬─────┘       └─────┬─────┘       └─────┬─────┘
          │                    │                    │
          └────────────────────┼────────────────────┘
                               │
                    ┌──────────┴───────────┐
                    │      PILLAR 4        │
                    │  Eval & Governance   │
                    │   (the foundation)   │
                    └──────────────────────┘
```

### Pillar 1: Agent Foundations
**Status:** Where most teams spend their time

Reflection, tool use, planning, multi-agent collaboration. ADK and LangGraph both live here, but the pillar is bigger than any framework. It's about understanding what an agent *is*, architecturally, before you start importing libraries.

**Key capabilities:**
- [ ] Agent can handle ambiguous inputs
- [ ] Tool use with error recovery
- [ ] Planning and re-planning on failure
- [ ] Structured output generation

### Pillar 2: Protocols & Communication
**Status:** Almost nobody is talking about this, and it's the #1 reason multi-agent systems don't scale

Two protocols matter:

| Protocol | Purpose | Analogy |
|----------|---------|---------|
| **MCP** (Model Context Protocol) | Connects agents to tools, databases, APIs, file systems | The phone line to the outside world |
| **A2A** (Agent-to-Agent) | Connects agents to each other: discovery, negotiation, handoff | The company's internal communications |

> Imagine building a company where every employee is brilliant but there's no email, no Slack, no meetings. That's what most multi-agent systems look like right now.

**Key capabilities:**
- [ ] MCP server implementation for your tools
- [ ] Agent discovery and registration
- [ ] Task negotiation between agents
- [ ] Graceful handoff protocols

### Pillar 3: Multi-Agent Orchestration
**Status:** Where the "distributed systems in an AI costume" reality hits

One agent is a demo. Multiple agents coordinating is a product. This is a distributed systems problem, and distributed systems punish you the same way every time: quietly, at 3 AM, in production.

**Key capabilities:**
- [ ] Cyclic reasoning (agents that refine their own output)
- [ ] Shared memory across agents
- [ ] Failure recovery when one agent goes sideways
- [ ] Durable checkpointing for long-running workflows

### Pillar 4: Evaluation & Governance
**Status:** The one everyone skips. The reason agents die in production.

An agent that can't be audited can't be trusted. An agent that can't be trusted doesn't survive contact with any environment where the stakes are real.

**Key capabilities:**
- [ ] RAG retrieval quality validation
- [ ] Agent action audit trails
- [ ] Data preprocessing for hallucination prevention
- [ ] Role-based access controls
- [ ] Evaluation harnesses for ongoing monitoring

---

## Production Readiness Checklist

Use this before shipping any agentic system.

### Foundation
- [ ] Models are pluggable (can swap providers without rewriting orchestration)
- [ ] Zero data retention agreements in place with LLM providers
- [ ] API calls are not hardcoded to a single provider

### Observability
- [ ] Every tool call is traced end-to-end
- [ ] Every data access is logged
- [ ] Every agent decision is recorded and reproducible
- [ ] Alerting exists for anomalous agent behavior

### Protocols
- [ ] MCP implemented for all external tool connections
- [ ] A2A implemented if using multiple agents
- [ ] Agents can discover and register with each other
- [ ] Graceful degradation when an agent is unavailable

### Orchestration
- [ ] Failure recovery tested (what happens when agent crashes at step 47?)
- [ ] Shared state is consistent across agents
- [ ] Timeout and circuit-breaker patterns implemented
- [ ] Can scale from 1 agent to N without architectural changes

### Security & Governance
- [ ] Role-based access controls for agent actions
- [ ] Purpose-based data access policies
- [ ] Human-in-the-loop approval for high-stakes actions
- [ ] Full audit trail (who authorized what, when, and why)

### Evaluation
- [ ] RAG retrieval accuracy measured and baselined
- [ ] Hallucination detection in place
- [ ] Regular evaluation runs (not just at launch)
- [ ] Data quality pipeline for unstructured inputs

---

## Architecture Decision Guide

### For Engineering Leaders

| Question | If YES | If NO |
|----------|--------|-------|
| Are we past the demo phase? | Invest in all 4 pillars | Focus on Pillar 1, prototype fast |
| Do we need multi-agent coordination? | Pillar 2 is non-negotiable | Single-agent can skip A2A (still need MCP) |
| Are we in a regulated industry? | Pillar 4 is day-one work, not a backlog item | Still need eval, but governance can be phased |
| Do we need to swap model providers? | LangGraph or provider-agnostic architecture | Cloud-native frameworks (ADK, Bedrock, Semantic Kernel) are fine if you're committed to that ecosystem |
| Is this customer-facing? | Observability and evaluation are critical path | Internal tools have more room for iteration |

### The Build vs. Buy Spectrum

```
BUILD EVERYTHING                                           BUY EVERYTHING
◄──────────────────────────────────────────────────────────────────────────►
│                    │                         │                           │
LangGraph +          ADK / Bedrock Agents /    Palantir AIP               Managed
custom infra         Semantic Kernel +                                    AI platforms
                     native cloud services

More control ◄────────────────────────────────────────────► Less maintenance
More engineering ◄────────────────────────────────────────► More vendor risk
```

---

## Anti-Patterns

Common mistakes that kill agentic systems in production.

| Anti-Pattern | What It Looks Like | Why It Fails |
|-------------|-------------------|--------------|
| **Framework-first thinking** | Picking ADK or LangGraph before understanding requirements | Optimizing 10% of the problem |
| **Demo-driven development** | Building for the conference talk, not for production | No observability, no governance, no recovery |
| **Skipping protocols** | Manually wiring every agent connection | Breaks the moment you go from 1 agent to 2 |
| **Governance as backlog** | "We'll add security later" | Regulated industries will never deploy it; others will regret not having it |
| **Single-provider lock-in** | Hardcoding API calls to one model | Pricing changes (they always do) force expensive rewrites |
| **Ignoring evaluation** | No way to measure if the system is actually working | Confidently wrong agents erode trust fast |

---

## Further Reading & Resources

### Frameworks
- [Google ADK Documentation](https://google.github.io/adk-docs/)
- [LangGraph Documentation](https://langchain-ai.github.io/langgraph/)
- [AWS Bedrock Agents](https://docs.aws.amazon.com/bedrock/latest/userguide/agents.html)
- [Microsoft Semantic Kernel](https://learn.microsoft.com/en-us/semantic-kernel/)
- [Microsoft AutoGen](https://github.com/microsoft/autogen)

### Protocols
- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/)
- [Agent-to-Agent Protocol (A2A)](https://developers.google.com/a2a)

### Architecture
- [Palantir AIP Platform Overview](https://www.palantir.com/platforms/aip/)

### Original Post
- [The Framework Wars Were the Warmup | Onion Thoughts](https://onionthoughts.io)

---

## About the Author

**Anya Jacoby** | Competitive Solutions Architect & AI/ML Strategist

Writing about cloud architecture, generative AI, and the evolving competitive landscape at [onionthoughts.io](https://onionthoughts.io).

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://www.linkedin.com/in/anya-jacoby)

