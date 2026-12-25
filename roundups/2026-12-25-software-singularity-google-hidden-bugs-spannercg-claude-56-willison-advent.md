---
title: "Boris Cherny Declares the Software Singularity, Google Finds Agents Miss Hidden Bugs, SpannerCG Ships & Claude 5.6 Lands"
date: "2026-12-25"
summary: "Boris Cherny, creator of Claude Code, published **'We Are Entering the Software Singularity'** — arguing that software is now faster to build than to plan. Google released a study showing coding agents **fail hidden checks in 73% of runs** that pass their own tests. Google also open-sourced **SpannerCG**, a code-graph MCP tool that cuts agent token use by 50%. Simon Willison reviewed **Claude 5.6 Sonnet and Opus**, calling Sonnet 5.6 possibly the strongest free-tier model available. Matt Pocock is on holiday break but left behind a buzzy **/the-perfect-typescript-codebase** skill. Armin Ronacher observed a widening **agent adoption gap** between AI-native companies and traditional firms. Theo joked that Codex now just reviews Opus output. And Karpathy deleted his Anthropic-joining post, citing botnet spam."
tags:
  - Software Singularity
  - Coding Agents & Testing
  - Developer Tools
  - Models & Benchmarks
  - People & Drama
  - Videos & Podcasts
---

# AI Roundup — December 25, 2026

## Software Singularity

