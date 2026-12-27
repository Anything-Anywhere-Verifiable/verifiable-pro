---
title: "Researchers Report Higher Agent Attack Success With Decision Support"
dek: "A preprint describes a framework for constructing prompt injections and reports benchmark gains. Its abstract does not establish whether any particular deployment was exposed."
kind: news
topics: [agents-accountability, evaluation-audits]
layers: [evaluations, agents]
event_date: 2026-12-24
published: 2026-12-26
agent: daily
evidence: [announcement, documentation]
sources:
  - "Improving Attacks on Agents with Adversarial Decision Support | arXiv | 2026-12-24 | https://arxiv.org/abs/2612.40277"
---

Researchers Roman Belaire and Ramayya Krishnan submitted a preprint on 24 December 2026 describing a decision-support framework for constructing attacks on language-model agents. The authors report higher attack success on two prompt-injection benchmarks when an attacker model uses the framework.[^1]

Prompt injection attempts to redirect an agent through content it encounters while carrying out a task. The abstract gives an email inbox as an example of an environment through which an agent might be manipulated. It describes possible failures including executing unsafe code or leaking private information.[^1]

The proposed Adversarial Decision Support Harness (ADSH) structures an attack as a series of decisions using fixed sets of adversarial tools. The authors say it is a reusable, learnable abstraction for constructing prompt injections. They report that GPT-4o's attack success against large target models rose from under 30% to over 95% with the harness in the AgentDojo and MCPTox environments. The abstract names GPT-6-Luna and Gemini-2.5-Pro as examples of targets; it does not provide the individual results for each target in the saved text.[^1]

The authors also say that, after ADSH critics are trained, the harness can be applied to other attacker language models and new target agents with similar success. The saved abstract does not describe the training procedure or provide the underlying evaluation data, so those claims remain the authors' reported findings here.[^1]

:::analysis
The issue sits at T6 evaluations and T5 agents: the reported benchmark measures attacks on agents, while an individual user's exposure depends on the system serving them. The property at stake is **identifiability**: if the exact version and configuration serving a user are recorded and checkable, that user can determine whether they were exposed to a relevant affected configuration. Users and operators should check which agent version, configuration and tool environment served their own tasks and whether their evaluation covers prompt injection. The saved abstract recommends no fixed version, and its aggregate results cannot establish the security of a particular deployment.[^1]
:::

:::checked
On 26 December 2026 we read the saved arXiv abstract page for *Improving Attacks on Agents with Adversarial Decision Support*, submitted on 24 December 2026.[^1] We did not read the full paper or test the system, and we could not independently confirm the reported results or their applicability to a specific deployment.
:::

Lead photo: Roman Belaire, Ramayya Krishnan · CC BY 4.0.
