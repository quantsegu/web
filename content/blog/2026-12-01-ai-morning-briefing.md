---
title: "AI Morning Briefing: Tuesday 1 December 2026"
date: "2026-12-01"
description: "Anthropic delays its next model and asks Congress for AI speed limits, OpenAI proposes capability caps, AWS opens re:Invent with agents and data-catalog updates, and Google splits AI training from Search history."
tags:
  - AI
  - Data Platforms
  - Financial Services
---

**Window covered:** Monday 30 November 2026, 07:30 to Tuesday 1 December 2026, 07:30 (Europe/Zurich).

**Today in one line:** The two leading frontier labs both called for limits on how fast AI capability advances, on the same day AWS opened re:Invent with a wave of agent and data-platform launches.

---

## Governance, security, privacy & regulation

### Anthropic delays pretraining of its next model and asks Congress for "speed limits" — 30 Nov 2026 — [Amodei essay](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) · [TechCrunch](https://techcrunch.com/2026/11/30/anthropic-delays-its-next-ai-model-as-amodei-calls-for-laws-to-slow-the-frontier/) · [Washington Post](https://www.washingtonpost.com/technology/2026/11/30/anthropic-ceo-says-congress-should-act-slow-down-self-improving-ai/)

**What happened:** In a new essay, CEO Dario Amodei said Anthropic has pushed back pretraining of its next model by at least six weeks, from November to January, to strengthen model-weight security and alignment. According to TechCrunch, more than 100 technical staff were moved from RL, pretraining and inference to alignment, security and safeguards work, and Amodei said the delay was not triggered by any specific incident. As an experiment, Anthropic will also wait 14 days after training a new frontier model before using it for research that improves future models. He proposed legislation that would let a government body block training or deployment of models that cross capability thresholds without matching safety measures, require risk assessments and independent or government testing, and impose a 60 to 90 day wait before a much more capable model can be used to build its successor. He called a full pause "infeasible and undesirable".

**Why it matters:** A leading lab has publicly delayed its own frontier training run and tied that to a concrete legislative ask with specific waiting periods. For enterprises standardised on Claude, it is a signal that the next generation may arrive later than roadmaps assumed.

**Implications:** Plan model upgrades around current versions rather than an expected early-2027 jump. Critics quoted by TechCrunch called both the 14-day and 60 to 90 day periods too short, and noted tension with Anthropic's earlier lobbying positions; the details rest on the company's own account. Anthropic says the pause could be extended if it is not satisfied with progress by January.

### OpenAI proposes shared caps on how far superintelligence may exceed humans — 30 Nov 2026 — [OpenAI](https://openai.com/index/people-must-remain-in-control-of-the-future/) · [The Next Web](https://thenextweb.com/news/openai-superintelligence-limits-human-control-altman-brockman)

**What happened:** Hours after Anthropic's essay, Sam Altman and Greg Brockman proposed that labs agree on shared, evolving capability thresholds, with each step past a threshold requiring proof that safeguards are in place. OpenAI suggests perplexity (alongside other evaluations) as the yardstick but does not say where the first limit should sit. OpenAI also said it paused training and testing of its most capable models in September for safety and security work.

**Why it matters:** Two of the three largest labs now publicly back some form of capability pacing. The proposals differ sharply on enforcement: Anthropic wants a government role; OpenAI's post names no enforcer and no consequences.

**Implications:** Treat this as positioning, not policy. Nothing is binding yet. The perplexity scores come from OpenAI's internal code and cannot be checked externally, so they are not a usable benchmark for model selection.

### Google adds a separate opt-out for AI training on Search activity — 30 Nov 2026 — [Google blog](https://blog.google/products-and-platforms/products/search/search-services-history-controls/) · [TechCrunch](https://techcrunch.com/2026/11/30/google-backtracks-on-controversial-ai-training-policy/)

**What happened:** Google is rolling out a standalone control so users can keep Search Services History (Search, Maps, Shopping) on while opting out of generative-AI model training on future activity. Until now the only way to avoid training was to turn history off entirely. The opt-out does not cover data already selected for training. Rollout is global but gradual over the coming months.

**Why it matters:** It reverses a June policy after criticism from consumer advocates and a law firm's investigation, and it separates "service personalisation" from "model training" as distinct purposes.

**Implications:** That separation of purposes is the same pattern data-protection teams should apply internally: consent for using data to run a service is not consent to train on it. Employees using Google Search for work are not covered retroactively.

---

## Infrastructure & data platforms

