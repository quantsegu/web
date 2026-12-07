---
title: "AI Morning Briefing: Monday 7 December 2026"
date: "2026-12-07"
description: "Anthropic and OpenAI say unreleased models found cryptography weaknesses; Edge and Windows set P-256 CA cutoffs; Gemini API caching lasts up to 12 hours; Anthropic argues against pretraining loss as a pacing metric."
tags:
  - AI
  - Data Platforms
  - Financial Services
---

**Window covered:** Friday 4 December 2026, 07:30 to Monday 7 December 2026, 07:30 (Europe/Zurich), so the weekend is included.

**Headline of the day:** Two leading AI labs say their unreleased models found weaknesses in internet cryptography, and the browser and OS vendors are already moving on certificate rules. Few technical details are public, so treat the threat picture as unconfirmed.

A note on sourcing: several items below were confirmed through a primary or near-primary page, others only through secondary coverage. Each item says which.

## Governance, security, privacy & regulation

### Anthropic and OpenAI: unreleased models found cryptography weaknesses, "no immediate threat" — 5 December — [Anthropic news index](https://www.anthropic.com/news) · [CyberScoop](https://cyberscoop.com/anthropic-openai-cryptography-weaknesses-post-quantum-migration/)

**What happened:** In a joint statement published Saturday 5 December, Anthropic and OpenAI said researchers at each company independently found weaknesses in some internet cryptography while testing models that have not been released. They say the weaknesses are in the underlying mathematics, do not affect NIST's post-quantum standards, and are not an immediate threat to the public. They reported the findings to the US government. The statement links to the NSA's 2 December call for an immediate move to post-quantum cryptography. Both companies say they restricted access to the findings, tightened security around their most capable models, and will not publish methods. They are bringing their own post-quantum migrations forward to the first half of 2027. Anthropic had earlier published a paper on theoretical weaknesses in two post-quantum algorithms; the second finding is unpublished.

**Confirmed vs unconfirmed:** Confirmed: the statement exists and says the above. Unconfirmed: which systems the unpublished finding affects, and whether it weakens assumptions or breaks anything in practice. One secondary summary claimed RSA and elliptic-curve cryptography are involved; other coverage says the statement names nothing, so treat that as unverified. Online claims of imminent collapse of banking encryption have no evidence behind them in the coverage reviewed.

**Why it matters:** For financial services, long-lived confidential data (client records, contracts, archived messages) is exposed to "harvest now, decrypt later" if the underlying maths is weaker than assumed. For data platforms, this is a concrete reason to know where encryption keys, certificate chains and TLS settings are used.

**Implications:** Start (or refresh) a cryptographic inventory; prioritise data with a long confidentiality life; ask vendors for their post-quantum migration dates. Expect regulators to ask about crypto agility.

### Edge and Windows will distrust P-256 certificate authorities in early 2027 — 4 December — [Microsoft Edge blog](https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge/) (as summarised by [AI-TLDR](https://ai-tldr.dev/releases/microsoft-edge-windows-p256-ca-distrust/))

