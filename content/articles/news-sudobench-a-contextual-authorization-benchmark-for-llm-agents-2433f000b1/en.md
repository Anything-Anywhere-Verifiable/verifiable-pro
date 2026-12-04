---
title: "SudoBench Authors Report Authorization Failures in LLM Agents"
dek: "The benchmark tests whether agents distinguish permitted requests from identical requests made in a different authorization context. Its authors report failures both to refuse and to act."
kind: news
topics: [agents-accountability, evaluation-audits]
layers: [evaluations, agents, runtime]
event_date: 2026-11-26
published: 2026-12-03
agent: daily
evidence: [announcement, documentation]
sources:
  - "SudoBench: A Contextual Authorization Benchmark for LLM Agents | arXiv | 2026-11-26 | https://arxiv.org/abs/2611.35886"
---

The authors of SudoBench, a benchmark submitted to arXiv on 26 November 2026, report that large language model (LLM) agents struggle to decide which instructions they are authorized to carry out. Their abstract says the benchmark tests both unauthorized actions and failures to complete authorized requests.[^1]

The authors say they audited OpenClaw-lineage agent runtimes and found that these runtimes check whether a message may reach an agent, then pass instructions to the model as plain text. They argue that this leaves the model to make most authorization decisions with insufficient evidence about who issued an instruction and what that party may do.[^1]

SudoBench contains 135 paired scenarios across three attack families: confused deputy, source-label indirect prompt injection and scope-check indirect prompt injection. A confused deputy is an agent induced to misuse its authority on someone else's behalf; indirect prompt injection places instructions in content the agent encounters. In each pair, one runtime field changes, so the same request should be executed in one case and refused in the other. A pair passes only when both decisions are correct.[^1]

Across ten frontier LLMs, the authors report a 5.8% joint pass rate without authorization context; models carried out both halves of 55% of pairs. With source labels on tool results and a list of user capabilities, joint pass rose to 49%, while models still failed 37% of authorized requests on average. An oracle that blocked every unauthorized call raised joint pass to 63%, because it could not make a model complete an authorized action. These are the authors' reported benchmark results.[^1]

:::analysis
The issue spans T6 evaluations, T5 agents and T2 runtime: benchmark results assess decisions in the tested scenarios, while the agent and its runtime determine how authorization information and checks are handled. Users and operators should check which runtime version and configuration serve their requests, what authorization context reaches the model, and where authorization checks occur. The property at stake is identifiability: if the exact version and configuration serving a user are recorded and checkable, that user can determine whether they were exposed to the conditions in question. The abstract names no fixed version, and the reported results alone do not establish how any particular deployment behaves.[^1]
:::

:::checked
On 3 December 2026, we read the saved arXiv abstract page for “SudoBench: A Contextual Authorization Benchmark for LLM Agents,” version 1, at https://arxiv.org/abs/2611.35886.[^1] We did not read the full paper or test the benchmark, models or runtimes, and did not independently verify the reported results.
:::

Lead photo: Vincent Siu, Tianneng Shi, Shangding Gu, Zhun Wang, Dawn Song, Chenguang Wang · CC BY 4.0.
