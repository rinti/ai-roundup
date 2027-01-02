---
title: "Year-in-Review Posts Drop: Software Singularity, Agents Don't Hallucinate, and the Compaction Wars"
date: "2027-01-02"
summary: "The holiday break produced a wave of year-in-review posts. **Simon Willison** calls 2026 the year of **tools in a loop** and sorts models into agent-class, goal-class and imagination-class tiers. **Armin Ronacher** argues that **agents don't hallucinate** — in a loop, wrong guesses are just wasted tokens, not blockers. **Boris Cherny** (Claude Code creator) declares a **software singularity** — building software is now faster than planning it, and Claude writes nearly all code merged at Anthropic. **swyx** says input-blocking compaction is an **antipattern that needs to die in 2027**. **Theo** shipped **t3os**, a headless Ubuntu for coding agents that claims 70% fewer tool errors than macOS. Also: New York's RAISE Act takes effect, the compaction debate heats up, and Sebastian Raschka's State of LLMs 2026."
tags:
  - Year-in-Review Posts
  - Agentic Coding
  - The Compaction Debate
  - Models & Industry
  - Regulation
  - Videos & Talks
---

# AI Roundup — January 2, 2027

The new year brought a flood of year-in-review posts. Several of the accounts on the watchlist published substantial retrospectives over the holiday, and a few threads are still going.

## Year-in-Review Posts

