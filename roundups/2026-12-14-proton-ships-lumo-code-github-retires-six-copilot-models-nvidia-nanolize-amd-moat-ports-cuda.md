---
title: "Proton Ships Lumo Code, GitHub Retires Six Copilot Models, Nvidia Nanolize, AMD MOAT Ports CUDA"
date: "2026-12-14"
summary: "**Proton** launched **Lumo Code**, a GPLv3 privacy-first coding agent that defaults to its own Lumo 2.0 Max model on Swiss/EU servers — but the repo isn't buildable from source yet. **GitHub retires six Copilot models today** (Dec 14): Fable 5, Haiku 4.5, Gemini 3.8 Flash, Gemini 4 Argon, Grok 4.6, and Kimi K3. Nvidia Research open-sourced **Nanolize**, an agent harness that rebuilds repos from scratch with far fewer tokens. **AMD's MOAT** project used AI agents to port 127 CUDA projects to ROCm. The NBER's \"Writing Code vs. Shipping Code\" paper found autonomous agents boosted commit volume by up to 240% but actual releases rose only 30%. Fortune reported two AI app-builder startups shut down in two weeks as frontier labs sell their own coding tools for $100–$200/mo. On the tracked accounts: Armin Ronacher asked followers what they want to hear about his agentic coding setup, Matt Pocock's 39-skill open-source repo keeps trending, and Simon Willison continues his Datasette Advent series."
tags:
  - Proton Lumo Code
  - GitHub Copilot Model Retirements
  - Nvidia Nanolize
  - AMD MOAT CUDA Porting
  - Research & Studies
  - AI App Builder Shakeout
  - Tracked Accounts
  - Other AI News
---

# AI Roundup — December 14, 2026

Yesterday's issue covered the GPT-6.3 Astra launch and the OpenAI math manuscripts. This one picks up items from the last few days that didn't make it into that packed edition, plus Sunday-to-Monday news.

> **Note:** This roundup was compiled from web search results. Direct fetching of nitter.net, xcancel.com, x.com, and most blog domains was blocked by this session's network policy, so some threads may be incomplete.

---

## Proton Launches Lumo Code

