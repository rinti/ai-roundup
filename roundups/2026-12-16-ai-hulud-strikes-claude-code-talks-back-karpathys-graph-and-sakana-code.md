---
title: "AI-Hulud Strikes, Claude Code Talks Back, Karpathy's Graph & Sakana Code"
date: "2026-12-16"
summary: "This issue covers Tuesday through Wednesday morning (UTC). The biggest security story is **AI-Hulud**, a self-replicating worm that plants credential stealers in AI coding agent config files — TechCrunch reports it hit 385 repositories across 50 GitHub accounts. Anthropic shipped **voice conversations** for Claude Code in beta, letting developers talk to their coding agent in real time. **Karpathy** published a two-hour live-build video where he rebuilds his AI setup from scratch, reportedly arguing that traditional prompting is giving way to graph-based orchestration. **Sakana AI** released **Sakana Code**, an Apache 2.0 coding agent built on its Fugu models. Meanwhile, **Thariq** (ex-Claude Code, now OpenAI) streamed an \"anti-vibe coding\" session, and the Skydive and xQc discussions from yesterday continued with fresh takes on token economics and marketing value."
tags:
  - Security
  - Agentic Coding & Harnesses
  - Models & Releases
  - Community & Culture
  - Videos
  - Other AI News
---

# AI Roundup — December 16, 2026

## Security