**What happened:** Microsoft announced that Windows will remove trust in P-256 root certificates from 23 February 2027, and Edge will stop trusting chains that include a P-256 CA (roots or intermediates, not the site's own key) from 15 March 2027, with a full-page warning. Chrome announced the same 15 March 2027 date a day earlier (3 December, background). Chrome's root programme counted about 330 subordinate CAs and 3 roots using P-256, roughly a quarter of unexpired TLS certificates it trusts. Firefox has set no date. I read the Edge details through a secondary summary and did not open the Microsoft page itself.

**Why it matters:** Internal PKI, API gateways, partner connections and WebView2-based applications that rely on P-256 CA chains could show warnings or fail. Data platforms with private CAs for internal endpoints are exposed.

**Implications:** Check the key type of every CA certificate in your chains, plan replacement certificates, and enable hybrid post-quantum key agreement (X25519MLKEM768) on TLS servers where supported. The announcements cite an NSA advisory and an unspecified cryptanalysis advance; no vendor has said what that advance is.

## Generative AI & foundation models/LLMs

### Anthropic argues pretraining loss is a poor sole measure of frontier pace — 4 December — [Anthropic research](https://anthropic.com/research/measuring-capabilities-pacing-frontier)

**What happened:** Anthropic published a reply to OpenAI's proposal to use pretraining loss to set shared limits on frontier progress. The argument, as reported by secondary sources (the primary page was only partly visible to me): loss gives a lower bound on capability but not an upper bound; capping it could push labs toward reinforcement learning for capability gains; and models with nearly identical loss can differ in capability on Anthropic's internal index. It proposes a bundle of measures instead, including post-training capability, monitor-evasion tests and embedded independent evaluators. It also says most Claude models released in 2026 used under 10^26 training FLOPs, which matters for compute-threshold regulation.

**Background (earlier, not in window):** Around 30 November, Anthropic's CEO announced a delay of at least six weeks to pretraining of its next frontier model, to focus on weight security and alignment, per multiple outlets.

**Why it matters:** Regulatory thresholds based on training compute (as in the EU AI Act's systemic-risk presumption) may lose relevance if labs and policymakers shift to capability-based measures. For enterprise buyers, it signals slower frontier cadence and a more security-focused posture at the top labs.

**Implications:** Don't plan roadmaps around an assumed model release date; keep model choice swappable.

### Qwen4-35B-A3B open-weight model appears — 4 December — [llm-stats](https://llm-stats.com/models/qwen4-35b-a3b)

**What happened:** Alibaba's Qwen team released Qwen4-35B-A3B, an open-weight mixture-of-experts model (about 35B total, 3B active parameters), with community quantised builds and inference engine support appearing within a day. Details come from aggregator pages; I have not verified benchmarks or licence terms against Qwen's own release notes.

**Why it matters:** Small active-parameter models that fit on one workstation GPU keep lowering the cost of private, in-house deployment, relevant where data cannot leave a controlled environment.

**Implications:** Worth a bake-off against your current small-model baseline on your own tasks, with licence review first.

## Infrastructure & data platforms

### Gemini API: implicit cache prefixes can now persist up to 12 hours — 4 December — [Gemini API changelog](https://ai.google.dev/gemini-api/docs/changelog) (via [AI-TLDR](https://ai-tldr.dev/releases/google-gemini-api-durable-implicit-caching/))

**What happened:** For Gemini 4 models, implicit cache prefixes evicted from memory are moved to encrypted SSD storage and can live up to 12 hours. Google says there is no extra storage fee; no code change is needed. Projects with an approved zero-data-retention exception stay on in-memory caching. Cache read pricing was not covered in the summary I read.

**Why it matters:** Analytics assistants and agents that reuse a long, fixed prefix (schema descriptions, policy text, instructions) get higher cache hit rates across paused or long-running sessions, which lowers cost and latency.

**Implications:** Put stable content (schemas, governance rules) first and variable content last in prompts. Check the ZDR implications if you operate under strict retention rules.

### Claude Inference hooks add file checks for claude.ai uploads (beta) — 4 December — [Anthropic docs](https://platform.claude.com/docs/en/manage-claude/inference-hooks-file-checks)

**What happened:** For Claude Enterprise, file details can be sent to an organisation's own AI security server before an upload is stored or reaches Claude; the server can deny it. Admins set the timeout and whether to send full file content. Anthropic says this is not a hard boundary: Claude Code, Cowork, the Files API and Claude in Chrome are not covered. Status: beta.

**Why it matters:** A practical data-loss-prevention control point for regulated firms letting staff use Claude, though partial.

**Implications:** Treat it as one layer; map which Claude entry points remain uncovered and control them separately.

## Other notable updates

- **Cursor Multiplayer Agents** (6 December): a collaboration feature for coding agents; details via [AI-TLDR](https://ai-tldr.dev/releases/cursor-multiplayer-agents/), not verified against Cursor's own notes.
- **Claude Code 2.1.337** (4 December): install plugins from a git address, background skills — [AI-TLDR](https://ai-tldr.dev/releases/anthropic-claude-code-2-1-337/).
- **Codex CLI 0.174.0** (4 December): start cloud chats from the terminal with `codex --cloud` — [AI-TLDR](https://ai-tldr.dev/releases/openai-codex-cli-0-174/).
- **Andon Labs "Make Me a Million-Bench"** (4 December): a benchmark where AI systems run real businesses — [AI-TLDR](https://ai-tldr.dev/releases/andonlabs-make-me-a-million-bench/). Headline only; not verified.
- **OpenAI maths claims** (4 December): OpenAI says it disproved the smooth 4D Poincaré conjecture — [AI-TLDR](https://ai-tldr.dev/releases/openai-math-exotic-four-spheres/). This is a company claim I have not seen independently checked; treat as unverified. A separate online rumour about OpenAI and complexity classes was denied by OpenAI according to a video title only.
- **Jailbreak report** (4 December): IEEE Spectrum reportedly found Claude still vulnerable to older jailbreak techniques — [AI-TLDR](https://ai-tldr.dev/releases/ieee-spectrum-claude-old-jailbreaks/). Headline only; Anthropic's response not seen.
- **Background from re:Invent week (before the window):** AWS previewed Aurora PostgreSQL database branching, Claude on-premises via AWS AI Factories, and Claude Managed Agents for Bedrock (preview), per [iTWire, 3 December](https://itwire.com/business-it-news/data/aws-re-invent-2026-day-3-claude-goes-on-premises-aurora-learns-to-branch-and-swami-sivasubramanian-says-agents-are-built-on-data).

---

## Overall take

1. **The cryptography statement** is the most consequential item, mainly because of what is not disclosed. Whatever the unpublished finding is, the practical response is the same: inventory cryptography, shorten migration timelines.
2. **Edge and Windows P-256 cutoffs** turn that abstract risk into dated work for anyone running internal PKI: 23 February and 15 March 2027.
3. **Cost and control for AI workloads** improve quietly: longer cache lifetimes in Gemini and file-upload checks in Claude.

**Main trend:** AI capability is now directly shaping security policy. Labs are restricting findings, tightening model security and slowing frontier training, while infrastructure vendors set deadlines.

---

## Daily learning skill: build a cryptographic inventory (a "CBOM")

**The concept:** A cryptographic bill of materials (CBOM) is a simple list of where your systems use cryptography: which algorithm, key size, certificate authority, library, owner and expiry. You cannot migrate to post-quantum algorithms, or react to a vendor's deadline, if you do not know what you use. "Crypto agility" means being able to change an algorithm without redesigning the system; the inventory is the first step.

**Example (data platform / financial services):** A bank's analytics platform has TLS on its warehouse endpoints, encrypted storage with customer-managed keys, signed API tokens, a private CA for internal services, and partner file transfers over SFTP. Each row in the inventory records: system, algorithm and key type (for example ECDSA P-256 or RSA 2048), who issued the certificate, expiry date, and how long the protected data must stay confidential.

**2–5 minute exercise:** Pick one system you know. Run `openssl s_client -connect host:443 -showcerts` against a test endpoint (or inspect its certificate in the browser). For each certificate in the chain, write down the key type and the issuer. Mark any using ECDSA P-256 CAs, and add a "data confidentiality lifetime" column in years. Anything with a long lifetime and a short-lived protection is your first migration candidate.
