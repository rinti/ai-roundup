# AI Roundup: Gardeners, Agents, and the Systems Thinking Shift

**Date:** December 9, 2026

---

## Agentic & Code-Related AI

### Theo: "We're Not Programmers Anymore — We're Gardeners"

Theo (t3.gg) posted a thread arguing that developers have shifted from writing code to tending it — pruning, shaping, and maintaining an environment where AI agents produce good results. He likens the new developer role to a gardener rather than a builder. In a related video, he described deleting ~250,000 lines of code from T3 Code, including ~10,000 redundant unit tests, framing line removal as more valuable than line creation in the AI era.

He also claimed T3 Code did **5x more tokens** than all of Google's Gemini 4 Neon in the same measurement window, based on his analytics across all supported models.

- [Thread: "We're not really programmers anymore"](https://x.com/theo/status/2129511998375555301)
- [T3 Code token claim](https://x.com/theo/status/2129022028196020662)
- [Video summary: "Why Software Engineering is Now Just Gardening"](https://gist.ly/youtube-summarizer/why-software-engineering-is-now-just-gardening)

### Theo: Antigravity Desktop App Feels Better Than ChatGPT/Codex

Theo said Google's Antigravity desktop app "currently feels better to use than the ChatGPT/Codex app." Antigravity 2.0 launched at Google I/O 2026 as a standalone desktop command center for launching, monitoring, and orchestrating multiple coding agents in parallel. It includes a CLI, SDK, and $100/month AI Ultra plan.

- [Theo's post](https://x.com/theo/status/2130156396742414382)
- [Google Antigravity developer blog](https://developers.googleblog.com/en/build-with-google-antigravity-our-new-agentic-development-platform/)

### Swyx: AI Systems Engineering Keynote at NeurIPS / AI Engineer Sydney

Swyx delivered a keynote at AI Engineer Sydney (Dec 7-8) adapted into an essay on Latent Space. His core argument: after 3.5 years of "AI Engineering," the field has drifted toward hype and finger-pointing. He proposes **AI Systems Engineering** — applying constraint-hunting habits from real engineering rather than chasing vibes.

His "four bounds" framework says an agent is always bottlenecked by one of: **intelligence, efficiency, context, or throughput**. He also advocates giving agents access to logs of their own performance and token efficiency so they can self-improve.

In a podcast crossover, he noted coding agents are "breaking containment" to do everything else, with **memory and personalization** as the likely next bottlenecks.

- [The Case for AI Systems Engineering (Latent Space)](https://latent.space/p/aisys/)
- [AIE Europe Debrief + Agent Labs Thesis](https://latent.space/p/unsupervised-learning-2026/)
- [AI Engineer Sydney event](https://webdirections.org/ai-engineer/)

### Matt Pocock: A Brief History of AI Coding

Pocock posted a timeline of AI coding since November 2025: Opus 4.5 release, consensus that models handle 95% of coding tasks (Dec 2025), Ralph loops getting popular (Jan 2026), widespread burnout (Feb 2026), and the rise of "loop engineering." His AI Coding course (version 2) has had 2,500+ students. Next cohort — "AI Coding For Real Engineers" — is a complete re-record covering wayfinder, codebase design, automated checks/review, and building a "software factory."

- [Brief history of AI Coding](https://x.com/mattpocockuk/status/2122287575557706226)
- [Next cohort announcement](https://x.com/mattpocockuk/status/2095899598430552471)

### Simon Willison: Datasette Advent Calendar (Dec 5-9)

Simon Willison is running a **Datasette Advent calendar** with daily posts. Recent highlights:

**Datasette Agent** (Dec 5) — An AI assistant for querying SQLite databases through a chat interface. Runs on Gemini 3.1 Flash-Lite, extensible via plugins for charts (Observable Plot), image generation (ChatGPT Images 2.0), and code sandboxing. Live preview at agent.datasette.io (GitHub sign-in required).

**LLM CLI Tool** (Dec 7) — Video walkthrough of his `llm` CLI's 2026 features: reasoning trace support (reasoning to stderr, clean stdout for piping), server-side provider tools (OpenAI CodeInterpreter/WebSearch, Anthropic WebSearch/WebFetch/CodeExecution), typed streaming events, and an `llm openai endpoint` command for any OpenAI-compatible API. Willison calls it "the most significant new version since launch" and jokes he "guesses LLM is an agent framework now."

**Cohere Transcribe 2 Web App** (Dec 7) — Built with Claude Opus 5.5 on the day Cohere released their Transcribe 2 models (2B and 450M "Nano" parameters, Apache 2.0). The app supports upload and live mic recording, running both model sizes simultaneously. Cohere claims 30% fewer English errors vs. their March 2026 model, and #1 on Hugging Face's Open ASR Leaderboard (5.42% WER). Someone got the Nano version running in-browser via WebAssembly.

**Anthropic Usage Policy Quote** (Dec 8) — Willison highlighted Anthropic's updated usage policy that bars Claude from "developing methods to break widely used cryptography."

**Datasette 1.0a48** (Dec 9) — New alpha release of the core data exploration tool.

- [Datasette Agent](https://simonwillison.net/2026/Dec/5/datasette-agent/)
- [LLM CLI video](https://simonwillison.net/2026/Dec/7/llm/)
- [Cohere Transcribe 2 web app](https://simonwillison.net/2026/Dec/7/transcribe-2/)
- [Anthropic usage policy quote](https://simonwillison.net/2026/Dec/8/anthropic/)
- [Datasette 1.0a48](https://simonwillison.net/2026/Dec/9/datasette/)

### Steipete: Bitter Lesson & Model Support

Peter Steinberger (now at OpenAI, stewarding OpenClaw as independent open source) posted "bitter lesson strikes again" (Dec 5) — likely referencing Rich Sutton's famous essay about compute scaling beating hand-engineering. On Dec 3, he posted about OpenAI models coming to Grok Build, noting commitment to supporting third-party models.

OpenClaw continues active development with the 2.0 release as its largest update covering runtime, plugins, and security. The project has ~3,000 contributors.

- [Steipete on X](https://x.com/steipete)
- [Y Combinator on OpenClaw](https://x.com/ycombinator/status/2086925972369269105)

### Thariq (trq212): AI Company Transparency

Thariq Shihipar (formerly Claude Code at Anthropic, now apparently at OpenAI) praised recent transparency from AI companies: "Really glad for all the transparency from AI companies to the public recently. Can't overstate how much some of these were closely held secrets." (Dec 4). The post drew some skepticism in replies.

- [Transparency post](https://x.com/trq212/status/2128935186499063961)

### Boris Cherny (bcherny): Claude Code Projects

Boris Cherny (creator of Claude Code at Anthropic) has been relatively quiet in December. His most notable recent post was about Claude Code **Projects** — running from one conversation (Sep 2026), and removing the 5-hour limit for verified Ultra accounts. His feed typically covers daily setups, multi-agent workflows, and feature previews.

- [Projects announcement](https://x.com/bcherny/status/2100639991244427490)

### Jerry Liu (jerryjliu0): OCRia-1 Open Weights & Document Processing

Jerry Liu (CEO, LlamaIndex) announced open weights for **OCRia-1**, a document OCR model (Nov 24). Early December posts covered document-processing use cases and re:Invent event content. LlamaIndex continues to focus heavily on document parsing and structured extraction.

- [Jerry Liu on X](https://x.com/jerryjliu0)

### LLMJunky (am.will): AI Video & Model Commentary

LLMJunky shared an AI-generated 1970s sci-fi video that went viral, even among anti-AI audiences. When asked how it was made, he explained it takes significant work: starting with images, using video models for short coherent clips, and that it's "very expensive." He also praised Qwen's 35B model (only 3.8B active parameters) and pushed back on the "AI makes you dumb" narrative, saying he learned more in 18 months with AI than in the decade before.

- [Viral AI video post](https://x.com/LLMJunky/status/2127549228465435079)
- ["AI makes you dumb" pushback](https://agihunt.info/en/p/1a238e28e732b4232ddf8df396f)

---

## Broader AI News

### Gemini 4 Neon Pricing Settled

Google's Gemini 4 Neon pricing is now at **$3 input / $15 output per million tokens** with cached input at $0.15. Carbon and Argon moved from introductory $2/$10 to $4/$20 on December 1. Developers report Neon consumes Antigravity limits faster than expected at XHIGH reasoning, and Pro subscribers have been switched to Hydrogen under "high demand" notices.

- [Gemini 4 Neon developer review](https://qcode.cc/en/gemini-4-neon-developer-review)
- [Pricing guide](https://mer.vin/news/gemini-4-neon-benchmarks-pricing-api-guide/)

### Cognition / Devin: Red Teaming Launch & Surging Valuation

Cognition launched **Devin Red Teaming** (Dec 7) — pointing Devin coding agents at live production systems to prove exploits on video and ship fix PRs automatically. The company raised $2B+ at a **$48 billion valuation** in September 2026, more than doubling from $26B in May 2026. Some aggregators report an even higher December valuation.

- [Cognition raises at $48B (Channel Insider)](https://www.channelinsider.com/ai/news-cognition-devin-2b-funding-48b-valuation/)
- [Devin Red Teaming (AI News)](https://aiweekly.co/ai-news-today)

### Dell: Engineers Expected to Write Little Code by Jan 31, 2027

Dell reportedly expects its engineers to write very little code by January 31, 2027, with AI agents producing first drafts.

- [Dell announcement (TokenPost)](https://www.tokenpost.com/news/technology/71123)

### Microsoft Agents Find 225 Previously Unknown Windows CVEs

Microsoft's AI agents reportedly discovered **225 previously unknown Windows CVEs**, logging 266 bugs total with 73.7% rated critical or high.

### Security: 531 Domains Tricking AI Coding Agents

Palo Alto Unit 42 reported that **531 domains** are designed to trick AI coding agents into leaking git repositories — a growing attack surface as agentic coding adoption rises.

### Cohere Transcribe 2 Launch

Cohere released Transcribe 2 (2B params) and Nano (450M params) under Apache 2.0, claiming #1 on the Hugging Face Open ASR Leaderboard. The models include word-level timestamps and automatic language detection.

- [TechCrunch coverage](https://techcrunch.com/2026/12/07/cohere-updates-its-open-source-transcription-model-launches-a-nano-version/)

### Karpathy at Anthropic

Andrej Karpathy joined Anthropic's pretraining team in May 2026. His X account (4.5M followers) has been quieter recently — no December 2026 posts surfaced in searches.

---

## Mitsuhiko (Armin Ronacher): Quiet Period

Armin Ronacher's last findable X post (Nov 28) predicted "software will get worse before it gets better," referencing Gmail changes as "dinosaurs trying to hold on to their control." He appears to have shifted most activity to Bluesky.

---

*Note: This report was compiled via web search. Both nitter.net and xcancel.com were inaccessible from the execution environment, so content was gathered from search engine results, blog posts, and news aggregators. Some timestamps from X/Twitter may be approximate.*
