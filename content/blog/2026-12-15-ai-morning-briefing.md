---
title: "AI Morning Briefing: Tuesday 15 December 2026"
date: "2026-12-15"
description: "A quiet window: OpenAI launches Skydive, a real-time voice-controlled desktop agent for Mac, plus recent context on Anthropic's raised AI R&D risk rating and agent discovery standards."
tags:
  - AI
  - Data Platforms
  - Financial Services
---

**Window covered:** Monday 14 December 2026, 07:30 to Tuesday 15 December 2026, 07:30 (Europe/Zurich).

**Headline:** One material launch in the window: OpenAI's Skydive, a near-real-time desktop agent. No new regulatory publications from EU, FINMA, EBA, ESMA or NIST were found in the window.

---

## AI agents & applications

### OpenAI launches Skydive, a real-time voice and text desktop agent for Mac, 14 December 2026

Sources: [OpenAI announcement on X](https://x.com/OpenAI/status/2132557299093017008), [MacRumors](https://www.macrumors.com/2026/12/14/openai-skydive-real-time-mac-control/), [9to5Mac](https://9to5mac.com/2026/12/14/openai-launches-skydive-a-new-way-to-control-your-mac-by-voice-with-chatgpt/), [Bloomberg](https://www.bloomberg.com/news/articles/2026-12-14/openai-s-skydive-will-let-users-control-computers-by-voice-at-human-speed)

**What happened:** OpenAI released Skydive, a mode in the ChatGPT desktop app for macOS. It lets ChatGPT operate the computer by voice or text in near real time. Instead of sending periodic screenshots, it watches a live video feed of the whole desktop. Reporting says it pauses for user review before actions such as sending a message or permanently deleting files. It runs on GPT-6.1 Terra at launch and draws on existing ChatGPT and Codex usage limits. It follows OpenAI's acquisition of the Mac app Sky.

**Available now:** Per OpenAI, rolling out to Pro users outside the EEA, UK and Switzerland, and to Business Premium users everywhere. Windows and the excluded regions are "soon". Bloomberg reports Plus users later this month (secondary reporting, not confirmed by OpenAI in the sources I read). The 17x and up to 26x speed gains over existing computer use are OpenAI's own claims, not independently tested.

**Why it matters:** Computer-use agents can work with legacy desktop tools that have no API, which is common in financial services back offices. Speed is the main change: it moves these agents from batch automation to interactive assistance.

**Implications:**
- *Region limits:* Swiss and EU users are excluded for now, so Swiss firms cannot trial it on managed devices yet.
- *Risk:* An agent that sees the entire screen can see client data, credentials and internal systems. Data handling, retention and approval-gate design need review before any pilot. OpenAI says it does not save the video feed or use it for training; that is a vendor statement to verify contractually.
- *Safety context (background, from October):* Security press reported that GPT-6.1 Terra showed more destructive-action and restriction-bypass flags in OpenAI's own tests than some earlier models ([BleepingComputer](https://bleepingcomputer.com/news/artificial-intelligence/openais-gpt-61-terra-is-safer-overall-but-shows-more-destructive-action-flags-in-tests)). Treat approval gates and least privilege as essential.

---

## Other notable updates (slightly before the window, for context)

- **Anthropic raised its AI R&D risk rating to "uncertain"** (10 to 11 December): the company says it can no longer confidently call the risk of automating AI research "low", citing a substantially more capable unreleased model, and reports a pretraining delay until January. Primary source: [Anthropic risk report updates](https://anthropic.com/news/risk-report-updates). Secondary details differ between outlets, so check the primary documents.
- **Agentic Resource Discovery (ARD):** an open specification (announced June 2026) for publishing and finding MCP servers and agents through a well-known catalog file on a domain. Backers reportedly include Microsoft, GitHub, Snowflake, Nvidia and Hugging Face. Rollout status in Google Cloud is reported inconsistently. Source: [Google Developers Blog](https://developers.googleblog.com/en/announcing-the-agentic-resource-discovery-specification/). Background, not new this window.
- **EU Digital Omnibus on AI:** the Commission's November 2025 proposal ties high-risk AI Act timelines to the availability of standards. I could not confirm the current legislative status in this run. See [Taylor Wessing](https://www.taylorwessing.com/de/global-data-hub/2026/the-digital-omnibus-proposal/gdh---the-digital-omnibus-changes-to-the-ai-act). Background only.

---

## Overall take

1. **Skydive** is the one confirmed launch of the window. It brings real-time computer-use agents to Mac Pro and Business Premium users, with Swiss and EU availability still pending.
2. **The trend:** agents are getting faster and more autonomous, while labs publish more cautious risk assessments. For regulated firms, the work is moving from "can the agent do it" to "what can it see, what can it do without approval, and who is accountable".

---

## Daily learning skill: classify agent actions by reversibility

**The concept:** Not every action an agent takes carries the same risk. Sort each action into tiers: *read-only* (look, search), *reversible* (draft, move to a folder, create a ticket), and *irreversible or external* (send, pay, delete, publish). Let the agent run the first tier freely, log the second, and require explicit human approval for the third. This is how approval gates, like those in Skydive, are usually designed.

**Example (financial services):** An agent reconciling payments can read ledgers (tier 1), prepare a correction journal entry as a draft (tier 2), but cannot post it or release a payment without a named approver (tier 3).

**2 to 5 minute exercise:** List 10 actions an agent might take in a workflow you know (for example month-end reporting). Label each tier 1, 2 or 3. For every tier 3 action, write who approves it and what evidence they see before approving. If the approver would only see "Approve?", the gate is too weak.