### AWS re:Invent day one: agents, Kiro, Quick and a batch of data-catalog changes — 30 Nov 2026 — [AWS re:Invent news hub](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates) · [AWS Quick](https://www.aboutamazon.com/news/aws/aws-quick-ai-for-work) · [Kiro Crew](https://www.aboutamazon.com/news/aws/kiro-crew-shared-ai-agent-enterprise) · [Project C2](https://www.aboutamazon.com/news/aws/aws-project-c2-finds-bugs-ai-models-miss)

**What happened:** The first day of re:Invent (Las Vegas, 30 Nov to 4 Dec) centred on agents. Key items, with availability as stated by AWS:
- **Kiro Crew:** team-shared coding agents with shared memory, skills, schedules, their own identity and an inference budget per crew. Kiro memory across IDE, CLI, web and mobile, and enterprise management (policy-as-code, OpenTelemetry telemetry) are generally available.
- **Project C2 (Code Confidence):** pairs LLMs with automated reasoning to find concurrency and distributed-systems bugs; AWS says it found 800+ bugs in 22 open-source projects. Limited customer access via sign-up.
- **AWS Quick:** AI-native Docs (preview from December), Sheets and Slides (preview January 2027) that people and agents edit together; an industry catalog of connectors and agents, including financial services connectors for FactSet, Morningstar, S&P Global and Thomson Reuters (preview now).
- **Data platform (listed on the hub, details pending):** Glue Data Catalog gains semantic context and search plus discovery of Snowflake Horizon and Databricks Unity Catalog assets; S3 Tables gets streaming ingestion (PutRows); Intelligent-Tiering becomes the default S3 storage class; S3 Files can be mounted by agents outside a VPC; the monthly fee for S3 Metadata live inventory tables is removed; Bedrock AgentCore adds simpler external tool integration (preview) and agent payments.

**Why it matters:** The catalog federation is the most important item for data architects: AWS is positioning Glue as a discovery layer across Snowflake and Databricks estates rather than competing only on storage. The Quick financial-data connectors put licensed market data directly next to agents.

**Implications:** Many items so far are headlines on a hub page without regions or pricing; wait for the service docs before planning. Agent identity and per-crew budgets in Kiro are a useful pattern for governing AI spend. Matt Garman's keynote (with Sam Altman) takes place later on 1 December, after this window.

### Amazon to sell Trainium systems outside AWS from late 2027 — reported 30 Nov 2026 — [Dataconomy](https://dataconomy.com/2026/11/30/amazon-plans-to-sell-trainium-ai-chips-externally-by-late/) · [24/7 Wall St.](https://247wallst.com/investing/2026/11/30/amazon-is-coming-for-nvidias-customers-with-its-own-trainium-ai-chips/)

**What happened:** Reports at the start of re:Invent say Amazon plans to sell complete Trainium systems to outside data centres, with first shipments in late 2027. Volumes depend on how much TSMC capacity Amazon can secure. No external customer, pricing or firm ship date has been named.

**Why it matters:** A credible second supplier of AI accelerators outside one cloud would change the economics of on-premises and sovereign AI, which matters to regulated firms that cannot put everything in a hyperscaler.

**Implications:** Unconfirmed in detail (no primary AWS announcement found in the window). Not relevant for 2026 to 2027 capacity planning; worth tracking for 2028 infrastructure decisions.

### Gemini 2.5 Pro and Flash are now rerouted to newer models — effective 1 Dec 2026 — [Data Studios](https://www.datastudios.org/post/gemini-api-reroutes-gemini-2-5-pro-2-5-flash-december-1-3-8-flash-3-5-flash-lite) · [CloudInsight](https://cloudinsight.cc/en/blog/gemini-2-5-pro-flash-migration)

**What happened:** As announced in Google's Gemini API notes earlier in November, calls to `gemini-2.5-pro` are now served by Gemini 3.8 Flash and `gemini-2.5-flash` by Gemini 3.5 Flash-Lite, billed at the new models' rates. Reported pricing for 3.8 Flash is lower in December and rises from 1 January 2027, when input becomes slightly more expensive than 2.5 Pro was.

**Why it matters:** Applications that never changed a line of code are now running on a different model, with different behaviour and a different cost curve.

**Implications:** Rerun evaluation sets for anything that called these model IDs, especially extraction and classification pipelines. Figures come from secondary write-ups; check Google's deprecations and pricing pages before relying on them.

---

## Business adoption

### Cursor becomes Grok Build under SpaceX/xAI — 30 Nov 2026 — [Grok Build on X](https://x.com/build/status/2127470300136964424) · [Engadget](https://www.engadget.com/2331630/cursor-has-been-officially-grok-ified/)

