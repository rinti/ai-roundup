---
title: "Cherny's Claude Code Tips for 2027, the #DeClaude Backlash, Karpathy Rebuilds from Zero & Mistral's Vibe Breach"
date: "2026-12-29"
summary: "Boris Cherny, the creator of Claude Code, posted a 12-tip thread on how his workflow has changed in a year — highlights include deleting your CLAUDE.md and starting fresh, running everything via cloud Projects, and giving Claude a target number. The **#DeClaude** movement hit ~4,200 posts as developers protested Anthropic's pretraining research restrictions on Opus. **Karpathy** livestreamed a 2-hour from-scratch AI setup rebuild arguing prompting is going away. **Mistral** disclosed that an intruder accessed some Vibe coding workspaces in early November. **Thariq** says prompting tips expire within months because models learn to do it themselves. **Simon Willison** covered Claude 5.6, LLM UI smells, and released llm-anthropic 0.32. **Theo** shipped T3 Code 0.1.18 with Wrapped 2026 and native Copilot. **swyx** published an AI Systems Engineering essay at NeurIPS Sydney. And **Jerry Liu** released BackOfficeBench showing frontier models pass 0-10% of full document-work sequences."
tags:
  - Claude Code & Workflow
  - "#DeClaude & Anthropic Backlash"
  - Karpathy's Setup Rebuild
  - Coding Agents & Harnesses
  - Models & Releases
  - Security
  - Tools & Projects
---

# AI Roundup — December 29, 2026

## Claude Code & Workflow

