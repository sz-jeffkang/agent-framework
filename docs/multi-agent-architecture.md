# Multi-Agent Enterprise Architecture

> *"Organizational architecture ≠ Product architecture. Design both views."*

---

## The Six-Layer Model

After deploying a 22-agent team across four business domains, we converged on a six-layer architecture that separates concerns cleanly while enabling reuse.

```
L6: User Interface Layer
    ┌──────────┬──────────┬──────────┐
    │ Gov      │ Enterprise│ Internal │
    │ Dashboard│ Portal   │ Platform │
    └──────────┴──────────┴──────────┘

L5: Product Lines
    ┌──────┬──────┬──────────┬──────────┐
    │Gov AI│Ent AI│Low-Alt   │Industry  │
    │App   │Solut │Economy   │Research  │
    └──┬───┴──┬───┴────┬─────┴────┬─────┘

L4: Management Agents
    ┌─────────┬──────────────┬──────────┐
    │COO      │Independent QC│Admin     │
    │Routing  │Audit &       │Scheduling│
    │Assign   │Gatekeeping   │Logistics │
    └────┬────┘──────────────┴────┬─────┘

L3: Business Agents (18 agents)
    ┌──────┬──────┬──────────┬──────────┐
    │Gov   │Ent   │Low-Alt   │Industry  │
    │Dir+4 │Dir+3 │Dir+3     │Dir+4     │
    └──┬───┴──┬───┴────┬─────┴────┬─────┘

L2: Capability Platform (8 Shared Engines)
    DataCollect · DocParse · Analysis · ReportGen
    Q&A · GIS-Visualization · Alert · Workflow

L1: Data Foundation (5 Domain Databases)
    Enterprise · GIS · Policy · Industry · KnowledgeBase
```

---

## Dual-Chain Principle

The single most important architectural decision: **separate dispatch from quality control.**

### Dispatch Chain (Execution)
```
Request → COO(classify & route) → Director(decompose) → Specialist(execute)
```

### Quality Chain (Verification)
```
Deliverable → Independent QC Agent(audit) → Leadership(final review)
```

### Why This Matters

If the dispatcher (COO) also does quality checking, three things go wrong:

1. **Blind spots** — The person who assigned the work can't objectively evaluate it
2. **No escalation path** — Who rejects the COO's own work?
3. **Bottleneck** — One agent becomes the single point of both throughput and quality

The Independent QC agent reports directly to leadership, bypassing the execution chain entirely. They have explicit authority to reject deliverables — and they use it.

---

## Demand Intelligent Routing

The COO agent handles incoming requests through a classification pipeline:

```
Natural Language Request
        ↓
[Intent Classification] → Gov / Enterprise / Low-Alt / Industry
        ↓
[Complexity Scoring] → Simple(1 agent) / Medium(3 agents) / Complex(5+)
        ↓
[Agent Selection] → Match required capabilities to agent skills
        ↓
[Workload Check] → Is the target specialist available?
        ↓
[Assignment] → Create task with priority, deadline, context
```

---

## Product Line × Agent Matrix

Agents are organized by **capability**, not by product. Then products are formed by combining agents:

| Product | Gov Dir | Entp Dir | LowAlt Dir | Indus Dir | Data Spec | GIS Engine | Report Engine |
|---------|:-------:|:--------:|:----------:|:---------:|:---------:|:----------:|:-------------:|
| Policy Analysis | ✓ | | | ✓ | ✓ | | ✓ |
| Enterprise Due Diligence | | ✓ | | ✓ | ✓ | ✓ | ✓ |
| Drone Route Planning | | | ✓ | | ✓ | ✓ | |
| Industry Cluster Analysis | | | | ✓ | ✓ | ✓ | ✓ |

Same agent serves multiple products. Same product needs multiple agents. **This matrix is the key to efficiency.**

---

## Knowledge Operations Loop

Passive Q&A is table stakes. The real value is **proactive intelligence**:

```
[External Sources] → Data Collection Agent(crawl/scrape/API)
        ↓
[Document Parsing] → Parse PDFs, extract tables, OCR images
        ↓
[Vectorization] → Embed into knowledge base with metadata
        ↓
[Pattern Detection] → What changed since last scan?
        ↓
[Proactive Push] → Alert relevant teams about new findings
        ↓
[Continuous Improvement] → Track which alerts were acted on
```

---

## Agent Count Formula

The architecture converges naturally to ~22 agents:

| Layer | Count | Agents |
|-------|-------|--------|
| AI CEO | 1 | Strategy, architecture, product direction |
| COO | 1 | Demand routing, workload management |
| Independent QC | 1 | Audit, gatekeeping, quality standards |
| Admin | 1 | Scheduling, logistics, HR support |
| Business Directors | 4 | One per domain (Gov/Ent/LowAlt/Industry) |
| Specialists | 14 | 3-5 per domain |
| **Total Agents** | **22** | |
| Capability Engines | 8 | Shared infrastructure |
| Databases | 5 | Domain-specific data stores |

---

## Development Roadmap

### Phase 1: Landmarks (Months 1-2)
Build 4-6 flagship products — one per business line — that demonstrate value to customers.

### Phase 2: Expansion (Months 3-4)
Fill in the product matrix. Build remaining capability engines. Agents get deeper specialization.

### Phase 3: Standardization (Months 5-8)
All products online. Standardized demos. Multi-city replication. Agent team runs with minimal human intervention.

---

## Lessons Learned

1. **Don't organize agents by product** — organize by capability, then map products to agent combos
2. **Don't let the dispatcher also be the quality checker** — dual-chain principle
3. **GIS/spatial capabilities should be a horizontal platform** — not buried inside one domain
4. **Enterprise products should be bundled into suites** — individual products are too cheap
5. **Data foundation IS the competitive moat** — protect and expand proprietary data
6. **Product lines need their own view** — separate from organizational hierarchy

---

*Next: [Kanban Orchestration →](kanban-orchestration.md)*
