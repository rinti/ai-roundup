---
title: "Theo Says We're Gardeners Now, Anthropic Finds Real Bugs With Agentic Review, Simon Willison's Datasette Advent Rolls On"
date: "2026-12-08"
summary: "Theo's \"gardener\" analogy drew mass engagement: **\"We're not really programmers anymore,\"** he wrote, arguing that developers now tend, prune and direct AI-generated growth rather than writing code line by line. The post hit 335K views and reignited the identity debate. In product news, **Theo said the Antigravity desktop app \"currently feels better to use than the ChatGPT/Codex app,\"** T3 Code passed a quarter of Gemini 4 Neon's total usage, and **Anthropic published research showing agentic code review with Claude rediscovered 11 of 21 historical logic bugs blind** — in Caliptra firmware, the Rust compiler, macOS, and eBPF — while fuzzing and symbolic execution found none. Steipete defended OpenClaw's independence, mitsuhiko joked about AI-slop PRDs from his kid, and Simon Willison's Datasette Advent calendar reached day 7 with datasette-llm 0.3a0 and the LLM CLI video. Also: Karpathy's Civilization-style US map kept going viral, Cognition reportedly hit a $78B valuation, and the \"LLM UI Smells\" gist continued climbing."
tags:
  - Developers as Gardeners
  - Agentic Code Review Finds Real Bugs
  - Harnesses & Tools
  - Simon Willison's Datasette Advent
  - Industry News
  - Videos
---

# AI Roundup — December 8, 2026

## Developers as Gardeners

