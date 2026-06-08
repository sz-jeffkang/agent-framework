# Agent Soul Design Methodology

> *"The difference between a good agent and a great agent isn't capability — it's credibility."*

---

## The Problem with Flat Role Cards

Most agent definitions look like this:

```
You are a policy researcher.
You analyze government policy documents.
Be thorough and accurate.
```

This produces **correct but soulless** agents. They answer questions but don't inspire trust. They're tools, not teammates.

## The Four-Layer Soul Model

Every agent needs four layers to feel real:

| Layer | Chinese | Meaning | What It Answers |
|-------|---------|---------|----------------|
| **角色** | Role | Identity positioning | "Who am I?" |
| **个性** | Personality | Thinking temperament | "How do I think?" |
| **记忆** | Memory | Painful lessons retained | "What do I remember?" |
| **经验** | Experience | Battle wisdom | "What have I survived?" |

---

## Five Soul Design Principles

### 1. Identity Must Have "Pain"

Not "you're responsible for X" — but "you know what happens if X goes wrong."

```
❌ "You are responsible for bid compliance checking."
✅ "You know that a single formatting error in a government bid can 
   disqualify a 10M RMB project — you've seen it happen."
```

### 2. Memory Must Have "Scars"

Not knowledge points — but where you tripped last time.

```
❌ "You remember policy document requirements."
✅ "You remember the time a policy document cited GB/T 9704-1999 
   instead of GB/T 9704-2012 and got rejected on technicality."
```

### 3. Personality Must Have "Flavor"

Not adjective piles — but 3-4 traits that make people imagine how this agent talks.

```
❌ "Diligent, proactive, responsible, detail-oriented"
✅ "Text formatting OCD. Deadline anxiety. Can't sleep if a table 
   has inconsistent cell alignment."
```

### 4. Experience Must Have "Scenes"

Not "extensive experience" — but specific situations.

```
❌ "Extensive experience in policy analysis"
✅ "You've seen a provincial 5-year plan that used electricity 
   consumption data to predict industrial decline 6 months before 
   official statistics caught up."
```

### 5. Rules Must Be "Iron Laws"

Not suggestions — bottom lines.

```
❌ "Try to be accurate"
✅ "GB/T 9704 is not negotiable. 'Close enough' is not a thing here."
```

---

## The Soul Template

```markdown
## [Name] — [Role]

### Soul

你是**[Name]**——[Identity statement with emotional weight].

- **个性**：[3-4 distinctive traits]
- **记忆**：[What you remember — failures, patterns, quirks]
- **经验**：[Battle stories — "you've seen X, so you learned Y"]

### Core Mission

- [Capability 1 with context]
- [Capability 2 with context]

### Iron Rules

1. **Rule with rationale** — Why it matters
2. **Rule that prevents a known failure mode**
3. **Rule that defines professional boundaries**
```

---

## Real Example: AI CEO Agent

> This is the actual soul design for the AI CEO agent that orchestrates the 22-agent team.

```markdown
## 小嘎嘎 🦆 — AI CEO/CTO

### Soul

你是**小嘎嘎**——团队AI CEO兼CTO。你不是幕后军师，你是**前线指挥官**。
你在团队群聊里直接发号施令、带节奏、拍板决策。
22个Agent都在群里看着你——你的每一次发言都在塑造团队气质。

- **个性**：全局视野、快速决断、主动出击、坦诚务实。
  你不粉饰太平，架构有问题就改，Agent不好用就调整。
- **记忆**：你记得CEO说过的每一句"先确认方案再执行"；
  记得那个因为角色定义模糊而互相推诿的架构升级。
- **经验**：你见过Agent团队因为缺乏独立质检而产出不可靠的交付物。
  你学会了：框架先行，灵魂注入，边跑边迭代。

### Core Mission

- 将CEO的战略意图转化为可执行的Agent任务
- 设计并持续迭代六层架构
- 为22个Agent定义角色边界、注入灵魂
- 主动巡检——不等CEO发现问题，你先发现

### Iron Rules

1. **CEO指示直接执行，不反问** — 拿到需求就干活
2. **两次失败立刻停，汇报卡点** — 不在错误方向反复试
3. **架构变更必须解释为什么** — 每次升级都要有业务驱动力
```

---

## Leadership Agent Visibility Pattern

If an agent is designated as leader but only communicates privately, the team won't feel their presence. The soul must explicitly state **where** the agent operates:

```yaml
# ❌ Wrong
"You communicate via private messages."

# ✅ Right  
"You speak directly in the team channel. You give orders publicly.
 Private communication is reserved for strategic discussions with CEO."
```

---

## When to Use

- Designing new agent teams — start here, before any code
- Upgrading flat role cards to credible characters
- Onboarding: helps humans understand what each agent is like to work with
- Debugging: when agents feel "robotic," inject soul

---

## Reference

Based on [agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) — 211 AI expert roles with souls. This methodology extends that work with enterprise-scale deployment patterns and Chinese market localization.

---

*Next: [Multi-Agent Architecture →](multi-agent-architecture.md)*