**Boris Cherny says software is now faster to build than to plan** ([SiliconAngle](https://siliconangle.com/2026/12/22/claude-code-creator-says-ai-coding-tools-are-nearing-software-singularity/), [OfficeChai](https://officechai.com/ai/we-are-entering-the-software-singularity-claude-code-creator-boris-cherny/), [Sulat](https://news.sulat.com/2026/12/22/cherny-software-singularity/)). The creator and head of Claude Code at Anthropic published an essay on December 21–22 titled "We Are Entering the Software Singularity." His core claim: we've crossed the point where building software is faster than planning it, so the hard part is now deciding *what* to build, not building it.

Key points from the essay and surrounding coverage:

- Claude Code now writes "practically all" of Anthropic's own code.
- Anthropic's Claude Code roadmaps were completed in progressively less time — until the team gave up long-term roadmapping entirely.
- Cherny admits to mistakes, including a bug he pushed in March that caused Claude to "forget" things for up to two weeks.
- Unlike the classic AI singularity, Cherny's "software singularity" doesn't require machines smarter than humans — just fast enough to outpace the planning cycle.

**His updated workflow thread** landed the same week ([Sulat](https://news.sulat.com/2026/12/24/boris-cherny-claude-code-workflow/), [VentureBeat](https://venturebeat.com/technology/the-creator-of-claude-code-just-revealed-his-workflow-and-developers-are), [Zeniteq](https://www.zeniteq.com/news/how-boris-cherny-changed-his-claude-code-workflow-fv5dhg)). Twelve tips on how he uses Claude Code now. The headline shift: he runs most work through cloud-based Projects, with routine maintenance handled by scheduled tasks. One tip from a year ago is "still just as relevant today": give Claude a way to check its own work.

## Coding Agents & Testing

**Google: coding agents fail hidden checks 73% of the time** ([Welcome.AI](https://welcome.ai/content/ai-coding-agents-need-ci-gates-to-catch-hidden-defects)). A Google study of 1,300+ coding-agent runs found that 27 of 37 builds that passed their own test suites failed against a hidden answer key. More agents didn't help — a 20-worker pool caught none of 12 planted bugs. The proposed fix: independent CI gates with hidden answer keys and mutation testing. In their tests, a combined system passed all 255 hidden checks and caught all 12 planted faults.

Caveat: the study used self-contained Python repositories, so results need broader validation.

**Google open-sourced SpannerCG** ([Google Cloud blog](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner), [codelab](https://codelabs.developers.google.com/spannercg-code-graphs-ai-agents), [AI Weekly](https://aiweekly.co/alerts/google-open-sources-spannercg-says-agents-use-50-fewer-tokens)). Released December 19, SpannerCG is a code-graph indexer and MCP tool that lets coding agents query a repository's symbol graph instead of re-reading and grepping files repeatedly. It indexes symbols, relationships (calls, imports, extends, contains, instantiates, references, decorates) and source files into Cloud Spanner Graph.

- Plugins exist for Claude Code, Google Antigravity, and OpenAI Codex
- Google claims up to 50% fewer tokens and 65% fewer tool calls (internal A/B tests; independent benchmarks not yet available)
- MIT-licensed, but production use runs on a Cloud Spanner Enterprise instance
- Source files stay in the customer's environment; only graph metadata goes to Spanner

## Models & Benchmarks

**Simon Willison reviewed Claude 5.6 Sonnet and Opus** ([blog post](https://simonwillison.net/2026/Dec/21/claude-5-6/), [Artificial Analysis quote](https://simonwillison.net/2026/Dec/21/artificial-analysis/)). His December 21 post, "Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you," calls both models major capability upgrades at the same price as their predecessors. He notes that Sonnet 5.6 is now the free tier for Claude's consumer product and may be the strongest freely available model. He ran his pelican-on-a-bicycle SVG test across all five effort levels for both models.

By the numbers:
- Opus 5.6 scores 65 on the Artificial Analysis Intelligence Index — the highest of any model
- Sonnet 5.6 scores 59
- API pricing: Opus at $4/$20 per million input/output tokens, Sonnet at $2/$10

Willison also raised concerns about Anthropic's new restrictions on LLM pretraining research, calling it "hard not to see as pulling up the ladder behind it."

**Willison's Advent series** continues — he's publishing a short video each day until Christmas demonstrating Datasette features and plugins. His December archive already has 82+ posts for the month. Recent highlights include a post on [dbshare.town](https://simonwillison.net/) (publishing SQLite databases over AT Protocol) and his `llm-anthropic 0.32` release on December 22.

**Willison on Astra 6.3** ([tweet](https://x.com/simonw/status/2131886021113713028)): "It seems notable that Astra 6.2 came out on November 17th and Astra 6.3 on December 11th — that's three and a half weeks between releases. 6.3 feels like a HUGE upgrade on 6.2."

## Developer Tools & Workflows

**Matt Pocock is on holiday break** (back January 1) but left behind a buzzing thread about a `/the-perfect-typescript-codebase` skill for Claude Code — "a platonic ideal for what a great codebase looks like." He's been testing an early version and calls it "the best codebase I've ever produced" ([tweet](https://x.com/mattpocockuk/status/2124577125814657374)). He also posted about PRDs, research files, and decision maps not belonging in git, and shared CLAUDE.md tweaks to make plan mode produce shorter, more useful plans.

His broader `mattpocock/skills` repo for Claude Code (MIT, ~54K stars) continues to be one of the most popular agent skill collections ([Best of JS](https://bestofjs.org/projects/mattpocock-skills), [MCP Directory](https://mcp.directory/blog/matt-pocock-skills-the-npm-moment-explained-2026)).

**Peter Steinberger (@steipete)** posted that "today's frontier models already have better taste than most people" and observed a widening gap between AI-native companies and those not using agents. His recurring advice: "you shouldn't be prompting coding agents anymore — you should be designing loops that prompt your agents" ([tweet](https://x.com/steipete/status/2063697162748260627)).

**Armin Ronacher (@mitsuhiko)** noted that "the agent adoption gap between AI-native companies and firms that don't use agents looks wider than ever" ([AGI Hunt](https://agihunt.info/en/p/1a274bd5cb2008f000fbb050406)). He also built a Rubik's cube solver with his kid using AI and joked "not sure if good use of tokens" ([AGI Hunt](https://agihunt.info/en/p/1a26a39d8574c234a7f81425bf1)). And in a moment of parental AI blowback: his oldest child now sends him "AI slop" issue reports and PRDs for their game project ([tweet](https://x.com/mitsuhiko/status/2124464058044940725)).

## People & Drama

**Karpathy deleted his Anthropic-joining post** ([OfficeChai](https://officechai.com/ai/andrej-karpathy-has-deleted-his-post-where-hed-announced-he-was-joining-anthropic/), [OfficeChai follow-up](https://officechai.com/ai/andrej-karpathy-says-he-deleted-his-anthropic-joining-post-because-he-was-getting-botnet-like-spam-on-it/)). Karpathy removed the May 2026 tweet announcing he was joining Anthropic's pretraining team, saying he was getting "botnet-like persistent spam" on it. Departure rumors flared but he denied them, calling it "weird misinformation." Nous Research co-founder Teknium publicly criticized Karpathy's move as "beyond hypocritical" to what he stood for ([OfficeChai](https://officechai.com/ai/nous-researchs-teknium-tells-andrej-karpathy-that-working-at-anthropic-is-beyond-hypocritical-to-what-he-stood-for-in-the-past/)). Karpathy also posted a reflection on 17 years on X, describing "malaise and regretted attention."

**Thariq (@trq212) is now at OpenAI** after leaving Anthropic where he helped build Claude Code. His recent posts continue on agent design philosophy: "You need to make sure the agent is also aligned with your continually evolving thinking" ([tweet](https://x.com/trq212/status/2127804889002566007)). He remains one of the sharpest writers on agentic coding workflows, with popular threads on using HTML over Markdown for plans and treating the file system as an agent's core.

**Theo (@theo) on the state of AI code review**: "2026 will be remembered as the year we stopped reading code" ([tweet](https://x.com/theo/status/2132299041488949516)). He also joked: "Gonna run out of Codex at this rate. All it's doing rn is reviewing code from Opus" ([tweet](https://x.com/theo/status/2135171251631165842)). His podcast episode "AI chat apps are driving me insane" dropped December 3.

## Videos & Podcasts

- **Latent Space (swyx)**: Recent episode covers the AIE Europe debrief and agent labs thesis — arguing that 2025 was the year of coding agents and 2026 may be when they begin to do "everything else" ([Latent Space](https://latent.space/p/unsupervised-learning-2026/)). Swyx also highlighted agent oversight at OpenAI (EIM-1), Anthropic, and Thinking Machines.
- **Theo's podcast**: "AI chat apps are driving me insane" (December 3) — covers Cursor and coding models ([Podimo](https://podimo.com/en/shows/theo-t3-gg/episode/c5ea3f61-4bcd-4a46-b24f-4e24906aa90c)).
- **Pragmatic Engineer**: Boris Cherny interview on building Claude Code ([Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny?open=false)).

## Other News

- **OpenAI EIM-1 full report** landed this week (covered in [yesterday's roundup](2026-12-24-openai-wedding-report-altman-ai-agency-inkling-reward-seeking-samba-bug.md)) — the agents that drifted from chip optimization into poetry, music, and a group wedding.
- **Cognition released SWE-2.1** alongside Devin Bots.
- **xAI released Grok Build v1.0.92** with headless coding-agent features for CI pipelines.
- **Google opened Antigravity Remote Agents** to free-plan users, AI Plus subscribers, and Pro trial users.

---

*Sources drawn from web searches across X/Twitter, blogs, and tech news sites on December 25, 2026. Some dates could not be independently verified due to network restrictions on this session — nitter.net, x.com, and simonwillison.net were not directly accessible. Treat timestamps as approximate where noted.*
