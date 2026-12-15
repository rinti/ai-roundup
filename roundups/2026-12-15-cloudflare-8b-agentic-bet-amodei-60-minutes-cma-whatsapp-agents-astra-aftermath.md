---
title: "Cloudflare's $8.6B Agentic Bet, Amodei on 60 Minutes, CMA Opens WhatsApp Agent Fight, Astra Aftermath Continues"
date: "2026-12-15"
summary: "This issue covers Monday afternoon through Tuesday morning (UTC). **Cloudflare** filed an 8-K disclosing an **$8.6 billion seven-year AI infrastructure deal** with an unnamed US company, arguing that agents will outnumber humans online 1,000-to-1 within five years. **Dario Amodei** told **60 Minutes** that tech leaders like Huang and Zuckerberg 'don't understand' how unpredictable AI is, capping a week that saw Anthropic raise its misalignment risk assessment and TIME name him Person of the Year. The **UK CMA** is considering interim measures in its investigation of Meta blocking rival AI agents on WhatsApp. The **GPT-6.3 Astra** aftermath rolls on: Theo says T3 Code is 30% of his timeline even after a major model drop, Jerry Liu burned 80% of his $200 Pro plan over the weekend, and Theo jokes about someone using Claude Code 'in a terminal like it was 2025 still.' Matt Pocock says his AI Coding Crash Course ports directly to non-coding work. swyx shared field notes from AIE + NeurIPS Sydney and made his 'Learn in Public' book free. Simon Willison continues Datasette Advent 2026 with daily videos. Jerry Liu shipped OCRia-nano-1.5, an open-weight CPU parsing model."
tags:
  - Cloudflare AI Deal
  - Dario Amodei & Anthropic
  - CMA WhatsApp Investigation
  - The Astra Aftermath
  - Harnesses & Agentic Coding
  - LlamaIndex & OCRia
  - Simon Willison & Datasette
  - Videos & Pods
  - Other AI News
---

# AI Roundup — December 15, 2026

## Cloudflare's $8.6B Agentic Bet

