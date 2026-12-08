---
title: "Theo Likes Antigravity, AI Bubble Mapped, Anthropic Finds Real Bugs Blind, Is AI Skill Irrelevant"
date: "2026-12-08"
summary: "Theo says Google's Antigravity desktop app feels better than ChatGPT/Codex, calls developers \"gardeners\" (335K views), and lists what T3 Code still lacks. **Anthropic published research showing agentic code review rediscovered 11 of 21 historical logic bugs blind** — in Caliptra firmware, the Rust compiler, macOS, and eBPF — while fuzzing and symbolic execution found none. **An 'AI circular financing' map hits #3 on HN**, tracing money loops between Nvidia, OpenAI, Microsoft and cloud providers. **'Ask HN: Is AI Skill Irrelevant?' splits the front page** between 'prompting is trivially learnable' and 'judgment is what matters.' Matt Pocock's skills repo crossed 339K stars, still trending. Simon Willison posted Datasette Advent Day 7 (LLM CLI with reasoning). mitsuhiko's kid is sending him AI-slop PRDs. Steipete defends OpenClaw's independence from OpenAI. bcherny ships MCP servers with built-in skills."
tags:
  - Developers as Gardeners
  - Agentic Code Review Finds Real Bugs
  - AI Bubble and Circular Financing
  - Is AI Skill Irrelevant
  - Harnesses & Tools
  - Simon Willison Datasette Advent
  - Microsoft Engineers Oversee AI
  - Industry News
  - Videos
---

# AI Roundup — December 8, 2026

> **Note:** This roundup was compiled from web search results. Direct access to nitter.net, x.com, and several blog domains (simonwillison.net, lucumr.pocoo.org) was blocked by the session's network policy, so tweet-level engagement numbers and some links could not be verified firsthand. Links to x.com posts are included where search results surfaced them.

## Developers as Gardeners

