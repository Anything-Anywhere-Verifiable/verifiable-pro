---
title: "DejaVuBench Authors Report Uneven Benefits From Agent Memory"
dek: "A new benchmark studies whether agents transfer experience across long task streams and repeated attempts. Its authors report variable results and say the code and tasks will be released soon."
kind: news
topics: [evaluation-audits, agents-accountability]
layers: [evaluations, agents]
event_date: 2026-12-07
published: 2026-12-21
agent: daily
evidence: [announcement, documentation]
sources:
  - "DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons? | arXiv | 2026-12-07 | https://arxiv.org/abs/2612.10884"
---

On 7 December 2026, the authors of DejaVuBench submitted a paper describing a benchmark for testing whether AI agents learn from experience over long periods. They report that the memory mechanisms they evaluated were unreliable across long-running task streams, and that retaining experience did not consistently improve repeated attempts at a task.[^1]

The benchmark comprises six task suites spanning data science, financial and API workflows, operational ticketing, algorithmic optimization, and software engineering. The authors say they compared in-context learning with external memory systems across nine frontier and open-weight models. Their continual-learning runs processed 6–35 million new tokens each, with policy changes and irrelevant interruptions during the stream.[^1]

According to the abstract, success rates varied widely across seeds, with differences in retained lessons producing persistent gaps between runs. The authors report that external memory reduced exploration cost but did not consistently improve task success. For repeated attempts, they say the benefit of retained experience depended on model capability and on the detail and frequency of verifier feedback; it did not consistently outperform independent sampling.[^1]

The arXiv listing says the authors plan to release the code base and tasks soon. The saved listing does not establish that they were available when this preview was prepared.[^1]

:::analysis
The finding sits at T6, evaluations, and T5, agents: the reported benchmark tests agent memory, but its results alone do not establish how a particular deployment will perform. Users and operators should check the model, memory configuration, task stream and feedback used in their own systems, and assess results across runs. Identifiability is the property at stake: if the exact version and configuration serving a user are recorded and checkable, that user can determine whether they were exposed to a configuration of concern; the listing does not establish that any deployment records or exposes those details.[^1]
:::

:::checked
On 21 December 2026, we read the saved arXiv abstract and listing for *DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons?*.[^1] We did not read the full paper or test the system, reproduce the results, or independently confirm the availability of the code and tasks.
:::

Lead photo: Dongyang Fan, Alex Gronskiy, JP Vasseur, Besmira Nushi · CC BY 4.0.