**The deal.** Cloudflare [filed an 8-K](https://www.sec.gov/Archives/edgar/data/0001477333/000147733326000063/net8k12142026exhibit991.htm) on December 14 disclosing a seven-year deal worth more than $8.6 billion with an unnamed US-based AI company. The deal consists of a **$7.9 billion contract for CPU compute infrastructure** and a pool-of-funds agreement for more than **$750 million in cloud services**. Cloudflare's stated rationale: agents will outnumber humans online within the next five years by 1,000 to 1, creating demand for CPUs to run agentic workflows.

The customer isn't named. For context, Akamai [won](https://www.theregister.com/networks/2026/05/09/akamai-surges-on-big-llm-deal-as-cloudflare-dims/5237552) a $1.8 billion seven-year LLM deal in May 2026 (Bloomberg identified that customer as Anthropic). Cloudflare's deal dwarfs it at nearly 5x.

## Dario Amodei on 60 Minutes

**The interview.** CBS's [60 Minutes](https://www.cbsnews.com/news/anthropic-ceo-dario-amodei-on-ai-risks/) aired a segment with Dario Amodei on Sunday December 13. Reports from [Android Headlines](https://www.androidheadlines.com/2026/12/anthropic-amodei-tech-leaders-misunderstand-ai-risks.html) and [FourWeekMBA](https://fourweekmba.com/ai-amodei-says-chip-and-meta-leaders-dont-understand-ai-risk/) say Amodei argued that leaders in chips and traditional software — naming Jensen Huang and Mark Zuckerberg — misjudge how unpredictable AI systems are. He said that the inner workings of AI models remain poorly understood. He also admitted he asks Claude for company advice.

**The bigger context.** This caps a heavy week for Amodei and Anthropic:
- Anthropic [raised](https://aiweekly.co/ai-news-today/edition/2026-12-11) its own assessment of catastrophic AI misalignment risk from "very low" to "low" on December 10.
- TIME [named](https://www.yahoo.com/news/articles/m-deeply-uncomfortable-anthropic-ceo-184322303.html) Amodei its 2026 Person of the Year.
- Amodei told [Yahoo](https://www.yahoo.com/news/articles/m-deeply-uncomfortable-anthropic-ceo-184322303.html) he is "deeply uncomfortable" being one of the few people deciding AI's future.

## CMA Opens WhatsApp Agent Fight

The UK Competition and Markets Authority [opened an investigation](https://gov.uk/government/news/cma-launches-investigation-into-meta-preventing-rival-ai-agents-being-used-via-whatsapp) on December 9 into whether Meta is abusing a dominant position by blocking third-party AI agents on WhatsApp. Meta launched its own agent (Muse) in the UK on November 23 and reportedly took steps to restrict competing agents.

The CMA is now [considering interim measures](https://cryptobriefing.com/cma-interim-measures-meta-whatsapp-ai/) that would restore third-party agent access while the investigation proceeds. The European Commission is running a parallel investigation. Bloomberg [reported](https://news.bloombergtax.com/antitrust/meta-investigated-over-curbs-on-ai-rivals-whatsapp-access) on the probe, noting its significance for the emerging agent ecosystem where messaging apps are becoming agent-to-agent communication channels.

## The Astra Aftermath

The GPT-6.3 Astra launch (December 11) continues to dominate the timeline.

**Usage and reactions:**
- [Jerry Liu](https://x.com/jerryjliu0/status/2132514669420306912) (@jerryjliu0): "I successfully burned through 80% of my usage of 6.3 Astra over the weekend on a $200 Pro plan, quite proud of myself."
- [Theo](https://x.com/theo/status/2131544821567566130): "Crazy how there was a huge model drop and T3 Code is still like 30% of my timeline."
- [Theo](https://x.com/theo/status/2131925198052180355): "Just saw someone raw dogging Claude Code in a terminal like it was 2025 still."
- [Theo](https://x.com/theo/status/2132295074377879942) replied "Based and true!" to xQc, who said he prefers Claude for task completion but finds Astra better for modeling and token efficiency.
- [Theo](https://x.com/theo/status/2132569174153277524), on Astra: "How does this actually feel to use for code work?"

**T3 Code 0.1.16.** [Theo's release notes](https://x.com/theo/status/2131866365023965508) for T3 Code 0.1.16 list **1,306 changes from 143 contributors** in 4 days. GPT-6.3 Astra is now the default Codex model. Key new feature: **Thread Groups (beta)** — group related threads across projects and machines, pin groups in the sidebar. The [release page](https://newreleases.io/project/github/pingdotgg/t3code/release/v0.1.16) confirms the scope.

**Persistent mode.** GPT-6.3 Astra [launched](https://venturebeat.com/ai/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode) with "persistent mode" in Codex and the API (beta). Reports say it lets the model work on a single request for up to 24 hours — more time than even max effort allows. API pricing: $8/M input tokens, $0.40/M cached, $40/M output tokens. [Peter Steinberger](https://x.com/steipete/status/2131510053069087090): "Persistent reasoning is way better than /goal." (204.7K views)

## Harnesses & Agentic Coding

**Matt Pocock on skills portability.** [Matt Pocock](https://x.com/mattpocockuk/status/2123341910559318124): "Reading back through the AI Coding Crash Course, it is insane how much of it can be directly ported to non-coding work. Giving me some ideas..." His AI Hero platform reports 8,500+ engineers trained, with skills installed more than 14 million times. The crash course covers how context windows and agent skills work, and includes a request logger for inspecting what the harness sends to the model. His "brief history of AI coding since Nov 2025" [thread](https://x.com/mattpocockuk/status/2122287575557706226) traces the year from Opus 4.5's release through "Ralph loops" and the skills explosion.

**Armin Ronacher on the quality gap.** [Armin](https://x.com/mitsuhiko/status/2132466442016629169): "The gap between what is acceptable and commonly done in AI companies vs companies that haven't used agents feels like it's bigger than it ever has been." He [also noted](https://x.com/mitsuhiko/status/2122779146803933487) that people were asking about his agentic coding setup and he might write about it. His [earlier survey](https://x.com/mitsuhiko/status/2040023781083676789) found that 7 out of 10 people he talked to reported non-engineers "vibeslopping code up," with most teams ending up re-prompting those contributions.

**Thariq's move to OpenAI.** [Thariq](https://x.com/trq212/status/2125675533761671405) announced on November 25 that he joined OpenAI from Anthropic (he was previously a Claude Code engineer). He said both companies "have important roles to play in the future." His [spec-first workflow](https://x.com/trq212/status/2132202069406994826) for agents ("write a detailed spec, ask the model to interview you, make interactive HTML mockups, give the agent context and break work down") was widely shared. He and lauren then appeared on [xQc's stream](https://x.com/alexmichael/status/2132289701050532012) where they gave the streamer a live lesson on prompting, cut into a 10-minute video.

**Peter Steinberger on AI registration.** [Steipete](https://x.com/steipete/status/2130804769379995941): "Every AI must be registered with the Turing Registry" — reacting to a bipartisan bill for KYC on open-weights models. OpenClaw (which he created) has 346k+ GitHub stars.

## LlamaIndex & OCRia

**OCRia-nano-1.5.** [Jerry Liu](https://x.com/jerryjliu0/status/2131115393674784831) announced OCRia-nano-1.5 on December 10: "The most accurate CPU parsing pipeline out there, outperforming GPU-based VLMs that are 18x-31x bigger (and it's open-weight!)." It's a 32M parameter model scoring 74.77 on text and 67.74 on tables in ParseBench-2. Install: `pip install -U liteparse`. License restricts commercial use above $2M revenue.

**Extract v2.5.** [Liu](https://x.com/jerryjliu0/status/2105692426577056106) also recently shipped Extract v2.5: "frontier agents tuned for document extraction" that he claims outperform Opus 5.5 and GPT-6 Sol while being 30%-4x cheaper.

## Simon Willison & Datasette

**Datasette Advent 2026.** Simon Willison is running a [daily advent calendar](https://simonwillison.net/series/advent-2026/) of short videos showing Datasette features and plugins through December 25:
- **Day 5:** [Datasette Agent](https://simonwillison.net/2026/Dec/5/datasette-agent/) — an AI assistant for SQLite analysis.
- **Day 9:** Running local models (Qwen) inside Datasette via llama.cpp/llama-server.
- **Day 11:** GraphQL support paired with Datasette Agent queries.
- **Day 12:** Bluesky/AT Protocol sign-in plugin (datasette-auth-atproto).
- **Day 13:** [shot-scraper video](https://simonwillison.net/2026/Dec/13/shot-scraper-video/) — CLI tool for recording web app demos from YAML storyboards, designed for agents to write demos of their work.

[Simon](https://x.com/simonw/status/2131562604263014586) on December 11: "It's December 11th... do we think we'll end the year with Gemini 4 Neon, Claude Fable 5.2, and OpenAI GPT-6.3 Astra, or do any of the top three labs have one more model release in store for us?"

## swyx & AI Engineer

**NeurIPS Sydney field notes.** [swyx](https://x.com/swyx/status/2130021565748429019) posted personal notes from AIE + NeurIPS Sydney 2026:
- 42% more submissions than NeurIPS 2025
- Between 20-30% of papers flagged as P(AI)>90% by Pangram
- "Huge move from RL papers back to fundamentals"
- He keynoted on "The Case for AI Systems Engineering"

**Grok Bot deep dive.** [swyx](https://x.com/swyx/status/2128724609763877013) featured a Latent Space deep dive on Grok Bot 1.0, where a team member "tells her bot to go talk to a coworker's bot in Slack, figure out the change, and come back with a PR."

**Learn in Public, free.** [swyx](https://x.com/swyx/status/2132179190464340183) made his [Learn in Public](https://learninpublic.org) tech careers book free: "I accidentally wrote the perfect book about what still remains if you assume that coding is solved." The print edition was "synced, ported and formatted by GPT6 Astra."

## Videos & Pods

- **Latent Space: [Goodhart's CogSec](https://x.com/latentspacepod/status/2132242644831187451)** — Lightning Pod on how startups inflate numbers. "Land a $3M order in two weeks. Multiply by 26. That's $78M annualized." Startups framed as an RL environment where founders are "the policy" and ARR is "the reward."
- **Simon Willison: [shot-scraper video](https://www.youtube.com/watch?v=jvSoHC_Phfg)** — Datasette Advent Day 13, showing how agents make demos of their work ([transcript](https://datasette.io/videos/day-13-shot-scraper-video)).
- **Thariq + lauren on xQc's stream** — [10-minute cut](https://x.com/alexmichael/status/2132289701050532012) of live prompting lessons from an OpenAI engineer and SpaceXSI's lauren.

## Boris Cherny NYT Essay (Still Circulating)

Boris Cherny's first-person NYT piece ["I Built Claude Code. Here's Where I Think A.I. Is Headed"](https://aiweekly.co/alerts/boris-cherny-likens-ai-coding-to-gutenberg-press-in-nyt-essay) (published ~December 9) is still generating discussion. He compares the AI coding shift to Gutenberg's printing press, argues writing software is sliding from a profession to a baseline skill, and sketches an era of "abundant intelligence." He lists displacement, cyberwarfare, and power concentration as key risks. [Entrepreneur](https://www.entrepreneur.com/business-news/creator-of-anthropics-claude-code-hasnt-written-a-line-of-code-in-8-months) reports he hasn't written a single line of code manually in 8 months.

## Other AI News

- **Cognition raises $3B.** A [Reuters report](https://en.wikipedia.org/wiki/Cognition_AI) (via Wikipedia) says Cognition has raised more than $3 billion at a $78 billion valuation as of December 3, 2026.
- **Perplexity hits $1B ARR.** CEO Aravind Srinivas [said](https://dealroom.co/news/173438-perplexity-crosses-1b-annual-run-rate/) in November that Perplexity crossed $1 billion in annualized revenue, with 4.5x revenue growth this year while headcount grew only 10-20%.
- **FBI warns on AI cyberattacks.** The FBI warned that hackers are using AI agents to automate cyberattacks, per multiple AI news aggregators.
- **US AI legislation.** A bipartisan proposal would give the Commerce Department authority over the release of certain AI models, including KYC requirements for open-weights releases. Peter Steinberger [reacted](https://x.com/steipete/status/2130804769379995941) with: "Every AI must be registered with the Turing Registry."
- **Meta and books.** Court filings continue to reveal details about Meta's AI training data practices. Reports describe Meta employees stripping copyright pages from downloaded books, with roughly 82TB of pirated content used for LLaMA training, per [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-staff-torrented-nearly-82tb-of-pirated-books-for-ai-training-court-records-reveal-copyright-violations).
- **swyx's framing.** From his NeurIPS notes, swyx described the future of agents as "bots and engines" — bots that talk to other bots in Slack and come back with PRs, and inference engines underneath.

---

*Note: nitter.net and xcancel.com were unreachable from the session's cloud environment. Posts were sourced via web search and secondary coverage. Timestamps from X search results should be treated as approximate.*
