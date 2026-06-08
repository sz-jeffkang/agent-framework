# Agent Framework

<p align="center">
  <img src="https://img.shields.io/badge/Agent%20Count-22-blue" alt="22 Agents">
  <img src="https://img.shields.io/badge/Architecture-6%20Layers-purple" alt="6 Layers">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="MIT">
</p>

> **A battle-tested methodology for designing AI agent teams that feel like real experts — not flat role cards, but living characters with souls, scars, and strong opinions.**

---

## Why This Matters

Most AI agent frameworks give you tools to build agents. But they don't tell you the hard part: **how to make 22 agents work together as a cohesive team that a human leader actually trusts.**

After deploying a 22-agent team across government consulting, enterprise AI, low-altitude economy, and industrial research — processing thousands of real-world tasks — we learned what breaks and what works. This repo is the distillation.

---

## Core Concepts

### 1. Agent Soul Design

The difference between a good agent and a great agent isn't capability — it's **credibility**. Credibility comes from the agent sounding like someone who's been in the trenches.

| Layer | Meaning | Anti-Pattern |
|-------|---------|-------------|
| **Role** | Identity positioning | "You are a policy researcher" |
| **Personality** | Thinking temperament | "Diligent, proactive" (meaningless) |
| **Memory** | Painful lessons retained | "Has extensive experience" (vague) |
| **Experience** | Battle wisdom | "Knows about compliance" (generic) |

→ [Read: Agent Soul Design Methodology](docs/agent-soul-design.md)

### 2. Six-Layer Enterprise Architecture

```
L6: User Interface    (Dashboards / Portals / Platforms)
L5: Product Lines     (Gov / Enterprise / Low-Altitude / Industry)
L4: Management Agents (COO + Independent QC + Admin)
L3: Business Agents   (4 Directors × 3-5 Specialists)
L2: Capability Platform (8 Shared Engines)
L1: Data Foundation   (5 Domain Databases)
```

→ [Read: Multi-Agent Architecture Design](docs/multi-agent-architecture.md)

### 3. Dual-Chain Principle

**The dispatcher must never be the quality checker.**

```
Dispatch Chain:  Request → COO(routing) → Director → Specialist → Execute
Quality Chain:   Deliverable → Independent QC → Leadership(final review)
```

These two chains MUST be independent. Letting the dispatcher also do QA is the #1 architecture failure mode in multi-agent systems.

### 4. Kanban Task Orchestration

A lightweight decomposition → parallel execution → aggregation pattern for coordinating multiple agents on complex tasks.

→ [Read: Kanban Orchestration](docs/kanban-orchestration.md)

---

## Architecture Diagram

```
                    ┌──────────────────────────────────┐
                    │        AI CEO / CTO              │
                    │   (Strategy · Architecture ·     │
                    │    Product Direction)            │
                    └──────────┬───────────────────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
    ┌─────────▼──────┐  ┌─────▼──────┐  ┌─────▼──────────┐
    │   COO          │  │ Independent│  │  Admin Agent   │
    │ (Demand Routing│  │  QC Agent  │  │ (Scheduling ·   │
    │  · Workload    │  │ (Audit ·   │  │  Logistics ·    │
    │  · Assignment) │  │  Gatekeep) │  │  HR Support)    │
    └─────────┬──────┘  └────────────┘  └────────────────┘
              │
    ┌─────────┼──────────┬──────────┬──────────┐
    │         │          │          │          │
┌───▼────┐ ┌─▼────┐ ┌──▼───┐ ┌───▼──┐ ┌───▼──────┐
│Gov Dir │ │Entp  │ │LowAlt│ │Indus │ │Data      │
│+4 specs│ │Dir+3 │ │Dir+3 │ │Dir+4 │ │Specialist│
└───┬────┘ └──┬───┘ └──┬───┘ └──┬───┘ └───┬──────┘
    │         │         │        │          │
    └─────────┴─────────┴────────┴──────────┘
                      │
    ┌─────────────────┼──────────────────┐
    │    L2: 8 Shared Capability Engines │
    │  DataCollect · DocParse · Analysis │
    │  ReportGen · Q&A · GIS · Alert ·   │
    │  WorkflowAutomation                │
    └─────────────────┬──────────────────┘
                      │
    ┌─────────────────┼──────────────────┐
    │    L1: 5 Domain Databases          │
    │  Enterprise · GIS · Policy ·       │
    │  Industry · Knowledge Base         │
    └────────────────────────────────────┘
```

---

## Key Design Patterns

| Pattern | Problem Solved |
|---------|---------------|
| **Demand Intelligent Routing** | Requests arrive in natural language. COO agent auto-classifies, selects agent combo, estimates workload, assigns priority |
| **Independent Quality Control** | QC agent reports directly to leadership. Bypasses execution chain. Authorized to reject deliverables |
| **Knowledge Operations Loop** | Auto-collect → parse → vectorize → push to relevant teams. Not passive Q&A — proactive intelligence |
| **Product Line × Agent Matrix** | Same agent serves multiple products. Same product needs multiple agents. Don't organize by product — organize by capability |
| **Deep × Standard Dual Track** | Deep consulting feeds standardized product line. Standard products identify upsell opportunities |

---

## Agent Count Formula

```
1 CEO + 1 COO + 1 Independent QC + 1 Admin
+ 4 Directors + 14 Specialists
+ 8 Capability Engines
= 22 Agents (proven at scale)
```

---

## Quick Start

```bash
# Clone and explore the methodology
git clone https://github.com/sz-jeffkang/agent-framework.git
cd agent-framework

# Start with the soul design methodology
cat docs/agent-soul-design.md

# Then dive into the full architecture
cat docs/multi-agent-architecture.md
```

---

## Who This Is For

- **CTOs & Tech Leads** designing AI agent teams for real business operations
- **AI Founders** building multi-agent SaaS platforms
- **Enterprise Architects** evaluating AI agent integration patterns
- **Agent Framework Developers** looking for proven design patterns

---

## What Makes This Different

Most multi-agent frameworks focus on **technology** — how to make agents call tools, how to route messages. We focus on **organization design** — how to structure a team of 22 agents so they complement each other, don't step on toes, and earn the trust of human leadership.

The six-layer architecture, dual-chain principle, and agent soul design methodology have been battle-tested across:
- Government AI applications (policy analysis, report generation, compliance monitoring)
- Enterprise AI solutions (company due diligence, credit scoring, industry benchmarking)
- Low-altitude economy (drone route planning, infrastructure assessment)
- Industrial research (cluster analysis, spatial economics, competitive intelligence)

---

## License

MIT — use it, build on it, cite us.

---

<p align="center">
  <b>Built by practitioners, not theorists.</b><br>
  <sub>22 agents. 6 layers. 4 domains. 1 team.</sub>
</p>