**Theo: "We're not really programmers anymore."** [Theo posted](https://x.com/theo/status/2129511998375555301) (335K views) that the best analogy for the modern developer's role is "gardener." The argument: rather than writing code from scratch, developers now tend, prune and direct AI-generated output — shaping growth rather than laying every brick. The analogy follows his earlier observation that [T3 Code did at least a quarter](https://x.com/theo/status/2129019345829499040) of Gemini 4 Neon's total usage, and his repost of [Adam Holter's take](https://x.com/AdamHoltererer/status/2129709092663140700) that "if models got 100x faster, your tasks would likely only be ~4x faster." Related: Kun Chen's observation that ["the term 'software factory' is almost only being used by people building and selling software factories"](https://x.com/kunchenguid/status/2129691000952279073) (340 likes) keeps circulating.

**Theo on Antigravity: "feels better to use than ChatGPT/Codex."** [Theo posted](https://x.com/theo/status/2130156396742414382) (82K views) that the Antigravity desktop app currently feels better to use than the ChatGPT/Codex app. This comes after weeks of T3 Code × Antigravity integration work, culminating in the [Antigravity TOS blessing](https://x.com/theo/status/2127607375725224359) on Dec 1 that officially allows calling the Antigravity harness from other tools. Google's Varun Mohan confirmed the update. The [account-ban scare](https://x.com/theo/status/2129085508395671853) also seems resolved — Theo says every reported ban was from using auth somewhere else, not from T3 Code itself.

## Agentic Code Review Finds Real Bugs

**Anthropic's research: simple review beats fuzzing.** Anthropic published [Finding Logic Bugs](https://www.anthropic.com/research/finding-logic-bugs) on Dec 2, testing whether Claude can find real bugs through code review. The headline result: **plain agentic code review rediscovered 11 of 21 historical logic bugs without hints**, while LLM-assisted fuzzing and symbolic execution found none in the blind setting. The bugs were in real projects:

- **Caliptra firmware** (CVE-2026-11835): a TOCTOU flaw where firmware was read once to verify and again to install, leaving a window to swap in unverified code.
- **Rust compiler**: type-safety issues where the compiler accepted safe Rust code that accessed freed memory.
- **macOS and eBPF**: additional logic bugs across system-level codebases.

Across all models and techniques, the experiments yielded 316 unique bugs on outdated target versions, with 127 reported to maintainers. [Multiple](https://www.helpnetsecurity.com/?p=393115) [outlets](https://letsdatascience.com/news/anthropic-study-finds-simple-agentic-code-review-best-at-log-aba61198) covered it. The practical takeaway: a straightforward "read the code and review it" agent loop, without exotic tooling, was the most effective approach.

## Harnesses & Tools

- **Steipete defends OpenClaw's independence.** [Peter Steinberger replied](https://x.com/steipete/status/2129480609798185064) on Dec 6: "nah man, we ship every week and community is kicking, openclaw is independent." This came in response to speculation about OpenClaw's relationship with OpenAI, where Steinberger now works. OpenClaw's iMessage integration, location sharing, and [/better prompt rewriting](https://x.com/obviyus/status/2129805343438098649) continue to draw contributors.

- **bcherny: MCP servers now ship with skills.** [Boris Cherny announced](https://x.com/bcherny/status/2125292098165612585) that MCP servers can now ship their own skills, so Claude Code knows how to use them out of the box. The feature shipped in Claude Code v2.1.332 on Nov 25 and is part of a broader push to make tool integration seamless — skills from MCP servers appear in the slash menu as `server:skill`.

- **mitsuhiko's AI-slop issue reports.** [Armin Ronacher joked](https://agihunt.info/p/1a20303d52efd762f4e264c88f4) that his oldest child now sends him "AI slop" issue reports and PRDs for their game project. Separately, he [complained](https://agihunt.info/en/p/1a2433a628b47a8d03aaf5451c9) about his inbox drowning in AI-generated cold pitches. This echoes Daniel Stenberg's experience with curl, where AI-generated vulnerability reports [consumed maintainer time](https://daniel.haxx.se/blog/?p=27769) without producing valid findings, eventually killing the bug bounty program.

- **trq212 on AI transparency.** [Thariq posted](https://x.com/trq212/status/2128935186499063961) (271K views, Dec 4): "Really glad for all the transparency from AI companies to the public recently. Can't overstate how much some of these were closely held secrets." His X profile now reads "at your service @openai, formerly Claude Code @anthropicai."

## Simon Willison's Datasette Advent

Simon Willison is running a [Datasette Advent Calendar](https://simonwillison.net/2026/dec/1/datasette-2) — a short video and feature demo every day through Christmas. Recent highlights:

- **Day 1 (Dec 1):** [Datasette 1.0a46](https://simonwillison.net/2026/Dec/1/datasette-2/) — browser streaming for large CSV imports.
- **Day 2 (Dec 2):** [Datasette Charts](https://simonwillison.net/2026/Dec/2/datasette-charts/) — automatic chart suggestions based on your data's shape.
- **Day 4 (Dec 4):** [Datasette Lite](https://simonwillison.net/2026/dec/4/datasette-lite) — running Datasette entirely in the browser.
- **Day 5 (Dec 5):** [Datasette Agent](https://simonwillison.net/2026/Dec/5/datasette-agent/) — an AI assistant for exploring SQLite data, with panel mode that sits alongside your tables.
- **Day 6 (Dec 6):** [Datasette Apps](https://simonwillison.net/2026/Dec/6/datasette-apps/) — sandboxed HTML+JS apps that query your databases ("think Claude Artifacts for Datasette").
- **Day 7 (Dec 7):** [datasette-llm 0.3a0](https://simonwillison.net/2026/Dec/7/datasette-llm-2/) — per-purpose model controls and an [LLM CLI video](https://simonwillison.net/2026/Dec/7/llm/) demoing reasoning support and the `llm openai endpoint` command.

Willison also wrote up the [LLM UI Smells](https://simonwillison.net/2026/Dec/7/llm-ui-smells/) gist (covered in yesterday's roundup), noting he ran it as an audit pass on one of his own projects and "spotted something I hadn't yet stamped out."

## Industry News

- **Cognition reportedly hits $78B valuation.** After raising $2B at $48B in September, [reports](https://letsdatascience.com/blog/cognition-78-billion-fifth-of-devin-work-is-security) suggest Cognition (maker of Devin) has raised over $3B at a $78B valuation in December. If accurate, this makes Cognition the most valuable AI coding startup. For context: they were at $10B in September 2025, $26B by May 2026, and $48B by September 2026.

- **Karpathy's Civ map keeps going viral.** Andrej Karpathy's [USA Civilization-style strategy map](https://karpathy.ai/usaciv) — 45K lines of code, 31 public data sources, built with Claude Code's desktop app and Opus 5.5 — continued to gain views past 3.4M. [Multiple](https://www.ibtimes.co.uk/karpathy-claude-interactive-us-map-31-data-sources-1835504) [outlets](https://fourweekmba.com/ai-karpathy-had-claude-build-a-civilization-map-of-the-us/) covered the project. Karpathy, who [joined Anthropic](https://x.com/karpathy/status/2056753169888334312) in May 2026, used the project to demonstrate agentic coding at scale.

- **OpenAI says coding agents now complete 46% of 2–4 hour tasks.** [Per aggregator reports](https://aiagentstore.ai/ai-agent-news/topic/coding/2026-12-08), OpenAI's internal figures show coding agents finishing 46% of medium-length researcher tasks, up from 23% in March. The `openai-agents-python` v1.0.0-alpha.4 package shipped Dec 4.

- **swyx's AI Systems Engineering essay.** Following his [AI Engineer Sydney keynote](https://www.youtube.com/watch?v=foA3Iio0Uzs), swyx published [The Case for AI Systems Engineering](https://latent.space/p/aisys/) (covered in yesterday's roundup). The four "bounds" framework — intelligence, efficiency, context, throughput — continues to draw discussion. His broader thesis: 2025 was the year of coding agents, 2026 is when they break containment.

## Videos

- **[The Case for AI Systems Engineering](https://www.youtube.com/watch?v=foA3Iio0Uzs)** — swyx's AI Engineer Sydney keynote, arguing that the next gains come from the system around the model, not the model itself. Introduces the four bounds framework.
- **[Datasette Apps demo](https://www.youtube.com/watch?v=nOL3aDkAjZg)** — Simon Willison builds a dashboard over iNaturalist pelican sightings inside Datasette (Day 6 advent).
- **[Datasette Agent demo](https://www.youtube.com/watch?v=K3cf-0cBg9A)** — The agent annotates a chart to explain a gap in the data (Day 5 advent).
- **[LLM CLI video](https://simonwillison.net/2026/Dec/7/llm/)** — Day 7 of the Datasette advent calendar, covering LLM 0.32 features including reasoning support and the `llm openai endpoint` command.

---

*Note: nitter.net and alternative nitter instances were unreachable from this environment. Content was gathered via web search and may not capture every post from the last 24 hours. Direct X/Twitter account checks would provide more complete coverage.*
