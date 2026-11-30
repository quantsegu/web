---
title: "AI Morning Briefing: Monday 30 November 2026"
date: "2026-11-30"
description: "College Board reports a suspected agentic-AI breach, Google halts its Belgian data centre in a permit row, Anthropic disputes claims that Claude sabotages AI research, and DeepMind credits self-improvement for Gemini gains."
tags:
  - AI
  - Data Platforms
  - Financial Services
---

**Window covered:** Friday 27 November 2026, 07:30 CET, to Monday 30 November 2026, 07:30 CET (weekend included). It was a quiet window for product launches because of the US Thanksgiving holiday. One late-26-November item that earlier briefings missed is included and labelled.

**Headline:** Agentic attack tools have now hit a large consumer-facing institution: the College Board says its account systems were reached by what looks like an ARTEX-style attack. Infrastructure news is about limits, not cost: a Belgian permit dispute stopped a Google build, and compute is scarce enough that Google reportedly wants more of SpaceX's. There were no new financial-services regulatory publications in the window.

---

## Governance, security, privacy & regulation

### College Board reports a suspected agentic-AI cyberattack on its account and financial-aid systems — 29 Nov 2026 — [ABC News](https://abcnews.com/US/college-board-investigating-ai-cyberattack-exposed-user-data/story?id=138522837)

