---
title: "OpenAI & Anthropic Confirm Crypto Weaknesses, Thariq Lands at OpenAI, AWS Ships Project C2"
date: "2026-12-06"
summary: "The post-quantum story moved from Friday's hoax to a real joint statement: **OpenAI and Anthropic confirmed their models found mathematical weaknesses in widely used cryptography** while testing unreleased models. They say NIST's post-quantum standards are unaffected and there is no immediate public threat, but both are pulling their own PQC migration forward to H1 2027. The statement hit #1 on HN (882 points). Meanwhile **Thariq Shihipar officially joined OpenAI's Codex team**, completing the highest-profile Claude Code departure. Simon Willison shared a Lawrence Lessig quote on AI shaming and continued his Datasette Advent calendar. AWS's **Project C2** pairs LLMs with automated reasoning to find concurrency bugs — 800 found across 22 open-source projects so far. Also: Mistral Vibe trending on HN, Cognition's $3B raise still reverberating, and the LessWrong post 'Anthropic is not living up to its ideals' hit HN's front page."
tags:
  - Post-Quantum Cryptography
  - Talent Moves
  - Agentic Coding & Harnesses
  - Simon Willison's Corner
  - Agents in the Wild
  - Other AI News
---

# AI Roundup — December 6, 2026

## Post-Quantum Cryptography: From Hoax to Joint Statement