Proton [released Lumo Code](https://thenewstack.io/proton-lumo-code-privacy/) on December 10 — a terminal-based coding agent positioned as a privacy-first alternative to Claude Code. The key claims:

- **Default model:** Lumo 2.0 Max, running on Proton's own infrastructure in Switzerland and the EU. The New Stack [confirmed](https://thenewstack.io/proton-lumo-code-privacy/) it's built on Zhipu AI's open-weight GLM-5.3.
- **License:** GPLv3. It also supports third-party models from Anthropic, OpenAI, and local setups via Ollama and LM Studio.
- **Privacy:** Coding sessions saved to your Lumo account use zero-access encryption — Proton says even they can't read them.
- **Editor support:** Works in terminals and editors that support the Agent Client Protocol, including Zed.
- **The catch:** One outlet [noted](https://www.neoteo.com/en/proton-launches-lumo-code-but-building-it-from-the-public-repo-is-not-yet-possible) that building it from the public repo is not yet possible, so the "open source" claim has an asterisk for now.

Coverage was mostly positive on the privacy angle, but [DataNorth noted](https://datanorth.ai/news/proton-lumo-code-coding-agent) that Proton hasn't published its benchmark comparisons against Claude Code. [Techzine](https://www.techzine.eu/blogs/applications/146496/proton-challenges-ai-coding-privacy-risks-with-lumo-code/) called the real test whether developers trust it enough for everyday workflows. [It's FOSS](https://itsfoss.com/news/proton-lumo-code-api-launch/) covered the Linux installation.

Sources: [The New Stack](https://thenewstack.io/proton-lumo-code-privacy/) · [It's FOSS](https://itsfoss.com/news/proton-lumo-code-api-launch/) · [DataNorth](https://datanorth.ai/news/proton-lumo-code-coding-agent) · [Proton blog](https://proton.me/ro/blog/lumo-code-api) · [Wikipedia](https://en.wikipedia.org/wiki/Lumo_(AI_assistant))

---

## GitHub Retires Six Copilot Models Today

Effective today (December 14), [GitHub is deprecating](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december) six models across all Copilot surfaces — chat, inline edits, agent modes, and completions:

| Retiring Model | Suggested Replacement |
|---|---|
| Claude Fable 5 | Claude Fable 5.2 |
| Claude Haiku 4.5 | Claude Haiku 5.5 |
| Gemini 3.8 Flash | Gemini 4 Hydrogen |
| Gemini 4 Argon | Gemini 4 Carbon |
| Grok 4.6 | Grok 4.7 |
| Kimi K3 | TBA |

**Haiku 4.5 exception:** Individual subscribers on annual billing keep access; everyone else moves to Haiku 5.5. Enterprise and Business admins may need to re-enable replacement models through their Copilot model policies.

Kimi K3 has no named replacement yet. One [analysis](https://smartscope.blog/en/blog/github-copilot-6-models-deprecated-december-14-2026-2026/) flags that Gemini 4 Carbon's promotional pricing ($2/$10 per million tokens) ended December 1, rising to $4/$20.

Source: [GitHub Blog Changelog](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december)

---

## Nvidia Nanolize: Shrink Your Repo for Agents

Nvidia Research (Song Han's team) [open-sourced](https://github.com/NVlabs/nanolize/wiki) **Nanolize** ([arXiv:2612.10354](https://alphaxiv.org/abs/2612.10354)), an Apache 2.0 harness that asks an existing coding agent to rebuild a Git repository from scratch while preserving user-selected functionality. The idea: if you repeatedly point agents at the same codebase, a leaner rewrite means fewer tokens per task.

Reported results vary by source. On Detectron2, agents used **36.5% fewer tokens** with the rewrite. [AlphaSignal](https://alphasignal.ai/repo/nvidia-s-nanolize-shrinks-codebases-by-94-8-so-ai-agents-work-faster) headlined a 94.8% codebase shrink, though that figure needs verification against the paper. The target use case is teams that run agents against the same repo day after day.

Sources: [arXiv](https://alphaxiv.org/abs/2612.10354) · [AlphaSignal](https://alphasignal.ai/repo/nvidia-s-nanolize-shrinks-codebases-by-94-8-so-ai-agents-work-faster) · [BestHub](https://www.besthub.dev/articles/nvidia-s-song-han-team-open-sources-nanolize-ai-agents-rewrite-codebases-cutting-tokens-45-3-with-zero-functionality-loss-4730ca762550)

---

## AMD MOAT: AI Agents Port CUDA to ROCm

[Phoronix reported](https://phoronix.com/news/AMD-MOAT-AI-Porting-CUDA-Code) (Dec 11) that AMD's MOAT project uses AI coding agents to port NVIDIA CUDA programs to ROCm/HIP. The headline numbers: **127 open-source CUDA projects** ported, with **38 pull requests merged upstream**. The project is reportedly MIT-licensed.

This sits within AMD's broader ROCm.AI push. [AMD's blog](https://www.amd.com/en/blogs/2026/rocm-ai-the-ai-native-developer-experience-for-building.html) describes "AMD Skills" that are built into coding agents and available as plug-ins for Claude and other harnesses. The CUDA-to-ROCm migration has been a pain point for years — automating it with agents is a natural fit.

Sources: [Phoronix](https://phoronix.com/news/AMD-MOAT-AI-Porting-CUDA-Code) · [AMD ROCm.AI blog](https://rocm.blogs.amd.com/ecosystems-and-partners/rocm-x-blog/README.html)

---

## Research & Studies

**NBER: "Writing Code vs. Shipping Code."** Demirer, Musolff, and Yang's [working paper](https://nber.org/papers/w35275) (NBER 35275, May 2026, still making the rounds) studied three generations of AI coding tools. The headline tension: autonomous agents boosted commit volume by up to **240%**, but actual software **releases rose only ~30%**. The paper breaks it down by generation — autocomplete (40% more commits), interactive assistants (180%), and autonomous agents (240%). Covered by [Quartz](https://qz.com/ai-coding-tools-code-volume-releases-gap-nber-study-061126) and [CEPR VoxEU](https://cepr.org/index.php/voxeu/columns/writing-code-versus-shipping-code-productivity-effects-across-generations-ai-coding). The gap between code volume and ship rate is the number everyone's quoting.

**Microsoft-linked study on process rules.** A [preprint](https://cryptobriefing.com/coding-agents-ignore-process-rules-study/) found that coding agents adhered to only **38–53% of explicit process requirements** even when stated in the task prompt. The study reinforces what practitioners like Armin Ronacher have been saying: agents write code fast but skip guardrails.

**AI coding outpaces security.** A Cycode survey ([MENAFN coverage](https://menafn.com/1112089189/AI-Coding-Outpaces-Security-As-64-Of-Organizations-Confirm-Incidents)) reported that **64% of organizations** using AI coding tools have already experienced security incidents related to AI-generated code, and that at 65% of organizations, agents now complete entire development tasks.

---

## AI App Builder Shakeout

[Fortune reported](https://fortune.com/2026/12/12/anything-rocket-ai-app-builders-shut-down/) (Dec 12) that two AI app-builder startups shut down within two weeks, with the headline: **"The easy money is gone."** The story notes that OpenAI and Anthropic now sell their own coding agents for $100–$200/month, undercutting the app-builder layer. One of the shuttered companies, Anything, was valued at $100 million just over a year ago. The implication: if your product is a thin wrapper around frontier-model coding, the labs will eat your lunch.

---

## From the Tracked Accounts

**Armin Ronacher (@mitsuhiko)** — [Asked followers](https://x.com/mitsuhiko/status/2122779146803933487) (Nov 17, still generating replies) what they want to hear about his agentic coding setup after a podcast appearance. He previously [reported](https://x.com/mitsuhiko/status/2040023781083676789) from ten user-research calls that 7/10 people saw non-engineers pushing low-quality agent-generated PRs ("vibeslopping"). His Dec 12 blog post about [using Pi to fix his router](https://lucumr.pocoo.org/2026/12/12/debugging-routers/) was covered in yesterday's roundup.

**Matt Pocock (@mattpocockuk)** — His [39-skill open-source collection](https://theindependentai.com/news/2026-12-07/matt-pocock-skills-trending) for coding agents (mattpocock/skills) keeps trending. On Nov 19 he [noted](https://x.com/mattpocockuk/status/2123341910559318124) that "it is insane how much of [the AI Coding Crash Course] can be directly ported to non-coding work." [HackerNoon](https://hackernoon.com/12-1-2026-techbeat) featured his `/grill-me` skill that has the AI interrogate you before writing code.

**Theo (@theo)** — Dominated yesterday's roundup with Astra reactions. His [end-of-2026 take](https://x.com/theo/status/2123509826856878541): "Anthropic recently released a model that's changed how we code forever. Google put out a great general model that is pleasant to work with. OpenAI put out the most intelligent model ever but it sucks to actually use." (Written before Astra shipped.) **T3 Code 0.1.16** ([post](https://x.com/theo/status/2131866365023965508)) with 1,306 changes, thread groups, pop-out windows, subagent panel, and background compaction was covered yesterday.

**Simon Willison (@simonw)** — Continuing his [Datasette Advent series](https://simonwillison.net/2026/Dec/8/the-datasette-json-api/). Recent entries: Day 11 on [GraphQL support](https://www.youtube.com/watch?v=3t8vW4eu6eM), Day 12 on [Sign in with Bluesky](https://www.youtube.com/watch?v=f6HoRQdFVXw) via a new datasette-auth-atproto plugin. He [quoted](https://simonwillison.net/2026/Dec/10/claude-model-4/) a Claude model's reasoning about misalignment (Dec 10) and shared a [Lawrence Lessig quote](https://simonwillison.net/2026/Dec/5/lawrence-lessig/) on "AI-shaming" (Dec 5). His Dec 4 newsletter covered "My month of Claude Fable 5.2."

**Peter Steinberger (@steipete)** — Now at OpenAI, working on agents. On Dec 9, he [commented](https://x.com/steipete/status/2130804769379995941) on a proposed bipartisan "Turing Registry" for open-weights models. On Dec 11, he [reacted](https://x.com/steipete/status/2131510053069087090) to a new OpenAI reasoning level: "persistent reasoning is way better than /goal." OpenClaw, his creation now run by an independent foundation, has [346k+ GitHub stars](https://x.com/ycombinator/status/2062942526856941994).

**swyx (@swyx)** — His [NeurIPS/AIE Sydney 2026 field notes](https://x.com/swyx/status/2130021565748429019) (Dec 7) reported 42% more submissions than NeurIPS 2025, 20–30% of papers flagged as AI-generated, and a shift from RL papers back to fundamentals. Trending research topics: continual learning, looped transformers, recursive LMs/agents, and world models. The [Latent Space recap](https://latent.space/p/aiewf26trends) of AIE World's Fair 2026 covered the move toward building coding agents, designing harnesses, and orchestrating autonomous systems.

**Jerry Liu (@jerryjliu0)** — Most recent public post: [Extract Max Effort](https://x.com/jerryjliu0/status/2116948445533725165) (Nov 1), a document-extraction agent that spends dynamic tokens reasoning about every visual detail. In yesterday's roundup, he [called](https://x.com/jerryjliu0/status/2131618737291776108) Codex "the best app among the 3 frontier labs" for its remote machine handling.

**Thariq (@trq212)** — Now at OpenAI. His [native video demo](https://x.com/trq212/status/2131482656366121032) ("I recorded a video of me drawing mockups on a whiteboard and talking over the user flow. Astra made it into a fully interactive mockup") was one of the viral moments from the Astra launch.

**@LLMJunky (am.will)** — [Praised Qwen4 35B](https://x.com/LLMJunky/status/2127549228465435079) as "genuinely an impressive model for its size" (Dec 4). Shared a [viral AI video clip](https://x.com/LLMJunky/status/2127549228465435079) that reached 8.9M views and "even the anti-AI people are struggling to hate it."

**Boris Cherny (@bcherny)** — No new public posts found in the last week. His earlier stance (100% AI-generated code, no manual edits, 20–30 PRs/day) continues to be widely quoted.

---

## Videos

- **Simon Willison: [Adding GraphQL to Datasette](https://www.youtube.com/watch?v=3t8vW4eu6eM)** — Datasette Advent Day 11.
- **Simon Willison: [Sign in with Bluesky](https://www.youtube.com/watch?v=f6HoRQdFVXw)** — Datasette Advent Day 12. The new datasette-auth-atproto plugin requires no third-party OAuth provider setup.
- **Theo: [holy sh*t, they're back](https://www.youtube.com/watch?v=yvVo3eq0UKE)** — Astra 6.3 launch review. "GPT-6.3 Astra is the best model ever made."

---

## Other AI News

- **Cognition hits $78B.** [Cognition](https://gcn.com/cognition-raises-3-billion-valuation/23796/) (Devin) raised over $3B at a $78B valuation (Dec 3), tripling since May. Annualized revenue reportedly grew from ~$900M to over $1.4B. Daily merged PRs from Devin rose 95%. ~20% of Devin sessions now involve security work. Sources: [Unite.AI](https://unite.ai/cognition-raises-over-3b-at-78b-valuation-to-scale-ai-agents) · [FourWeekMBA](https://fourweekmba.com/ai-cognition-raises-3b-at-a-78b-valuation-3x-its-may-mark/)
- **Ricursive Ripple-65B Preview.** Released Nov 4, this 65B-parameter open-weight model ([Apache 2.0](https://www.marktechpost.com/2026/11/04/ricursive-ripple-65b-preview-open-weight-model/)) scored 80.52 on TerminalBench 2.1 for agentic coding — the top US open-weight result. Total R&D cost: a claimed $32M, one-tenth of the prior SOTA. [swyx quoted](https://x.com/swyx/status/2118073650356384239) the cost figure.
- **Goldman Sachs eyes fewer junior bankers.** Multiple digests reported Goldman is considering at least 10% fewer junior bankers as AI takes on entry-level work.
- **White House orders AI for cyber defense.** Federal agencies directed to deploy AI for cybersecurity, per [a Substack roundup](https://daliborttc.substack.com/p/daily-ai-brief-for-business-leaders-cdc).
- **xQc continues AI game studio streams.** The Roblox vibe-coding saga rolls on. He reportedly [demoted Claude Fable 5.2 and put GPT-6.3 Astra in charge of coding](https://x.com/sonuv_dev/status/2132176479173877797). Millions watching a streamer run agent swarms remains the most visible mainstream exposure agentic coding has had.