**Simon Willison: 2026 in LLMs — The Year of Tools in a Loop** ([blog post](https://simonwillison.net/2027/Jan/1/2026-in-llms/)). Willison's fourth annual LLM review is the one to bookmark. His central thesis: the defining capability of 2026 was agents running tools in a loop toward a goal.

- He sorts models into three tiers: **agent-class** (reliably drive coding harnesses, ~November 2025), **goal-class** (brute-force a goal with the right tools, ~June 2026), and **imagination-class** (can build almost any software you can describe, late 2026).
- Code proved to be the most valuable LLM application. Open-weight models trail closed frontier models by about 3–6 months.
- He sees a weak form of recursive self-improvement already underway.
- Business figures: Anthropic's run-rate revenue went from $1B (Jan 2025) to $9B (Jan 2026) to $81B (Oct 2026). He also references Anthropic's trillion-dollar IPO.
- Other topics: agent swarms, security (vulnerability reports surged), mathematics, and game development.

Found via: [aiweekly.co](https://aiweekly.co/alerts/willison-2026-was-the-year-llm-agents-ran-tools-in-a-loop), [news.lavx.hu](https://news.lavx.hu/article/simon-willison-s-2026-llm-review-agents-code-and-a-trillion-dollar-ipo), [ai-tldr.dev](https://ai-tldr.dev/releases/simon-willison-2026-in-llms/)

---

**Armin Ronacher: Agents Don't Hallucinate** ([blog post](https://lucumr.pocoo.org/2027/1/1/agents-dont-hallucinate/)). Also published January 1. Ronacher (Flask creator, @mitsuhiko) argues that the "LLMs are bad at X" framing is overstated.

- **Core argument:** In an agent loop, a wrong guess just costs tokens — as long as something pushes back (a compiler, a test, a linter), the agent recovers. Hallucinations aren't blockers, they're wasted compute.
- **Experiment:** He gave a model only a compiler for a novel language and asked it to write documentation. The agent inspected the binary, tried sample programs, used compiler errors to infer behavior, and produced preliminary docs in about five minutes.
- **Broader claim:** "LLMs are good at everything that lends itself to in-context learning." Error messages reveal capabilities step by step, which also lets agents probe closed systems from outside.
- Topped the Lobste.rs discussion on January 2.

Found via: [protocol.supply](https://protocol.supply/@content/web/web/2027-01-01-ronacher-agents-dont-hallucinate), [hn.today](https://hn.today/s/agents-dont-hallucinate-51153991), [GitHub hitchhiker's guide issue](https://github.com/steveash/hitchhikers-guide-to-ai-native-engineering/issues/5981)

---

**Boris Cherny: We Are Entering the Software Singularity** ([the-decoder.com summary](https://the-decoder.com/claude-code-creator-boris-cherny-says-the-software-singularity-has-arrived/)). Published around December 21–22 on Cherny's personal blog, still widely discussed.

- **The claim:** The point where building software is faster than planning it has arrived. Cherny calls it "a narrower idea than the singularity" associated with Good, Vinge, Kurzweil and Hanson.
- Claude's share of code merged at Anthropic rose from single digits (Feb 2025) to **nearly 100%**. Cherny says he hasn't written a line of code by hand in over a year.
- The Claude Code roadmap shrank from 4–6 months, to 2–3, to 1, to "there isn't a long one."
- **Honest failure:** In March he shipped a bug that made Claude forgetful for two weeks — it passed every human and automated check.
- His current workflow: 95% of work done in Projects, where one Claude hands jobs to other Claudes in the cloud. He runs 5 Claudes in parallel in his terminal.
- Princeton's Ofir Press reportedly drew a rebuttal. Cherny discussed it on a Lex Fridman podcast.

Found via: [the-decoder.com](https://the-decoder.com/claude-code-creator-boris-cherny-says-the-software-singularity-has-arrived/), [superpowerdaily.com](https://superpowerdaily.com/posts/boris-cherny-says-claude-code-writes-nearly-all-code-merged-at-anthropic), [clashreport.com](https://clashreport.com/world/articles/claude-writes-nearly-100-of-anthropic-s-merged-code-claude-code-creator-says-8meptoqbr9i)

## Agentic Coding

**swyx: Compaction is an antipattern that needs to die in 2027** ([tweet](https://x.com/swyx/status/2138042198377803999)). swyx argued that input-blocking compaction — where long-running agents summarize and discard their earlier context — is holding back real-time intelligence. He called it "an embarrassment that Codex/ClaudeCode/etc still have it."

This plugs into a broader debate that's been heating up:

- **The problem:** Summaries keep facts but lose the agent's sense of position in a task. An arXiv study ([2608.06503](https://arxiv.org/abs/2608.06503)) found that compacted agents couldn't tell when their work was done.
- **The "just stop compacting" camp:** One Towards AI post describes a team that [stopped compacting entirely](https://pub.towardsai.net/we-stopped-compacting-our-agents-context-f1f6282a5715) and saw improvements.
- **The middle ground:** Ronacher has a Pi plugin that [compacts early](https://x.com/mitsuhiko/status/2138606701733695895), before the cache expires, with "mixed" results. Pi Roam now lets agents [search original messages](https://x.com/T_h_e__V_o_i_d/status/2138747413041193446) from before compaction.
- **The practical problem:** Without compaction, long tasks blow through context windows and token budgets. The real answer is probably selective retrieval, not no compaction.

---

**Theo: t3os — an OS built for AI agents** ([trending on X](https://x.com/i/trending/2136548627912822985), [dev.to](https://dev.to/paullovelace/t3os-is-open-source-a-headless-ubuntu-built-only-for-ai-agents-but-it-is-early-alpha-5b68)). Launched December 25 alongside T3 Code 0.1.18.

- A headless Ubuntu 26.04 Server setup (automated installer + scripts), not a full distro. MIT licensed. Turns a spare PC into a dedicated worker for Claude Code, Codex and T3 Code.
- **Claimed results:** 70%+ fewer tool call errors vs macOS, zero permission errors, up to 2x faster UI task completion, up to 3x more parallel agents.
- **Why Ubuntu:** Theo says he'd pick Nix or CachyOS for himself, but evals pointed to Ubuntu and Bash because that's what models understand best.
- **Warning:** Early alpha. The README says anyone with only one computer should stay away.
- T3 Code 0.1.18 shipped with a 'Wrapped' feature showing yearly agent stats.

Found via: [wpnews.pro](https://wpnews.pro/news/t3os-is-built-to-run-ai-coding-agents), [newsminimalist.com](https://www.newsminimalist.com/articles/t3os-an-os-built-for-ai-agents-cuts-errors-by-70percent-vs-macos-1cd00e2d), [opentools.ai](https://opentools.ai/news/theo-t3os-open-source-ubuntu-os-for-ai-coding-agents)

---

**Peter Steinberger (@steipete): now at OpenAI.** No new January posts found, but for context: the OpenClaw creator joined OpenAI as Agent Lead. He orchestrates 5–10 agents in parallel using Codex, having moved from Claude after hitting rate limits. OpenClaw (214k+ GitHub stars) stays open source.

Found via: [sparkagents.com](https://www.sparkagents.com/research/who-is-peter-steinberger), [alternativeto.net](https://alternativeto.net/news/2026/2/openai-hires-openclaw-creator-peter-steinberger-will-keep-the-ai-agent-open-source)

## Models & Industry

**Sebastian Raschka: The State of LLMs 2026** ([post](https://magazine.sebastianraschka.com/p/the-state-of-llms-2026)). The other must-read year-in-review. Open-weight models are 3–6 months behind closed frontier. Raschka predicts 30–50% of new open models in late 2027 will be "looped" (running the same layers multiple times). Grok 5 already works this way.

**New York's RAISE Act takes effect today** ([aitoolsrecap.com](https://aitoolsrecap.com/Blog/ai-news-january-1-2027)). Requires published safety information for AI systems, significant incidents reported within 72 hours, $1M–$3M penalties.

**2027 will be the year of the AI backlash** ([SiliconANGLE](https://siliconangle.com/2027/01/01/2027-will-be-the-year-of-the-ai-backlash)). An opinion piece arguing the industry is due for a reckoning.

**LLMJunky (@LLMJunky) joined Lambda** as a Developer Relations Engineer (announced ~Dec 29). He compares AI fear to Y2K fear. Posts focus on agentic engineering for beginners and intermediates.

## Videos & Talks

- **AI Engineer Rewind 2026:** [24 hours of the year's best talks](https://www.youtube.com/watch?v=86bbfbOkC_Y), including Mario Zechner on shipping code faster than you understand it.
- **Latent Space year in review:** [Gergely Orosz interviews swyx](https://www.youtube.com/watch?v=yqnEXp6Zsi0), then they look back at 134 episodes. swyx wrote about gathering the top 1,000 AI engineers to preview 2027 at [AI Engineer](https://ai.engineer).
- **Theo's t3os video:** [Explaining "possibly the worst OS ever made"](https://x.com/theo/status/2138742976927142298), built for agents not humans.
- **Thariq (@trq212) Claude Agent SDK workshop:** A [2-hour workshop](https://x.com/trq212/status/2008229496244081070) from AI Engineer on building agents. Argues the agent loop has 3 parts: Gather context → Take action → Verify work.

## Notes

- **Nitter was unreachable** from this environment, so direct X/Twitter profile scraping wasn't possible. Content was gathered via web search and secondary sources.
- **Jerry Liu (@jerryjliu0):** No January 2027 posts found. LlamaIndex recently released ParseBench, the first document OCR benchmark built for AI agents.
- **Matt Pocock (@mattpocockuk):** No January 2027 posts found. His recent work centers on an AI Coding Dictionary (including the term "Software Factory") and a workflow using PRDs → issues → kanban → agent loops. His course on AI coding control is at [aihero.dev](https://aihero.dev).
- **Karpathy (@karpathy):** Quiet. A daily digest lists him as "nothing new" for January 2. His May post about joining Anthropic was deleted on December 22 with no explanation.