**The labs confirm it.** One day after [the P=BQP hoax and Schneier's "reliable source" post](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html) dominated HN, OpenAI and Anthropic published a [joint statement on recent advances in cryptography](https://openai.com/index/joint-statement-recent-advances-cryptography/) ([Anthropic's copy](https://www.anthropic.com/news/joint-statement-cryptography)). The key claims: researchers at both companies separately found "mathematical weaknesses in some of the cryptography that protects the internet" while testing unreleased models. They say NIST's post-quantum standards are unaffected, there is no immediate public threat, and the findings are unrelated to Anthropic's lattice papers from earlier in the week. Both are pulling their own post-quantum migration to H1 2027 and tightening safeguards to keep models from developing new attacks on widely used cryptography. The statement hit [#1 on HN](https://trendoday.com/hacker-news/story/50775641-joint-statement-from-anthropic-and-openai-on-recent) (882 points, 649 comments).

**What they didn't say.** The statement names no affected algorithms, severity levels, or methods. [Gizmodo](https://gizmodo.com/openai-and-anthropic-are-vagueposting-about-cryptography-again-2000849464) called it "vagueposting about cryptography again." The earlier [December 2 industry statement](https://x.com/OpenAI/status/2128337212819357795) — signed by Amazon, Apple, Cloudflare, Google, Microsoft, OpenAI, Oracle, and Anthropic — urged organizations to move to NIST PQC algorithms but said nothing about new discoveries. Friday's statement is the first time the labs confirmed their models found something new.

**Meanwhile, the hoax aftermath.** [LLMJunky replied to Shkreli](https://x.com/LLMJunky/status/2129014917122396597): "I hope you get sued over this incredibly irresponsible tweet." A community note now sits on the original post citing OpenAI's Dan Roberts. [Armin Ronacher](https://x.com/mitsuhiko/status/2129002152215330989) had the best quip: "bitcoin needs some high velocity vibecoding!"

## Talent Moves

**Thariq lands at OpenAI.** [Thariq Shihipar](https://x.com/trq212/status/2113844051938054167) — who built AskUserQuestion and was the public face of Claude Code — [officially joined OpenAI's Codex team](https://cosignwatch.substack.com/p/why-everyone-is-talking-about-thariq). He announced it on X around November 25 to over 1 million views, naming five new colleagues including Cat Wu and Andrew Ambrosino. He had left Anthropic on October 24 after more than a year on Claude Code. His [Latent Space interview with swyx](https://www.youtube.com/watch?v=Qe9d9dWyED0) dropped the same week — the clip everyone's sharing is about "why so many cracked pretraining and RL leads used to be guild leaders." A [BestHub piece](https://www.besthub.dev/articles/anthropic-s-claude-code-leaders-join-openai-s-codex-team-days-after-ipo-248148b41e1e) frames it as part of a broader exodus of Claude Code leadership to OpenAI.

**Thariq's recent take.** His [most recent X post](https://x.com/trq212/status/2127804889002566007) (~Dec 3) reflects on building with AI: "You can have an idea, but until you sit down to actually tease it apart and understand the tensions in that idea and how different audiences want different things, you don't really understand what you're making." He also [warned against agent mania](https://x.com/trq212/status/2115937378674372783): "There's 100% a kind of mania you can get into with coding agents, where it feels like you're getting a lot done and working all the time but nothing is really happening."

## Agentic Coding & Harnesses

**AWS Project C2.** Announced at re:Invent and covered extensively this week, [Project C2](https://aboutamazon.com/news/aws/aws-project-c2-finds-bugs-ai-models-miss) pairs LLMs with automated reasoning (formal methods / mathematical proof) to find rare concurrency and distributed-systems bugs that pure AI misses. AWS says it found [over 800 bugs across 22 open-source projects](https://www.eweek.com/news/aws-project-c2-bug-finder/) and shared fixes with maintainers. The workflow: the system writes a test to reproduce the bug before proving a potential fix. Currently limited to select customers. The [re:Invent talk](https://builder.aws.com/content/3MrImwmD67DxmdPJOZ73a7PBl2B/aws-reinvent-2026bigger-models-wont-catch-the-one-in-a-million-bug-how-project-c2-pairs-llms-with-mathematical-proof) is titled "Bigger Models Won't Catch the One-in-a-Million Bug."

**Agentic coding governance.** At re:Invent, Coder's president [argued](https://siliconangle.com/2026/12/04/agentic-coding-outruns-processes-meant-govern-it-awsreinvent/) that "agentic coding is outpacing the enterprise processes meant to govern it" and that governance must sit in a layer agents can't touch.

**AI coding agents over-engineer.** An [Amazon study on arXiv](https://i10x.ai/news/ai-coding-agents-over-engineering-minimal-change-prompt-study) (Dec 2) measured unrequested code from coding agents across 14 models. Adding a three-sentence system prompt ("make the minimal change needed") shrank patches by ~40%, though the effect on success varied by model family.

**Mistral Vibe trending on HN.** Mistral's [coding agent](https://mistral.ai/products/vibe/code/) hit [#2 on HN](https://trendoday.com/hacker-news/story/50774578-mistral-vibe-the-coding-agent-for-chonky-codebases) on Friday. It's pitched as "the coding agent for chonky codebases" — an open-source CLI tool built on Mistral Medium 3.5 that can run locally or in the cloud. Sessions can be "teleported" from local CLI to cloud, and it supports custom subagents and slash-command skills.

**Cognition's $3B round reverberates.** [Cognition raised over $3B at a $78B valuation](https://cognition.com/blog/cognition-at-78b) (announced Dec 3), led by Founders Fund, General Catalyst, Lightspeed, Khosla Ventures, and Avenir. Run rate reportedly rose from ~$900M in September to over $1.4B. This is their third raise of 2026 — total funding this year exceeds $6B. Plans include expanding Devin's cybersecurity capabilities.

## Simon Willison's Corner

**Lessig on AI shaming.** Simon [shared a quote](https://simonwillison.net/2026/Dec/5/lawrence-lessig/) from Lawrence Lessig's essay "Against AI-shaming," which argues that ordinary people shouldn't be shamed for using AI tools when the powerful use staff and ghostwriters without stigma. Lessig draws limits around learning — students need to build core skills before leaning on AI — but says content quality matters more than process disclosure.

**Datasette Advent calendar.** Simon is running a [December advent calendar of short Datasette videos](https://simonwillison.net/), one per day until Christmas. Day 4 covered [Datasette in WebAssembly via Datasette Lite](https://www.youtube.com/watch?v=NbAp4H3FQms) — running the full server-side app in the browser through Pyodide, with his [Squirrel Census map](https://x.com/simonw/status/2129040464829698437) as the demo. The Talk Python appearance (Dec 4) covered Datasette Lite, Datasette Agent, and his take on Python 3.15 backward compatibility.

**ty 1.0.** Simon [linked](https://simonwillison.net/2026/Dec/1/ty/) Astral's type checker ty reaching its stable 1.0 release — the Rust-based Python type checker from the makers of Ruff and uv.

## Agents in the Wild

**Boris Cherny: Agent Skills goes to the Agentic AI Foundation.** Anthropic's [Boris Cherny](https://x.com/bcherny/status/2113333859907747871) announced that Agent Skills — which started as an experiment in Claude Code — has been [donated to the Agentic AI Foundation](https://claude.com/changelog/agent-skills-agentic-ai-foundation) under the Linux Foundation, alongside MCP. Over 70 agent platforms have integrated the standard. He also announced that [MCP servers can now ship with their own skills](https://x.com/bcherny/status/2125292098165612585), so Claude Code knows how to use them out of the box.

**Claude Ship beta.** Cherny [launched Claude Ship](https://x.com/bcherny/status/2124961485801836573) for Team and Enterprise — it lets Claude review PRs, work on fixes, and approve the ones a team's policy allows. "A year ago we launched Opus 4.5, the first model to write 100% of my code."

**OpenClaw v2026.12.1.** Peter Steinberger's ([steipete](https://github.com/steipete)) OpenClaw [shipped v2026.12.1](https://docs.openclaw.ai/releases/2026.12.1) with update reliability fixes and a beta (v2026.12.6) adding role-based session sharing, redesigned iPhone chat, and cross-app inbox notifications. Y Combinator [called OpenClaw](https://x.com/ycombinator/status/2086925972369269105) "one of the biggest open source AI projects in the world, with nearly 3,000 contributors."

**LLMJunky on the Everhalls.** The [Everhalls](https://top5apps.ai/news/what-is-the-everhalls-glumlot-how-was-it-made-ai-short-film-the-fold-how-to/) — a 2-minute AI short by GLUMLOT (Dev Walker) that looks like a lost 1970s sci-fi film — went viral. [LLMJunky shared it](https://x.com/LLMJunky/status/2127549228465435079), saying "visually, this is cool looking" but adding it's "just not interesting to me and never will be because no person made its creative decisions." He also noted that [Qwen4 35B only has 3.8B active parameters](https://x.com/LLMJunky) and is "genuinely an impressive model for its size."

## Videos & Podcasts

- **[Thariq and swyx on Latent Space](https://www.youtube.com/watch?v=Qe9d9dWyED0)** — Thariq's clip on "guild leaders to RL leads" and lessons from building Claude Code.
- **[Datasette in WebAssembly (Advent Day 4)](https://www.youtube.com/watch?v=NbAp4H3FQms)** — Simon Willison runs the full Datasette server in the browser via Pyodide.
- **[Inside Ode with Anthropic's $1.5B AI Services Bet](https://youtu.be/KpqDOP3YoTo)** — Latent Space's FDE show on Ode's outcome-based pricing and AI code modernization.

## Other AI News

- **"Anthropic is not living up to its ideals."** A [LessWrong post](https://lesswrong.com/posts/Drj97tmuiWF3e9Xya/anthropic-is-not-living-up-to-its-ideals) hit [HN's front page](https://trendoday.com/hacker-news/story/50777628-anthropic-is-not-living-up-to-its-ideals) (#2 at peak). The post argues that Anthropic drifted from its safety commitments under commercial pressure. A related EA Forum post says the company "lobbied against strong regulation." Zvi Mowshowitz: Anthropic "broke promises that people relied upon, making future trust and coordination harder."
- **Walmart AI shopping agents.** Walmart announced customers can authorize AI agents to make purchases, with configurable spending limits.
- **Salesforce Agent Identity & Memory.** Agents get their own credentials instead of operating through an employee's login.
- **YouTube excludes AI music from payouts.** Fully AI-generated tracks will be excluded from music subscription revenue.
- **Jensen Huang on the inference shift.** At GTC 2026, Huang said AI investment is moving from training to inference and put AI chip revenue opportunity at $1T+ through 2027. Token prices have fallen ~60% since May, but GPU rental prices keep rising because demand outpaces capacity.
- **Microsoft MAI Transcribe 2.5.** Speech recognition model covering 65 languages.
- **Amazon Chronos-3.** A forecasting model that can incorporate written context alongside time-series data.

---

*Note: This roundup was compiled via web search. Direct access to X/Twitter and several blog domains was unavailable from the cloud environment, so some items rely on search engine snippets and third-party aggregators rather than primary sources. Dates and quotes should be verified against the linked originals where possible.*