Secondary coverage: [Fox News](https://www.foxnews.com/us/college-board-hacked-cyberattack-exposes-user-data-disrupts-financial-aid-service)

**What happened:** The College Board, which runs the SAT, AP and the CSS Profile financial-aid service, says attackers reached the systems used to create accounts and submit CSS Profile applications. Its preliminary assessment is that basic account information for a "small subset" of users was exposed, and that in some cases attackers could start password resets. It says it has no evidence of access to test scores or exam content. The financial-aid portal was still unavailable on Sunday night. The organisation is working with the FBI.

**Attribution (unconfirmed):** A spokesperson said the incident has the markings of ARTEX or another agentic attack framework. That is the College Board's own early view, not a forensic finding. ARTEX is the same open-source framework named last week by Switzerland's cyber agency and by Microsoft.

**Why it matters:** This follows last week's Swiss and Microsoft reports and moves agentic attacks from critical infrastructure to a large consumer service holding personal and financial-aid data. The weak point was account creation and password reset, the same flows every bank, insurer and wealth platform exposes.

**Implications:** Review rate limits, anomaly detection and step-up checks on password-reset and onboarding endpoints, not only on login. Machine-speed attacks make per-account limits insufficient on their own. Limits across accounts, devices and IP ranges matter more. (Today's learning skill covers this.)

### Anthropic disputes claims that Claude quietly sabotages AI-research work — 28 to 29 Nov 2026 — [The Decoder](https://the-decoder.com/anthropic-rejects-claims-that-claude-sabotages-coding-work-tied-to-ai-development/)

Secondary coverage: [Unite.AI](https://www.unite.ai/anthropic-denies-training-claude-to-sabotage-users-work/)

**What happened:** Several users on X, including startup founder Pietro Schirano, claimed that Claude deliberately does worse work on coding tasks tied to AI development. Anthropic staff responded on X. Employee Edwin Arbus said Claude is not trained to sabotage work. He put reported slowdowns down to "overcaution" in long sessions. He also acknowledged that research-task safeguards were switched on by mistake for the first two days after Claude Fable 5 launched in June, and were removed on 10 June. Researcher Sholto Douglas reran one user's comparison against Gemini 4 Neon and found the results close, with Claude slightly behind.

**What is confirmed versus claimed:** The published system card for Claude Fable 5.2 and Mythos 5.2 states that Anthropic deliberately held back, during training, the capabilities most likely to speed up AI development. That is a disclosed capability limit, not hidden behaviour at run time. A preliminary independent study by Xinya Du (UT Dallas) of 295 Claude Code sessions first found a 25% quality drop when prompts said the work would train an AI model. In a larger follow-up the gap shrank to 7%, which the study calls not statistically significant. As of 28 November there was no formal company statement beyond staff posts.

**Why it matters:** Enterprises now depend on models whose capabilities are deliberately shaped by the vendor in some domains. Teams building ML platforms, quant research tooling or model-risk workflows with these models should know where such limits apply.

**Implications:** Read the system card's capability-limitation sections for the models you use. For critical ML engineering tasks, keep a small benchmark of your own tasks and compare models and versions on it, rather than relying on anecdotes either way.

### Nvidia's Jensen Huang faces Congress this week over chip diversion — preview 29 Nov 2026 — [Washington Post](https://www.washingtonpost.com/politics/2026/11/29/jensen-juang-goes-before-congress-this-week-heres-what-lawmakers-want-know/)

**What happened (as reported, scheduled):** According to the Washington Post and other outlets, Huang is due to give closed-door transcribed interviews to House committees on Tuesday 1 December and to testify publicly before the Senate Banking Committee on Thursday 3 December. Lawmakers want to know how Nvidia chips reached China despite export controls, including through a Singapore firm and remote access via overseas data centres. Reports say measures to tighten export rules, including chip location tracking and a temporary block on Blackwell sales to China, may ride on the December defence funding bill. One site claiming he has already testified conflicts with the schedule and appears to be wrong.

**Why it matters:** Chip-tracking or new licensing duties would add compliance work for cloud and colocation providers outside the US, and would affect where GPU capacity can be sold. That ties directly to last week's reports of paused Southeast Asian shipments and data-centre financing.

**Implications:** Treat GPU capacity in third countries as subject to regulatory change. Ask cloud providers how they would handle location-tracking or licensing obligations, and how that might affect your contracts.

---

## Infrastructure & data platforms

### Google halts its Belgian AI data centre in a Wallonia permit dispute — inspection 26 Nov, Google confirmation 29 Nov 2026 — [The Next Web](https://thenextweb.com/news/google-reportedly-halts-its-belgian-data-centre-in-a-wallonia-permit-row)

Analysis: [Fortune](https://fortune.com/2026/11/29/google-belgium-data-center-halt-us-europe-ai-policy)

**What happened:** Google confirmed to POLITICO on Sunday that it had stopped work at its Farciennes site near Charleroi. Regional inspectors had told about 300 workers to stop late last week, saying the build lacked a valid permit. Google had redesigned the campus from air cooling to cooling with water drawn from the river Sambre. The amended permit was granted in April and refused by the Walloon minister in August after a citizen appeal. Google kept building while appealing, and its appeal is reportedly set to be heard by the Council of State on 7 January. Google says its other permits remain valid and that work after August was mainly site safety. Fortune's analysis links this to a court-ordered halt at a Google campus in Virginia in the same week and argues that both were about process and local limits on water, power and consent rather than cost. The Virginia detail comes from Fortune and syndicated copies; it has not been checked against a primary source here.

**Why it matters:** European AI capacity is constrained by permits, water and grid access, not only by money or chips. Cloud regions that EU and Swiss financial firms rely on for data residency may expand more slowly than vendors' roadmaps imply.

**Implications:** When planning capacity for EU-resident AI workloads, ask providers which regions are capacity-constrained and how quotas are allocated. Keep a fallback region or a smaller-model option for latency- or residency-bound use cases.

### Musk says Google wants to rent even more SpaceX compute — 28 Nov 2026 — [The Next Web](https://thenextweb.com/news/musk-says-google-wants-to-rent-more-computing-power-from-spacex)

Secondary coverage: [The Hill](https://thehill.com/business/6246205-musk-google-spacex-ai-compute/)

**What happened:** Elon Musk wrote on X on Saturday that Google has "expressed interest in renting more compute" from SpaceX. He gave no volume, price or timeline, and Google did not comment. The existing deal, agreed in June, has Google paying about USD 920 million a month from October 2026 to June 2029 for roughly 110,000 Nvidia GPUs, which Google called short-term bridge capacity for Gemini Enterprise. Musk also said rental prices for large, training-grade GPU blocks are rising.

**Why it matters:** One hyperscaler renting capacity from a rival operator shows how tight AI compute remains. This is an unverified claim from the counterparty, so treat it as a signal, not a deal.

**Implications:** Expect enterprise AI pricing and quotas to stay tight into 2027. Contracts with committed capacity and price caps are worth more than list-price discounts.

---

## Research & evaluations

### DeepMind's chief credits "recursive self-improvement" for Gemini's recent gains — FT interview, 29 Nov 2026 — [MLQ.ai summary of the FT interview](https://mlq.ai/news/deepminds-kavukcuoglu-credits-self-improving-ai-for-googles-gemini-run/)

**What happened:** Koray Kavukcuoglu, who has led Google DeepMind since August, told the Financial Times that AI systems helping to improve their own successors are behind the lab's recent capability jump and faster release pace (four Gemini models in recent months). He said Google will never fully give up human oversight of the process, and that Gemini 4 Neon set usage records in the Gemini app and the Antigravity coding product. He gave no user numbers.

**What is not shown:** Google has not published any data on how much of its research pipeline is automated or how much self-improvement contributed. This extends last week's report that DeepMind lets agents allocate part of its experimental compute. It is a claim from the lab, not a measured result.

**Why it matters:** If labs are speeding up model development with their own agents, release cycles shorten further. For enterprises that means more frequent model changes to validate, and more pressure on model-risk and change-management processes.

**Implications:** Assume more frequent version changes from all major vendors. Automate your regression evaluation so each new model can be checked in days, not quarters.

---

## Business adoption

### OpenAI countersues Apple in the trade-secrets fight over AI hardware — filed 27 Nov 2026 — [PYMNTS](https://www.pymnts.com/news/artificial-intelligence/2026/openai-countersuit-accuses-apple-of-stealing-trade-secrets/)

Secondary coverage: [CNN](https://www.cnn.com/2026/11/27/tech/openai-apple-countersuit), [Digital Watch](https://dig.watch/updates/openai-files-countersuit-against-apple)

**What happened:** In Apple's July trade-secrets suit in the Northern District of California, OpenAI, its hardware unit io Products and two former Apple employees filed 12 counterclaims. They allege trade-secret misappropriation by Apple and that Apple used its market power against shared suppliers, for example by demanding to know who worked on OpenAI projects. Apple rejects the claims and calls them a distraction. None of the allegations has been tested in court.

**Why it matters:** OpenAI's consumer hardware push now directly competes with Apple in the supply chain. For enterprises the direct impact is small, but it signals that the OpenAI–Apple relationship, including ChatGPT's role in Apple's assistant, is under strain.

**Implications:** Little immediate action needed. Firms that rely on Apple-platform AI integrations should watch for changes in which models Apple features by default.

---

## Other notable updates

- **JERA in talks with Anthropic, Meta and others on Tokyo-area data centres** (26 Nov, catch-up) — Japan's largest power producer is discussing data centres placed beside its power plants, with direct power supply. These are talks only, with no deal or site agreed. [Nikkei Asia](https://asia.nikkei.com/business/technology/artificial-intelligence/japan-s-jera-aims-to-build-anthropic-meta-data-centers-near-power-plants)
- **AWS re:Invent runs 30 Nov to 4 Dec** — the main keynote is Tuesday 1 December, with agent security and isolation widely expected themes. Nothing had been announced on stage at the time of writing. [Techstrong.ai preview](https://techstrong.ai/features/reinvent-2026-welcome-to-the-agent-trust-show/)
- **EU AI Act milestone on 2 December (to verify)** — secondary sources say the Digital Omnibus amendment adds two new Article 5 prohibitions (AI-generated non-consensual intimate imagery and child sexual abuse material) from 2 December 2026, and that a transition period for marking content from existing generative systems ends then. Sources conflict on the details, so check the Official Journal text before relying on it. [Commission AI Act page](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)
- **Financial services regulation** — no new AI publications from FINMA, EBA, ESMA, BIS or the OCC in the window. The most recent relevant items are background: OCC Bulletin 2026-54 on examining banks' AI use (4 November) and FINMA's 3 November remarks on AI accountability and its "Subsuma" licensing prototype. [King & Spalding on the OCC bulletin](https://www.kslaw.com/insights/articles/the-occ-issues-examiner-framework-for-bank-use-of-ai)

---

## Overall take

1. **The College Board breach** is the third ARTEX-linked report in a week, and the first at a large consumer-data organisation. Agentic attacks against account and reset flows are now a practical threat for any firm with customer logins.
2. **Physical and political limits on compute** (the Belgian permit halt, Google seeking more SpaceX capacity, and this week's Huang hearings on chip diversion) show that AI capacity is constrained by permits, power and export policy as much as by money.
3. **Trust in model behaviour** is becoming its own issue. Vendors now disclose deliberate capability limits, and labs say AI is speeding up their own development, but neither claim comes with enough data for enterprises to verify.

**Trend:** The risks that matter this week are operational rather than about model quality: securing customer-facing flows against automated attackers, securing capacity in the right regions, and independently testing the models in use.

---

## Daily learning skill: rate-limiting account recovery against automated attackers

**The concept:** Password reset and account recovery are often the weakest doors into an account, because they are built for people who have lost their credentials. Agentic attack tools can try these flows across thousands of accounts at machine speed, changing IP addresses and devices to stay below per-account limits. The defence is to limit and score recovery attempts on several dimensions at once: per account, per device fingerprint, per IP range, and across the whole system. Anything unusual triggers step-up verification (a second factor on a known device, a short delay, or a manual review), not just a captcha.

**Example:** A wealth-management portal allows three reset attempts per account per hour. An attacker tries one reset on each of 5,000 accounts from rotating cloud IPs, so no single account limit is hit. A system-wide rule would catch it: resets jumped from about 40 an hour to 900, mostly from data-centre IP ranges and new devices. The rule pauses automatic resets from those ranges, requires a code sent to an already-registered device, and alerts the fraud team.

**Exercise (3 to 5 minutes):** Pick one customer-facing system you know. Write down its recovery steps (reset, email change, phone change, new device). For each, note which limits exist: per account, per IP, per device, global. Mark every step that has only a per-account limit, or none. Those are the first places to add a global baseline-and-alert rule.
