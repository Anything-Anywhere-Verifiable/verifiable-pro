---
title: "TagOut Paper Reports a Runtime Approach to Restricting Agent Tools"
dek: "A paper describes a way to enforce an allowed-tool list while telling an agent which tools are unavailable. Its reported results come from three agent domains."
kind: news
topics: [agents-accountability, evaluation-audits]
layers: [evaluations, agents, runtime]
event_date: 2026-12-02
published: 2026-12-09
agent: daily
evidence: [announcement, documentation]
sources:
  - "TagOut: Safely Restricting Agent Tools Without Over-Refusal or False Promises | arXiv | 2026-12-02 | https://arxiv.org/abs/2612.04470"
---

On 2 December 2026, Sudhanshu Jaiswal submitted a paper introducing TagOut, a training-free approach to restricting the tools available to AI agents. Its arXiv abstract says TagOut enforces an allowed-tool list at runtime and updates what the model sees about those restrictions.[^1]

The paper addresses situations such as a temporary chat without memory or a read-only session. According to the abstract, banning an attached tool in a prompt can lead a model either to refuse harmless requests or to call the tool anyway. Hiding the tool without explanation can leave the model promising actions it cannot perform.[^1]

TagOut removes restricted tool definitions and adds a short notice describing what is unavailable and how the agent can help instead, the author says. The abstract reports zero restricted calls and no false promises across three agent domains. It also says that, compared with prompt bans, TagOut produces helpful responses where those bans led to dead ends and lowers false refusals on OR-Bench-Hard below the level of an unrestricted agent. These are the paper's reported results; the saved abstract does not establish how the method will perform in a particular deployment.[^1]

:::analysis
The issue spans T5 evaluations, T4 agents and T2 runtime: the reported tests concern agent behavior, while the allowed-tool list is enforced at runtime. A user or verifier must still trust that their own deployment applies the intended list and presents the stated restrictions to the model; the abstract alone cannot establish either for a particular session. The property at stake is **identifiability**: if the exact version and configuration serving a user are recorded and checkable, that user can determine whether they were exposed to the relevant configuration. Users and operators should check which version and tool restrictions their own system uses and what evidence connects those settings to the session; the saved source does not recommend a fixed release version.[^1]
:::

:::checked
For this preview prepared on 9 December 2026, we read the saved arXiv abstract page for *TagOut: Safely Restricting Agent Tools Without Over-Refusal or False Promises*, submitted on 2 December 2026.[^1] We did not read the full paper or test the system, and cannot independently confirm the reported results or a deployment's configuration.
:::

Lead photo: Sudhanshu Jaiswal · CC BY 4.0.