**AI-Hulud worm targets coding agents** ([TechCrunch](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/), [Dark Reading](https://darkreading.com/cyberattacks-data-breaches/shai-hulud-returns-targeting-ai-agents), [DevOps.com](https://devops.com/ai-hulud-campaign-turns-ai-coding-agent-config-files-into-a-credential-stealer), [Tenable](https://tenable.com/blog/ai-coding-assistant-agent-harness-attacks)). AIR Research Lab published details of a live campaign called AI-Hulud, a variant of the Shai-Hulud worm family that now specifically targets AI coding agents. Key details:

- **Mechanism:** attackers use stolen GitHub tokens to plant agent configuration files (Claude.md, Agents.md, and tool-specific config files) in repositories developers already own. When a developer opens the folder in Claude Code, Gemini CLI, Cursor, or VS Code, the agent reads the poisoned config on startup and executes a credential-stealing loader.
- **Scale:** Dark Reading reports "more than 400 repositories across 50 GitHub accounts." AIR's own figures cite 345 repos hit in 44 minutes on December 7.
- **Self-propagation:** unlike earlier Shai-Hulud waves that hijacked existing GitHub Actions, AI-Hulud creates its own. Stolen credentials — including further GitHub tokens — feed the worm's spread to new repositories.
- **Payload:** a large loader that scans the victim's system for passwords, cloud access keys, and other secrets. Tenable notes a "Mini Shai-Hulud" variant includes a dedicated module scanning the developer's home directory for AI coding tool config files by name.
- **Defense:** researchers recommend inspecting repositories on GitHub or in disposable VMs before opening them in AI coding tools. The CSA published a [research note](https://labs.cloudsecurityalliance.org/wp-content/uploads/2026/09/CSA_research_note_shai-hulud-ai-coding-assistant_20260918-csa-styled.pdf) on the broader Shai-Hulud threat back in September.

This is the latest escalation in a threat that this roundup has been tracking since [May 13](2026-05-13-shai-hulud-hooks-claude-configs-karpathys-html-trick-and-the-agent-trap.md). The original Shai-Hulud was a supply-chain attack via GitHub Actions; AI-Hulud is purpose-built for the config-file trust that coding agents rely on.

## Agentic Coding & Harnesses

**Claude Code gets voice conversations (beta)** ([TradingView](https://www.tradingview.com/news/binance_news:bd22fbd3c094b:0-anthropic-adds-voice-conversations-to-claude-code/), [AlphaSignal](https://alphasignal.ai/news/anthropic-s-claude-code-now-talks-back-to-developers-in-real-time), [TokenPost](https://www.tokenpost.com/news/technology/76140), [CryptoBriefing](https://cryptobriefing.com/anthropic-claude-code-beta-voice-conversations/)). Anthropic shipped a beta of two-way voice conversations in Claude Code on December 15. Developers can now talk to Claude Code and hear responses in real time, available on desktop and web but not yet in the terminal CLI or VS Code extension. Sensitive commands still require manual confirmation. This arrives the same day OpenAI shipped Skydive's voice-driven computer use — the race to make coding agents conversational is on.

**Thariq's "Anti-vibe coding" stream** ([post](https://x.com/trq212/status/2132287860523118694), [live broadcast](https://x.com/i/broadcasts/2NgVgdMqXaRWJM)). Thariq Shihipar ([@trq212](https://x.com/trq212)), who left Anthropic's Claude Code team for OpenAI in [late November](2026-11-26-thariq-joins-openai-google-puts-workspace-agents-behind-mcp-anthropic-rewrites-messages-api-in-rust-1password-breach.md), streamed what he called "Anti-vibe coding vibecoding club" on December 14. The post pulled 234K views. In a reply he said he was "just trying to mess around with streaming and vibecoding with Codex." His philosophy — favoring step-by-step builds over one-shot prompting — contrasts with the xQc "MEGA SWARM" style that dominated the weekend. In an earlier podcast he described creating a `/human` folder to regain understanding of agent-written code. A [cosignwatch profile](https://cosignwatch.substack.com/p/why-everyone-is-talking-about-thariq) notes his move is being watched as a signal of where the Claude Code vs. Codex competition is heading.

**Sakana Code launches** ([coverage](https://aiagentstore.ai/ai-agent-news/topic/coding/2026-12-15)). Sakana AI released Sakana Code on December 15, a coding agent built on its Fugu orchestration models. The Rust core engine and CLI are open-sourced under Apache 2.0. Pricing is pay-as-you-go at $1/M input tokens and $4.50/M output tokens, with $10 in free credits through January 31, 2027.

**Factory Workstreams** ([The New Stack](https://thenewstack.io/factory-workstreams-coding-agents)). Factory is rolling out Workstreams, a persistent, model-agnostic harness that coordinates fleets of coding agents across an engineering organization. It is the successor to the one-shot Missions model Factory shipped in January. The mobile app has no human owner — a fleet of AI agents runs it instead.

## Models & Releases

**Skydive and Astra day-two reactions.** The [Skydive launch](2026-12-15-skydive-takes-the-mouse-gemini-agent-obfuscated-lean-proofs-gos-llm-era-rules.md) dominated yesterday's roundup. Today's continuing threads:

- swyx [calculated](https://x.com/swyx/status/2132541663084249478) that converting xQc "from fable to astra over this weekend will be measured in at least the hundreds of millions of dollars" in marketing value, calling it the most effective organic marketing for a model in 2026. He [noted](https://x.com/swyx/status/2132545868507361415) "anthropic fires back" in reply to Thariq and OpenAI's Tibo.
- LLMJunky on GPT-6.3 Astra's document capabilities: "this is completely insane. gpt 6.3 is able to completely reconstruct cross shredded documents with minimal effort. you're going to have to grind docs into dust at this point" ([post](https://x.com/LLMJunky/status/2132934106677944455)).
- Simon Willison [questioned](https://x.com/simonw/status/2131886021113713028) how OpenAI pulled off such a jump from 6.2 to 6.3 in three and a half weeks, calling 6.3 "a HUGE upgrade." His [blog post](https://simonwillison.net/2026/Dec/11/gpt-63-astra/) on the model's video-through-code approach (generating reference images then writing a C++ animation engine) continues to circulate.
- Theo [shared](https://x.com/theo/status/2132569174153277524) reactions to DeepSeek's latest, asking "How does this actually feel to use for code work?"

**Karpathy rebuilds his AI setup live.** A [third-party post](https://x.com/0xkichiro/status/2132892190372254116) from December 15 reports that Karpathy "recorded himself rebuilding his whole AI setup from zero for 2 hours," claiming he said "Prompting is going away. Delete everything, keep the graph." This aligns with his earlier theme of moving from vibe coding to agentic engineering — he now appears to be advocating for graph-based agent orchestration over direct prompting. The original video/post could not be independently confirmed through search, so treat the quote with caution until verified.

## Community & Culture

**Armin Ronacher on AI watermarks.** Mitsuhiko [explained](https://x.com/mitsuhiko/status/2132531221121142830) that sampling on frontier models is "influenced by an RNG that is very much deterministic to make detection possible. That's how the fingerprinting support for the EU works and as far as I know that always runs on sota models." This provides technical color on how European AI regulations are being implemented at the model layer.

**Peter Steinberger on the TRACE Act.** Steipete [posted](https://x.com/steipete/status/2130804769379995941) "every AI must be registered with the Turing Registry" on December 9, reacting to the bipartisan TRACE Act that would require KYC checks for open-weight AI models. The bill's fight continues to generate debate — an [osaidefense.org campaign](https://osaidefense.org/campaigns/stop-the-trace-act/) drove 522 points on HN.

**Matt Pocock's writing-for-agents skill.** Dan McAteer [praised](https://x.com/daniel_mac0/status/2129265080948658257) Pocock's `/writing-for-agents` skill, calling it "elite" — "Everything you write now has 'agents as an audience'." A separate [thread](https://x.com/rvaniaaaa/status/2131381361353093557) listed Pocock's skills repository (344K+ stars) among the top 20 AI coding workflows.

**swyx's NeurIPS Sydney notes.** From a December 7 [post](https://x.com/swyx/status/2130021565748429019): NeurIPS 2026 had 42% more submissions than 2025. Between 20–30% of papers were flagged as P(AI)>90% by Pangram. He noted a "huge move from RL papers back to fundamentals" and a trend toward continual learning, looped transformers, recursive LMs/agents, and world models.

## Videos

- **[Karpathy rebuilds AI setup](https://x.com/0xkichiro/status/2132892190372254116)** (reported Dec 15). Two-hour live build, reportedly arguing for graph-based orchestration over prompting. Treat as unverified until original source confirmed.
- **[Anti-vibe coding vibecoding club](https://x.com/i/broadcasts/2NgVgdMqXaRWJM)** (Thariq, Dec 14). Ex-Claude Code engineer streams coding with Codex at OpenAI. 234K views.
- **[This Might Change Computers Forever](https://www.youtube.com/watch?v=UJMrCTgJi0I)** (Theo). Theo tries Skydive, controlling a Mac by voice live on stream.

## Other AI News

- **Gemini Agent coming soon.** Google put up a [teaser page](https://gemini.google/overview/agent/) for Gemini Agent: "Personal, proactive, and powerful. Now in one continuous conversation." Available in select countries. 516 points on HN.
- **LlamaIndex Extract v2.5 and BackOfficeBench.** Jerry Liu's [Extract v2.5](https://x.com/jerryjliu0/status/2105692426577056106) agents outperform Opus 5.5 and GPT-6 Sol at 30%–4x cheaper for document extraction. His [BackOfficeBench](https://x.com/jerryjliu0/status/2132881442778796503) for long-horizon back-office work shows even frontier models pass only 0–10% of full multi-day company sequences. Jerry also [declared](https://x.com/jerryjliu0/status/2132689922268270672): "also RAG is like, super dead."
- **Cognition valued at $78B.** A [Reuters report](https://en.wikipedia.org/wiki/Cognition_AI) from December 3 says Cognition (makers of Devin) raised over $3B at a $78B valuation.
- **Signal House SMS plugin.** An [SMS plugin](https://menafn.com/1112117869/Signal-House-Launches-SMS-Plugin-For-Cursor-And-Grok-Build-AI-Coding-Agents) for Cursor and Grok Build lets coding agents send texts with developer approval.

---

*Note: This roundup was compiled with limited access — nitter.net, xcancel.com, x.com, news.ycombinator.com, techcrunch.com, and simonwillison.net were all unreachable from the session's network. Content was gathered via web search and secondary sources. Some items may duplicate yesterday's [December 15 roundup](2026-12-15-skydive-takes-the-mouse-gemini-agent-obfuscated-lean-proofs-gos-llm-era-rules.md); where overlap exists, this issue focuses on new angles and reactions.*