**Boris Cherny shared how he uses Claude Code now, one year after creating it** ([thread](https://x.com/bcherny/status/2135821781680509089), ~748K views). The December 23 thread drew almost 10 million views in a day and spawned several tip roundups. Key changes from his original workflow:

- **Start by deleting your CLAUDE.md** and other scaffolding. Turn off graph MCPs. Add rules back only where Claude repeats mistakes — not preemptively.
- **Run everything via Projects** in the cloud, with auto mode on and scheduled routines handling weekly maintenance.
- **Give Claude a target number** and keep iterating until it hits it, rather than accepting the first result.
- **Claude Duet** (ranked #3 in [Miles Deutscher's summary](https://x.com/milesdeutscher/status/2136990205148340353)) — pairing with Claude rather than delegating entirely.

A [follow-up post](https://x.com/bcherny/status/2136592312230875518) on December 25 reflected on the tension between building for problems future models will solve versus spending time on problems too easy for current ones.

He also said Claude now writes "nearly 100% of the code merged at Anthropic," and that one product engineer ships what used to take 10 to 100 engineers. These are secondhand claims via third-party summaries — treat accordingly.

**Thariq says prompting tips expire within months** ([post](https://x.com/trq212/status/2137326363421872508)). The former Claude Code team member (now at OpenAI) says models learn to do what tips taught, so advice has a short shelf life. Verification was the big tip not long ago, and "they basically do the verification themselves" now. His broader argument: invest in context and simple skills rather than elaborate prompts.

## #DeClaude & Anthropic Backlash

**Developer sentiment toward Anthropic hit a new low** ([FourWeekMBA](https://fourweekmba.com/what-is-declaude/), [CryptoBriefing](https://cryptobriefing.com/developers-cancel-claude-declaude-movement/), [Latent Space](https://latent.space/p/ainews-declaude)). The #DeClaude movement grew to ~4,200 original posts between December 19-21 after Anthropic announced Opus would refuse requests tied to LLM pretraining research.

- **The grievance:** Anthropic's internal research models don't face the same restrictions. Developers see this as "pulling up the ladder."
- **Notable voices:** EXO Labs co-founder Alex Cheema called it "terrible" and "misanthropic." Some developers launched licenses that would exclude Anthropic employees.
- **Context:** FourWeekMBA notes the count includes memecoin spam and posts about an unrelated French football executive named Declaude.
- **The other side:** David Sacks publicly rejected the movement. Anthropic's stated rationale is safety.

This happened alongside two other Anthropic controversies covered in [yesterday's roundup](2026-12-28-claude-desktop-hidden-device-check-license-to-kill-ronacher-was-wrong-gemini-crypto-block.md): the Umber Finch device-inspection module in Claude Desktop, and an employee's deleted post about Claude being "allowed to kill."

## Karpathy's Setup Rebuild

**Karpathy livestreamed a 2-hour from-scratch AI setup rebuild** ([coverage](https://x.com/0xkichiro/status/2132892190372254116), [AGI Hunt](https://agihunt.info/en/p/1a29cea3f17d103c59283cee9ad), [AI Builder Club](https://www.aibuilderclub.com/blog/karpathy-agents-md-framework)). The ~124-minute, no-slides session argued "prompting is going away" and built the stack live:

- **Framework:** Prompts -> Agents -> Loops -> Graphs. A loop keeps one agent running until the job is done; a graph decides which agents exist and what each passes to the next.
- **Key claim:** Delete everything, keep the graph.
- **Context:** Karpathy joined Anthropic in May 2026 to lead pretraining research. Earlier this year he said coding agents "basically didn't work before December [2025]" ([original post](https://x.com/karpathy/status/2026731645169185220)).

The primary video/post hasn't been independently verified — most coverage comes from third-party reposts and blogs.

## Coding Agents & Harnesses

**swyx published "The Case for AI Systems Engineering"** at NeurIPS/AI Engineer Sydney ([summary](https://mindpattern.ai/s/2026-12-07-swyx-proposes-four-bounds-for-diagnosing-why-an-agent-fails-and-warns-that-flooding-a), [AGI Hunt](https://agihunt.info/en/p/1a25225b754b3fcafa95da40f11)). The essay proposes four bounds on why agents fail: intelligence, efficiency (cost/time), context, and throughput (GPU/rate limits). He applies Goldratt's Theory of Constraints and Little's Law to AI-generated work, warning that flooding a capped review step with PRs makes cycle time worse, not better.

**Theo shipped T3 Code 0.1.18** ([release notes](https://xerj.org/science/t3-code-v0-1-18-release), [X post](https://x.com/theo/status/2133859373357346824)). The December 26 release adds:

- **Wrapped 2026** — a year-in-review recap of your coding agent usage
- **Native GitHub Copilot** provider support
- **Tray mode** for Windows and Linux (beta)
- 390+ performance improvements and reduced RAM/CPU usage

Theo also said "2026 will be remembered as the year we stopped reading code" ([post](https://x.com/theo/status/2132299041488949516)) and noted Antigravity is now more popular than Codex in T3 Code usage.

**Thariq on agents and creativity** ([post](https://x.com/trq212/status/2133367730829152601)). Now at OpenAI after leaving Anthropic in October, he argues the goal of agents shouldn't be to automate creativity but to enable entirely new creative processes — music, 2D art, animation, video. "It doesn't have to be slop, bring your taste."

**Peter Steinberger's OpenClaw** continues to evolve. Steinberger joined OpenAI in February 2026, and OpenClaw moved to an independent foundation. The team moved from individual local coding setups to a shared agent (team.openclaw.ai) that knows what everyone's working on and orchestrates it all ([post](https://x.com/steipete/status/2094290652649636173)). His philosophy: avoid heavy abstractions like RAG and subagents — just talk to it.

## Models & Releases

**Claude 5.6 Opus and Sonnet launched December 21** ([Anthropic](https://www.anthropic.com/claude-opus-5-6), [changelog](https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6)). Same pricing as predecessors ($4/$20M tokens for Opus, $2/$10M for Sonnet). Key details:

- 1M token context, 128K max output for both
- 256 strict tools limit for Opus 5.6 (up from 20 on 5.5)
- Sonnet 5.6 is now the default on Claude Free
- Safety: Anthropic held back Opus 5.6 to add protections after it met a biology-risk threshold

Simon Willison [covered the release](https://simonwillison.net/2026/Dec/21/claude-5-6/) and released [llm-anthropic 0.32](https://simonwillison.net/2026/Dec/22/llm-anthropic/) adding both models to his LLM CLI tool.

**BackOfficeBench from LlamaIndex** ([Jerry Liu's post](https://x.com/jerryjliu0/status/2132881442778796503)). A benchmark for long-horizon, document-intensive back-office work. Best frontier models (Astra 6.3, Fable 5.2, Gemini Neon) have a 0-10% full-sequence pass rate. Astra 6.3 tops the leaderboard at 56% of individual days passed.

**Senior SWE-bench** caps frontier coding agents at 34.6% overall ([coverage](https://wpnews.pro/news/senior-swe-bench-caps-frontier-ai-coding-agents-at-34-6-overall-score)). The study tested 46 configurations and found functional correctness (60.7%) and code quality rankings diverge significantly.

**Open-weight roundup for December:**

- **Qwen4-35B-A3B** — Alibaba's MoE model activating ~3B parameters per token, Apache 2.0, released December 3-4
- **Three models a day** — SemiAnalysis counted 228 AI model releases this quarter, up from 118 last quarter

## Security

**Mistral disclosed a Vibe workspace breach** ([ActuIA](https://www.actuia.com/en/news/mistral-ai-warns-some-vibe-users-of-an-intrusion-in-early-november/), [Mistral advisory](https://docs.mistral.ai/resources/security-advisories/MAI-2026-003)). An intruder accessed a limited number of Vibe's temporary coding workspaces created on November 3-4. Exposed data could include source code, uploaded files, session histories, and GitHub tokens. Users notified on December 24. Mistral could not establish what was copied.

**GPT-6.3 Astra reconstructing shredded documents went viral** ([HackerNoon analysis](https://hackernoon.com/can-openais-gpt-63-astra-really-reconstruct-shredded-documents-we-weighed-every-claim), [Atlas Cloud](https://www.atlascloud.ai/blog/tips/gpt-6.3-astra-shredded-documents)). Developer Thijs Simonian posted a December 15 video showing the model reassembling four cross-cut shredded documents from a single overhead scan in ~20 minutes. The result is self-reported from one run — exact inputs and side-by-side comparisons remain unavailable. [LLMJunky shared it](https://x.com/LLMJunky/status/2132934106677944455) calling it "completely insane."

## Tools & Projects

**Simon Willison's December blog highlights** ([archive](https://simonwillison.net/2026/Dec/)):

- [LLM UI Smells & How to Avoid Them](https://simonwillison.net/2026/Dec/7/llm-ui-smells/) — recurring design habits in AI-generated UI
- [datasette-llm](https://simonwillison.net/2026/Dec/5/datasette-llm/) — makes LLM commands available inside Datasette
- Asked whether the year would end with Gemini 4 Neon, Fable 5.2, and GPT-6.3 Astra or if labs had one more release ([post](https://x.com/simonw/status/2131562604263014586)) — Claude 5.6 answered that question

**OpenAI Skydive launched December 14** ([TechCrunch](https://techcrunch.com/2026/12/14/openais-skydive-offers-high-speed-voice-controlled-computer-use/)). A new mode in the ChatGPT desktop app that lets you control your computer by voice. Built on the Sky acquisition. Pro/Business plans only, with the fastest setting limited to the $500/month Pro tier. OpenAI says it doesn't retain screen images, video, or microphone audio.

**Armin Ronacher's year-end reflection** ([Endings and Beginnings](https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings/)). The Flask creator admits he was wrong about models having peaked, says slow tools (not people) are the bottleneck now, and asks experienced open-source people who've opted out to come back — "exactly the voices that are missing the most."

**Matt Pocock** noted the AI Coding Crash Course material ports directly to non-coding work ([post](https://x.com/mattpocockuk/status/2123341910559318124)) and that his AI Coding newsletter is growing at ~1,000 followers per day.
