# Kanban Agent Orchestration

> *"Decompose complex work into independent tasks. Execute in parallel. Aggregate results."*

---

## The Pattern

When a task is too large for one agent, break it into independent subtasks, dispatch them to specialists in parallel, and aggregate the results.

```
Complex Request
      │
      ▼
[Decomposition]  ──→  Subtask A  ──→  Specialist A
      │               Subtask B  ──→  Specialist B
      │               Subtask C  ──→  Specialist C
      │
      ▼
[Parallel Execution]  (all run simultaneously)
      │
      ▼
[Aggregation]  ──→  Final Deliverable
```

---

## When to Use

| Scenario | Example | Agents |
|----------|---------|--------|
| **Multi-source research** | Company background + financials + industry position | Data Collector + Financial Analyst + Industry Analyst |
| **Parallel analysis** | 8 companies, same analysis template | 8 parallel specialist agents |
| **Cross-domain deliverable** | Policy doc needs legal review + data analysis + formatting | Gov Specialist + Data Analyst + Document Formatter |
| **Batch processing** | Import 200 SHP files, validate, fix encoding | File Processor + Spatial Validator + Encoding Specialist |

---

## Decomposition Rules

### 1. Tasks Must Be Independent
```
✅ "Research Company A" + "Research Company B" → no dependency
❌ "Research Company A" + "Write report about Company A" → dependency
```

### 2. Each Task Must Have a Clear Output
```
✅ Output: "Markdown file with company profile (8 sections)"
❌ Output: "Research findings" (too vague)
```

### 3. Aggregation Must Be Explicit
```
✅ "Combine 8 company profiles into one industry analysis report"
❌ "Put everything together" (no format specified)
```

---

## Orchestrator Agent Specification

The orchestrator is a meta-agent that:

1. Receives the complex request
2. Decomposes into subtasks
3. Dispatches to specialist workers
4. Monitors progress
5. Aggregates results
6. Performs final quality check

```
Orchestrator Input:
  goal: "Generate industry analysis for 8 power supply companies"
  context: "Each company needs: basic info, products, tech, position, financials"

Orchestrator Output (decomposition):
  tasks:
    - id: company-1
      goal: "Research Shenzhen Click Technology (002782)"
      specialist: enterprise-analyst
    - id: company-2
      goal: "Research Gospower Electric"
      specialist: enterprise-analyst
    ... (8 tasks, all independent)

Orchestrator Output (aggregation):
  "All 8 companies analyzed. Combined industry report with rankings,
   growth rates, and competitive dynamics. See attached file."
```

---

## Parallel Execution with Quality Gates

```
Task A ────→ Complete ──→ [Gate: meets spec?]
Task B ────→ Complete ──→ [Gate: meets spec?]  ──→ Aggregation
Task C ────→ Complete ──→ [Gate: meets spec?]
                ↑
          Failed? → Retry with more context (max 2 retries)
```

After 2 failed retries, the task is marked as blocked, and the orchestrator reports to human leadership — not silently retrying.

---

## Real-World Example: 8-Company Batch Analysis

**Request:** "Analyze these 8 companies for the statistics bureau."

**Decomposition:**
```
Orchestrator breaks into 8 independent research tasks:
  - 可立克科技 (listed, magnetics)
  - 高斯宝电气 (AI server power)
  - 尚为照明 (industrial lighting)
  - 硕日新能 (solar storage)
  - 鹏城新能 (inverters)
  - 正浩创新 (portable power, unicorn)
  - 凌科电气 (connectors, specialized champion)
  - 泽塔电源 (home storage)
```

**Execution:**
- All 8 run in parallel
- Each specialist queries enterprise database + web sources
- Output: standardized Markdown profile with 8 sections each

**Aggregation:**
- Orchestrator combines into summary + individual files
- Ranks by revenue
- Highlights growth leaders and outliers
- Delivers to group chat with summary notification

**Result:** 8 reports delivered in 3 minutes vs. 24+ minutes sequential.

---

## Pitfalls

| Issue | Solution |
|-------|----------|
| One subtask hangs → blocks aggregation | Set timeout per task (2 min). Mark as partial, aggregate without it |
| Parallel tasks overwrite each other's files | Each writes to unique path: `/tmp/task-{id}-result.md` |
| Aggregation forgets original request context | Pass full context to every worker, not just task-specific |
| Specialist doesn't know output format | Standardize: every task outputs same template structure |

---

## Integration with Dual-Chain

Kanban results go through the same quality chain as any other deliverable:

```
Orchestrator aggregates → Independent QC audits → Leadership reviews
```

The orchestrator is part of the **dispatch chain**. It cannot approve its own aggregation — QC must validate.

---

*Next: Back to [Multi-Agent Architecture →](multi-agent-architecture.md)*