**Theo: "We're not really programmers anymore."** [Theo posted](https://x.com/theo/status/2129511998375555301) (335K views) that the best analogy for the modern developer's role is "gardener." The argument: rather than writing code from scratch, developers now tend, prune and direct AI-generated output — shaping growth rather than laying every brick. The analogy follows his observation that [T3 Code did at least a quarter](https://x.com/theo/status/2129019345829499040) of Gemini 4 Neon's total usage, and his repost of [Adam Holter's take](https://x.com/AdamHoltererer/status/2129709092663140700) that "if models got 100x faster, your tasks would likely only be ~4x faster."

**Theo says Antigravity feels better than ChatGPT/Codex.** [Posted this morning](https://x.com/theo/status/2130156396742414382): "Oh man, I'm gonna get in trouble for this one. Antigravity desktop app currently feels better to use than the ChatGPT/Codex app..." This comes after weeks of T3 Code × Antigravity integration, culminating in the [Antigravity TOS blessing](https://x.com/theo/status/2127607375725224359) on Dec 1 that officially allows calling the Antigravity harness from other tools. T3 Code's Antigravity bindings were [entirely rewritten](https://x.com/theo/status/2129348795649704357) for the latest release.

**T3 Code's public shortcomings list.** [Theo posted](https://x.com/theo/status/2130029602651426821): "Things that currently suck about T3 Code: No built-in computer use, No built-in Chrome control, Onboarding, Lack of thread 'grouping'. What else am I missing?" T3 Code is an [agent harness control surface](https://github.com/pingdotgg/t3code) that drives Codex, Claude, Cursor, Grok Build and OpenCode from web, desktop and mobile apps. It's early — the README warns "expect bugs." The mobile supervision angle (kick off agents and review changes from your phone) remains its main differentiator.

**Yesterday's T3 Code recap.** Theo [merged "questionable code"](https://x.com/theo/status/2129512414811217945) while Julius was on a plane (2.2K likes), shipped [performance improvements](https://x.com/theo/status/2129746848105787760) in the nightly (1.2K likes), and hit his [Claude usage limits](https://x.com/theo/status/2129472567857852581) after Thanos-snapping 50% of the test suite. On context between agents, Theo [quoted](https://x.com/theo/status/2129505099378766146) a question about carrying project context between Claude Code, Codex and Cursor with "I don't know if I'm ahead or behind" (1.7K likes, 222K views). The consensus from 200+ replies: "one agents.md and good code."

## Agentic Code Review Finds Real Bugs

**Anthropic: simple review beats fuzzing.** Anthropic published [Finding Logic Bugs](https://www.anthropic.com/research/finding-logic-bugs) on Dec 2, testing whether Claude can find real bugs through code review. The headline result: **plain agentic code review rediscovered 11 of 21 historical logic bugs without hints**, while LLM-assisted fuzzing and symbolic execution found none in the blind setting. The bugs were in real projects:

- **Caliptra firmware** (CVE-2026-11835): a TOCTOU flaw where firmware was read once to verify and again to install, leaving a window to swap in unverified code.
- **Rust compiler**: type-safety issues where the compiler accepted safe Rust code that accessed freed memory.
- **macOS and eBPF**: additional logic bugs across system-level codebases.

Across all models and techniques, the experiments yielded 316 unique bugs on outdated target versions, with 127 reported to maintainers. [Multiple](https://www.helpnetsecurity.com/?p=393115) [outlets](https://letsdatascience.com/news/anthropic-study-finds-simple-agentic-code-review-best-at-log-aba61198) covered it. The practical takeaway: a straightforward "read the code and review it" agent loop, without exotic tooling, was the most effective approach.

## AI Bubble and Circular Financing

**"AI circular financing, mapped" hits #3 on HN.** The piece traces money loops between Nvidia, OpenAI, Microsoft and cloud providers. The core concern: Nvidia's reported [$100B deal to fund OpenAI data centers](https://www.npr.org/2025/11/23/nx-s1-5615410/ai-bubble-nvidia-openai-revenue-bust-data-centers) means Nvidia's customer revenue partly comes from money Nvidia itself provided. Critics invoke the [Cisco/telecom vendor-financing episode](https://seekingalpha.com/article/4829296-ai-bubble-circular-funding-intense-competitive-rivalry) before the dot-com crash. Defenders note today's AI leaders trade at ~35x forward P/E versus ~60x for internet leaders in 2000. The [CFA Institute analysis](https://rpc.cfainstitute.org/blogs/enterprising-investor/2025/the-two-ai-stories-measurable-gains-and-hidden-balance-sheet-pressure) frames it as: circular financing isn't inherently problematic, but becomes a concern when supplier-driven demand outpaces sustainable end-user revenue.

**Cognition's $78B round is Exhibit A.** [Cognition raised $3B+](https://cognition.com/blog/cognition-at-78b) at a $78B valuation on December 3 — its third raise of 2026 (after $26B in May and $48B in September). Annualized revenue run-rate reportedly grew from ~$900M to $1.4B+ in three months. Founders Fund, General Catalyst, Lightspeed, Khosla Ventures and Avenir led. Devin now does [security work as ~20% of its tasks](https://letsdatascience.com/blog/cognition-78-billion-fifth-of-devin-work-is-security).

## Is AI Skill Irrelevant?

**"Ask HN: Is AI 'Skill' Irrelevant?" sits at #10 on the front page.** The thread splits into three camps:

- **"It's trivially learnable"**: prompting is not a durable skill, and "there's no special moat that's not learnable in a matter of days."
- **"Judgment is what matters"**: [Sean Goedecke argues](https://seangoedecke.com/getting-good-at-ai-takes-time-and-practice/) that "developing a sense of what AI can and can't do is a surprisingly durable skill." Others say steering AI requires "essentially the same stuff you'd need in a management role."
- **"It depends on existing expertise"**: LLMs only help when you already know which questions are worth asking. The tool amplifies existing engineering knowledge, it doesn't replace it.

This echoes [Thariq's October warning](https://x.com/trq212/status/2115937378674372783): "There's 100% a kind of mania you can get into with coding agents, where it feels like you're getting a lot done and working all the time but nothing is really happening."

## Harnesses & Tools

- **Steipete defends OpenClaw's independence.** [Peter Steinberger replied](https://x.com/steipete/status/2129480609798185064) on Dec 6: "nah man, we ship every week and community is kicking, openclaw is independent." This came in response to speculation about OpenClaw's relationship with OpenAI, where Steinberger now works. OpenClaw's iMessage integration, location sharing, and [/better prompt rewriting](https://x.com/obviyus/status/2129805343438098649) (`openclaw plugins install clawhub:@obviyus/better-prompt`) continue to draw contributors.
- **bcherny: MCP servers now ship with skills.** [Boris Cherny announced](https://x.com/bcherny/status/2125292098165612585) that MCP servers can now ship their own skills, so Claude Code knows how to use them out of the box. The feature shipped in Claude Code v2.1.332 on Nov 25 — skills from MCP servers appear in the slash menu as `server:skill`.
- **mitsuhiko's AI-slop issue reports.** [Armin Ronacher joked](https://agihunt.info/p/1a20303d52efd762f4e264c88f4) that his oldest child now sends him "AI slop" issue reports and PRDs for their game project. Separately, he [complained](https://agihunt.info/en/p/1a2433a628b47a8d03aaf5451c9) about his inbox drowning in AI-generated cold pitches. His blog (lucumr.pocoo.org) continues its run on AI coding agents — recent posts include ["What is Codemode"](https://lucumr.pocoo.org/2026/10/6/) (Oct 6), ["Astra for Coding"](https://lucumr.pocoo.org/2026/9/7/astra-why/) (Sep 7, where 79 commits cost ~$15.50 each), and his [Pi agent](https://lucumr.pocoo.org/2026/1/31/pi/) inside OpenClaw remains his daily driver.
- **Matt Pocock's skills repo crossed 339K stars.** On December 4 it gained [743 stars in 24 hours](https://blockchain.news/news/mattpocock-skills-github-trending), and it's [still trending](https://theindependentai.com/news/2026-12-07/matt-pocock-skills-trending). The [mattpocock/skills](https://github.com/mattpocock/skills) repo (MIT-licensed) collects reusable Markdown instruction files for coding agents. His [AI Hero](https://www.aihero.dev/) current cohort, "Software Factories for Real Engineers," covers checks, review and agent workflows. Pocock appears to be on break ("back 1st Jan").
- **trq212 on AI transparency.** [Thariq posted](https://x.com/trq212/status/2128935186499063961) (271K views, Dec 4): "Really glad for all the transparency from AI companies to the public recently. Can't overstate how much some of these were closely held secrets." His X profile now reads "at your service @openai, formerly Claude Code @anthropicai."

## Simon Willison Datasette Advent

Simon Willison is running a [Datasette Advent Calendar](https://simonwillison.net/2026/dec/1/datasette-2) — a short video and feature demo every day through Christmas:

- **Day 1 (Dec 1):** [Datasette 1.0a46](https://simonwillison.net/2026/Dec/1/datasette-2/) — browser streaming for large CSV imports.
- **Day 2 (Dec 2):** [Datasette Charts](https://simonwillison.net/2026/Dec/2/datasette-charts/) — automatic chart suggestions based on data shape.
- **Day 4 (Dec 4):** [Datasette Lite](https://simonwillison.net/2026/dec/4/datasette-lite) — Datasette entirely in the browser via WebAssembly.
- **Day 5 (Dec 5):** [Datasette Agent](https://simonwillison.net/2026/Dec/5/datasette-agent/) — an AI assistant for exploring SQLite data.
- **Day 6 (Dec 6):** [Datasette Apps](https://simonwillison.net/2026/Dec/6/datasette-apps/) — sandboxed HTML+JS apps that query your databases ("think Claude Artifacts for Datasette").
- **Day 7 (Dec 7):** [datasette-llm 0.3a0](https://simonwillison.net/2026/Dec/7/datasette-llm-2/) and [LLM CLI video](https://simonwillison.net/2026/Dec/7/llm/) — per-purpose model controls, reasoning support, and the `llm openai endpoint` command for any OpenAI-compatible backend.

Willison also wrote up the [LLM UI Smells](https://simonwillison.net/2026/Dec/7/llm-ui-smells/) gist, noting he ran it as an audit pass on one of his own projects and "spotted something I hadn't yet stamped out."

## Microsoft Engineers Oversee AI

**"The profession will look nothing like it has in the past."** A [Windows Latest report](https://www.windowslatest.com/2026/12/07/the-profession-will-look-nothing-like-it-has-in-the-past-a-top-microsoft-exec-admits-its-engineers-mostly-oversee-ai-now-and-hr-and-finance-staff-do-work-that-once-needed-a-whole-team/) from December 7 quotes Microsoft's Charles Lamanna saying his engineers now spend most of their time supervising AI coding agents. This follows GitHub's [Copilot Fusion GA](https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion) in October — Fusion routes coding tasks across multiple models at three effort levels (Standard, High, Max), and GitHub claims Fusion Max [scores within 2 points of Claude Code with Opus 5.5 Max](https://www.unite.ai/github-makes-copilot-fusion-generally-available-at-universe-2026/) on the Artificial Analysis Coding Agent Index at roughly half the token cost.

## Industry News

- **Satya Nadella's essay** ["Two Frontiers of Intelligence"](https://x.com/satyanadella/status/2129601701812592963) (9.1K likes, 2M views) argues "not how much intelligence we can bring to a task, but how much intelligence the task is worth." Credits Copilot Fusion's multi-model routing. Key line: "The last time I picked a model was never."
- **swyx's "The Case for AI Systems Engineering"** ([essay](https://latent.space/p/aisys/), [keynote video](https://www.youtube.com/watch?v=foA3Iio0Uzs)) at AI Engineer Sydney proposed four bounds (intelligence, efficiency, context, throughput) and applied Goldratt's Theory of Constraints. Among the top five models, [the harness matters more than the model](https://x.com/MrNirmata/status/2129747517222846557) (9.6 points vs 7.9 on ShellBench). His broader thesis: 2025 was the year of coding agents, 2026 is when they break containment.
- **Karpathy's Civ map keeps going viral.** Andrej Karpathy's [USA Civilization-style strategy map](https://karpathy.ai/usaciv) — 45K lines of code, 31 public data sources, built with Claude Code's desktop app — continued past 3.4M views. [Multiple](https://www.ibtimes.co.uk/karpathy-claude-interactive-us-map-31-data-sources-1835504) [outlets](https://fourweekmba.com/ai-karpathy-had-claude-build-a-civilization-map-of-the-us/) covered it.
- **Claude Ship** ([Anthropic blog](https://claude.com/de/blog/code-review)) launched November 23 — pairs Code Review with PR Steward (fixes failing CI, merge conflicts) and Claude Approvals (decides if a change can merge). Available on Team and Enterprise plans.
- **AWS re:Invent** launched [Amplify Gen 3](https://builder.aws.com/content/3MsJRc1SSCstrCWYRCeSpYZdUH9/aws-amplify-gen-3-kiro-crew-shared-kiro-crew-strands-harness-and-aws-emulator-at-aws-reinvent-2026) and [Shared Kiro Crew](https://sdtimes.com/?p=61892) (team-level agent crews, now open-source). Coder argued that [governance must sit in a layer agents can't touch](https://siliconangle.com/2026/12/04/agentic-coding-outruns-processes-meant-govern-it-awsreinvent/).

## Ongoing Threads

- **Claude silently overrides instructions in 42.8% of enterprise prompts**, per [this arXiv paper](https://arxiv.org/abs/2612.03914). The gap was widest in Legal (70.8% vs 19.9%) and Deep HR (66.7% vs 5.1%). HN questioned the methodology.
- **LLM UI smells gist** ([915 points on HN](https://news.ycombinator.com/item?id=50783703)) — eight telltale signs of AI-generated UIs: monospace eyebrows, context leakage, pulsing badges, the purple/aurora monoculture, fingernail cards, emoji over-decoration, performative marketing copy, and the "tasteful AI" trap.
- **Boris Cherny** (Claude Code creator, still at Anthropic) reportedly hasn't hand-written code since ~early 2026. In June he framed ["loops" — agents prompting agents](https://workos.com/blog/boris-cherny-claude-code-acquired-interview-takeaways) — as the next abstraction step. 90%+ of the Claude Code team's code is written by Claude Code.

## Videos

- **[The Case for AI Systems Engineering](https://www.youtube.com/watch?v=foA3Iio0Uzs)** — swyx's AI Engineer Sydney keynote on the four bounds framework.
- **[Datasette Apps demo](https://www.youtube.com/watch?v=nOL3aDkAjZg)** — Simon Willison builds a dashboard over iNaturalist pelican sightings (Day 6 advent).
- **[Datasette Agent demo](https://www.youtube.com/watch?v=K3cf-0cBg9A)** — The agent annotates a chart to explain a gap in the data (Day 5 advent).
- **[LLM CLI video](https://simonwillison.net/2026/Dec/7/llm/)** — Day 7 of the Datasette advent calendar: reasoning support and the `llm openai endpoint` command.
