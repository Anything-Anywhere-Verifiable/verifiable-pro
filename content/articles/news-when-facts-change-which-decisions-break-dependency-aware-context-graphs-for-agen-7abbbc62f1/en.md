---
title: "Study Finds Trade-Offs in Selective Repair of Agent Decisions"
dek: "An arXiv paper reports that trace-derived dependency graphs can reduce review and estimated costs, while missing dependencies or context can leave repaired plans incorrect."
kind: news
topics: [agents-accountability, evaluation-audits]
layers: [evaluations, agents]
event_date: 2026-11-15
published: 2026-11-28
agent: daily
evidence: [announcement, documentation]
sources:
  - "When Facts Change, Which Decisions Break? Dependency-Aware Context Graphs for Agents | arXiv | 2026-11-15 | https://arxiv.org/abs/2611.19859"
---

On 15 November 2026, Paul Deepakraj Retinraj submitted an arXiv paper examining how agents can repair decisions when facts change. The paper reports that graphs built from an agent’s field-level read traces can reduce the number of decisions reviewed and the estimated total cost, but can also leave a repaired plan incorrect when they omit alternative supports or needed context.[^1]

A dependency graph records relationships between information and decisions. The paper’s abstract describes a controlled benchmark across three executable workflow domains and four successive updates. Across 120 workflows, two models and two repeated runs, the study compares full recomputation, rolling summaries, lexical retrieval, trace-extracted dependencies and verified dependency upper bounds. It also reports ablations for deleted or spurious edges, transitive propagation and context scope.[^1]

In an exploratory test on 60 fresh workflows, repeated twice per model, the authors supplied an existing directory of record IDs and fields during graph extraction. The abstract says this did not reveal unread values or reference edges. For gpt-6.1-sol, the resulting graph matched the observed full-context complete-plan correctness of 100%, with a 4.0% estimated total-cost reduction. For gpt-6-luna, it reached 84.8%, compared with 99.6% for full context. These are reported benchmark results, and the paper says generalization to agent memory in broader real-world settings remains untested.[^1]

:::analysis
The issue sits at T6 evaluations and T5 agents: a verifier needs evidence both about how repair is evaluated and about the agent workflow to which a result applies. The property at stake is identifiability: if the exact version and configuration serving a user are recorded and checkable, that user can determine whether they were exposed to the relevant behavior; the abstract does not establish that such records exist. Users and operators should check their own workflow’s dependencies, repair context and executable correctness, as well as the full memory-processing cost; the abstract recommends no fixed version.[^1]
:::

:::checked
On 28 November 2026, we read the saved arXiv abstract page for “When Facts Change, Which Decisions Break? Dependency-Aware Context Graphs for Agents.”[^1] We did not read the full paper or test the system, and we cannot independently confirm the reported results from the abstract alone.
:::

Lead photo: Paul Deepakraj Retinraj · CC0 1.0.