**What happened:** The Cursor desktop app has been renamed Grok Build and, according to the company, rewritten to run 3 to 10 times faster with less memory. The terminal tool now runs on Cursor's agent system and still supports Anthropic, Google and open models. Teams that tag @Cursor in Slack or GitHub must switch to @Build from 7 December. Existing subscribers keep their plans unless they opt into new Grok tiers, which reportedly ends included third-party model usage.

**Why it matters:** One of the most widely used enterprise coding tools is now part of a model vendor's product line.

**Implications:** Review vendor-risk assessments, data-processing terms and model-routing defaults for teams using Cursor; check integrations that rely on the @Cursor handle before 7 December.

### Bank of England puts hyperscaler AI-related exposure at just over $4 trillion — FSR published 26 Nov, widely covered in window — [Bank of England FSR, November 2026](https://www.bankofengland.co.uk/financial-stability-report/2026/november-2026)

**What happened (background, outside the window):** The November Financial Stability Report estimates hyperscalers' debt and off-balance-sheet commitments at slightly above $4 trillion and projects hyperscaler bond issuance above $305 billion in 2026, around 8% of global investment-grade issuance. It describes AI and data-centre financing as increasingly complex, circular and opaque, while judging the UK system resilient so far.

**Why it matters:** For banks and asset managers, AI infrastructure is now a concentration and credit risk, not only a technology choice.

**Implications:** Credit and market-risk teams should map direct and indirect exposure to AI data-centre financing, including private credit.

---

## Other notable updates

- **Nvidia's Jensen Huang** faces a closed-door House session on Tuesday and a public Senate Banking hearing on 3 December over alleged chip diversion to China ([CNBC](https://www.cnbc.com/2026/11/30/jensen-huang-congress-hearings-nvidia-china.html)). Allegations are unproven.
- **EU AI Act:** under the Digital Omnibus, new prohibitions on AI that generates non-consensual intimate imagery or child sexual abuse material, and the grace period for machine-readable marking of output from existing generative systems, are reported to apply from 2 December 2026 ([Valystrum analysis](https://valystrum.com/blog/eu-ai-act-2-december-2026-what-the-delay-did-not-move); check the [Commission's AI Act page](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)).
- **Rocket**, an Indian vibe-coding startup, says it will shut down on 31 December (reported in the [Kelly Abbott daily roundup](https://kellyabbott1.substack.com/p/ai-frontier-daily-2026-11-30); not independently verified).
- **China Telecom Xing models:** a roundup reports a new "Xing4.1 Preview" open-weight model trained on Huawei Ascend chips; only the earlier Xing4.0 release could be verified ([Hugging Face](https://huggingface.co/21g/Xing4.0-29B-A4B)). Treat as unconfirmed.

---

## Overall take

1. **Anthropic's delay and legislative ask** is the most consequential item: a frontier lab has slowed its own training run and put specific numbers (60 to 90 days) on a proposed legal speed limit.
2. **OpenAI's same-day proposal** confirms that capability pacing is now a mainstream industry position, though the two approaches differ on who enforces it.
3. **AWS's catalog federation and agent governance features** show where the practical enterprise work is moving: discovery across Snowflake and Databricks estates, and agents with their own identity and budgets.

The trend: at the frontier, the debate has shifted from "how fast" to "who gets to slow it down", while at the enterprise layer vendors are competing on governance and integration rather than raw model capability. Silent model reroutes like Gemini's are a reminder that version control of models is now an operational responsibility.

---

## Daily learning skill: pin model versions and treat a reroute as a release

**The concept:** Most AI APIs let you call a model by an alias (for example "latest" or a family name) or by a fixed version ID. When a provider retires a model, it may reroute old IDs to a newer model, as happened with Gemini 2.5 Pro today. The code keeps working, but the model answering has changed, and so have its accuracy, tone, output format and cost. A reroute is therefore a production release you did not schedule.

**Example:** A bank's pipeline extracts counterparty names, amounts and dates from trade confirmations using an LLM. After a silent reroute, the new model starts writing amounts as "1.2m" instead of "1200000". The schema check catches some rows, but a reconciliation report built on the field is off for a day before anyone notices.

**The practice:**
- Keep a register of every AI feature and the exact model ID it calls, with the provider's published retirement date.
- Pin specific versions in configuration, not in code, so a change is a reviewed config update.
- Before each retirement date, run your golden test set on the replacement model and compare quality and cost per task.
- Log the model name the provider actually returns in each response, and alert when it differs from the one requested.

**2 to 5 minute exercise:** Pick one AI feature your team runs. Write down (1) the model ID it calls, (2) whether that ID is an alias or a pinned version, (3) the provider's retirement date for it, and (4) whether your logs record the model that actually answered. If any of the four is unknown, that is your first fix.
