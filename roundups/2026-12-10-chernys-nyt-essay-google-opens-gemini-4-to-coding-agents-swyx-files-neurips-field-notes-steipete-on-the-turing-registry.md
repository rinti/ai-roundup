---
title: "Cherny's NYT Essay, Google Opens Gemini 4 to Coding Agents, swyx Files NeurIPS Field Notes, steipete on the Turing Registry"
date: "2026-12-10"
summary: "**Boris Cherny**, creator of Claude Code, published a New York Times guest essay tracing AI's arc from an SVG ham sandwich in mid-2024 to a possible new Renaissance, drawing on his grandfather's Soviet punch-card career and warning about job losses and cyberwarfare. **Google** launched a pilot letting AI Ultra subscribers use Gemini 4 models inside third-party coding agents (Amp, OpenCode, Pi and others) through January 9. **swyx** posted NeurIPS/AIE Sydney 2026 field notes — submissions up 42%, 20–30% of papers flagged as AI-written by Pangram, a swing from RL back to fundamentals — and published a companion Latent Space essay arguing for AI Systems Engineering as a discipline. **Peter Steinberger** reacted to a bipartisan US bill that would create a 'Turing Registry' requiring KYC checks for open-weight AI model downloads. **Simon Willison's** Datasette Advent calendar continued with posts on Datasette Agent, the LLM CLI tool, and a PSF fundraiser. swyx also launched a Forward Deployed Engineering podcast featuring Ode and Anthropic. A Cycode survey found 64% of organizations have confirmed AI-related security incidents. Meanwhile, **Matt Pocock** is away until January 1 and **Theo's** T3 Code multi-window and GPT-6.2 criticisms continue from yesterday."
tags:
  - Boris Cherny NYT Essay
  - Google AI Ultra Coding Agents
  - NeurIPS & AI Engineering
  - Harnesses & Coding Tools
  - Policy & Regulation
  - Simon Willison
  - Security
  - Other AI News
---

# AI Roundup — December 10, 2026

## Boris Cherny's NYT Essay

**Boris Cherny**, the creator of Claude Code at Anthropic, published a guest essay in the *New York Times* as part of a special series on AI's future. The piece, which landed December 9, traces a personal arc from teaching Sonnet 3.5 to draw a ham sandwich in SVG in mid-2024 to the state of AI coding today. He weaves in his grandfather's career writing punch-card programs in the Soviet Union and argues that AI makes building software open to everyone and could speed up progress — while acknowledging job losses and cyberwarfare risks. The essay's framing contrasts a dystopian sci-fi path with a possible "new Renaissance." One secondary source quotes him saying a coder is now "more like an architect than a construction worker." The essay drew early discussion on [Hacker News](https://news.ycombinator.com/) and multiple aggregator write-ups.

Coverage: [The Independent AI](https://theindependentai.com/news/2026-12-10/boris-cherny-nyt-essay-ai-future) · [AGI Hunt](https://agihunt.info/en/p/1a25cbaf4db45c28ebc786ad9d8) · [Emergent](https://emergent.sh/news/claude-code-creator-shares-where-ai-headed) · [Beloud](https://www.beloud.com/news/151654212)

**Context:** Cherny told Yahoo Tech earlier this year that AI coding bugs are shifting from "off-by-ones" to system design problems. A [Hacker News thread](https://news.ycombinator.com/item?id=48050402) on a video where he says "coding is solved" drew hundreds of comments.

## Google Opens Gemini 4 to Third-Party Coding Agents

**Google** [announced](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/) a pilot letting Google AI Ultra subscribers ($100/month) use Gemini 4 models directly inside eligible third-party coding agents. The supported tools include **Amp, OpenCode, and Pi**, with more to come. The pilot runs through **January 9, 2027**. Google also introduced **/swarm** in Antigravity, which turns a single prompt into a coordinated project for multiple parallel agents. Google warns that parallel agents consume quota faster.

Separately, **Gemini 4 Carbon** is now rolling out more widely to AI Ultra subscribers in the Gemini app, AI Mode in Search, and Antigravity. Google says Carbon is for harder work, while **Argon** remains the default for most coding and knowledge tasks. Reports differ on whether Carbon's pricing doubled on December 1.

Sources: [Google Blog](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/) · [Shattered](https://shattered.io/google-ai-ultra-gemini-4-seven-third-party-coding-agents-dec-10) · [Mixed News](https://mixed-news.com/en/google-gemini-4-carbon-ai-ultra-antigravity-swarm/)

## NeurIPS & AI Engineering

**swyx's NeurIPS/AIE Sydney field notes.** [swyx](https://x.com/swyx/status/2130021565748429019) posted personal field notes from AI Engineer and NeurIPS Sydney 2026 (Dec 7):

- **Scale:** 42% more submissions than NeurIPS 2025 — roughly 30,709 submissions, 7,900 accepted (25.7% acceptance rate).
- **AI-written papers:** Between 20–30% of papers were flagged by [Pangram](https://x.com/pangram) as having a >90% probability of being AI-written.
- **Research trends:** A swing from RL papers back to fundamentals, plus strong showings in continual learning, looped transformers, recursive LMs/agents, and world models. DeepSeek and NVIDIA research had notable presence.

Sources: [swyx on X](https://x.com/swyx/status/2130021565748429019) · [AGI Hunt](https://agihunt.info/en/p/1a252231ea36b9876eeb054692e) · [Vibe Leaderboard](https://www.vibeleaderboard.ai/intel/f163fa20-7507-499b-b803-990e14045909)

**AI Systems Engineering essay.** The companion piece on [Latent Space](https://latent.space/p/aisys/) argues that AI engineering needs its own systems-thinking discipline. swyx frames it as applying process engineering concepts to the design and management of AI engineering systems. Coverage says it was well-received as a framework for moving beyond "vibes" in AI engineering.

**Forward Deployed Engineering podcast.** [swyx announced](https://x.com/swyx/status/2128964891298144590) a new Latent Space podcast series on Forward Deployed Engineering, featuring an interview with **Ode** (the Anthropic/Blackstone/Goldman-backed joint venture embedding engineers in enterprise firms) — described as the first podcast Ode's leaders have done. The episode covers pricing, possible acquisitions, and the decision to skip building a platform for now.

Sources: [swyx on X](https://x.com/swyx/status/2128964891298144590) · [TechCrunch](https://techcrunch.com/video/inside-ode-with-anthropic-the-startup-betting-ai-services-are-the-future-of-enterprise/embed/)

## Harnesses & Coding Tools

**Theo's week.** The past few days from [Theo](https://x.com/theo):

- **[GPT-6.2 models "actively ruin your code"](https://x.com/theo/status/2130614981322477823):** He doubled down on his GPT-6.2 criticism, saying "Neon can't keep you safe" from the over-engineering problems. He previously documented a case where a run expanded from 800 lines to 61,000 and ran for 2+ days unnoticed.
- **[T3 Code multi-window](https://x.com/theo/status/2130564297822806081):** "I caved. Multi-window is now supported in T3 Code. Pop any thread out." Available as an opt-in in nightly under "labs." The trigger was [Ryan Florence's fork](https://x.com/ryanflorence/status/2129248790091870421) from Dec 5.
- **[T3 Code token volume](https://x.com/theo/status/2129022028196020662):** Claimed T3 Code did 5x more tokens than all of Gemini 4 Neon in the same measurement window.

**Simon Willison's Datasette Advent.** Willison has been posting daily for his Datasette advent calendar series:

- **[Dec 5 — Datasette Agent](https://simonwillison.net/2026/Dec/5/datasette-agent/):** An AI assistant for analyzing data in SQLite databases.
- **[Dec 7 — The LLM CLI tool](https://simonwillison.net/2026/Dec/7/llm/):** Expanded the advent series to cover the LLM tool with reasoning traces, OpenAI endpoint support, server-side tools, and smarter logging.
- **[Dec 8 — The Datasette JSON API](https://simonwillison.net/2026/Dec/8/the-datasette-json-api/):** A video introduction covering reading, writing, and creating restricted access API tokens.
- **[Dec 8 — Anthropic quote](https://simonwillison.net/2026/Dec/8/anthropic/):** Quoted Anthropic's updated usage policy prohibiting using Claude "to develop methods for breaking widely used cryptography."
- **[Dec 10 — PSF Fundraiser](https://simonwillison.net/2026/Dec/10/donate/):** Promoted the Python Software Foundation's 2026 fundraiser campaign.

He also posted about [ty 1.0](https://simonwillison.net/2026/Dec/1/ty/) (Astral's fast Python type checker reaching 1.0) and a [Lawrence Lessig quote](https://simonwillison.net/2026/Dec/5/lawrence-lessig/) on AI-shaming.

**Matt Pocock** is [away until January 1](https://x.com/mattpocockuk). His last substantive post (Nov 19) noted that rereading his AI Coding Crash Course showed "how much of it can be directly ported to non-coding work."

## Policy & Regulation

**steipete on the Turing Registry.** [Peter Steinberger](https://x.com/steipete/status/2130804769379995941) (Dec 9): "every AI must be registered with the Turing Registry" — reacting to a bipartisan Congressional bill that would require **KYC checks for users of open-weight AI models**. The bill reportedly creates a registry (nicknamed the "Turing Registry") under the Commerce Department to track who downloads and uploads advanced AI tools. The bill appeared less than 24 hours after a Microsoft post. I could not confirm the bill's exact name or sponsors — search results returned nothing matching "TRACE Act" specifically, and the Turing Registry name evokes the fiction from Gibson's *Neuromancer*.

Sources: [steipete on X](https://x.com/steipete/status/2130804769379995941) · [Ranzware](https://ranzware.com/bipartisan-bill-would-require-kyc-checks-for-users-of-open-weight-ai-models)

## Security

**Cycode: 64% confirmed AI-related incidents.** A [GlobeNewsWire report](https://www.globenewswire.com/news-release/2026/12/09/3418277/0/en/ai-coding-outpaces-security-as-64-of-organizations-confirm-incidents.html) on Cycode's 2027 report found that **64% of organizations** have confirmed AI-related security incidents, while **80% lack full visibility** into AI use across their development pipelines.

**Unit 42 on AI agent threats.** Palo Alto Networks' Unit 42 continues to track prompt injection campaigns targeting AI coding agents. Their recent research includes a [ChainDrop npm worm](https://unit42.paloaltonetworks.com/chaindrop-npm-worm-analysis.md) analysis (453 public GitHub repositories matched exfiltration patterns) and reports on [autonomous AI agent threat campaigns](https://unit42.paloaltonetworks.com/autonomous-ai-agent-threat-campaigns.md) tracked between July and September 2026.

## Other AI News

- **Jerry Liu's OCRia-nano-1.** [Jerry Liu](https://x.com/jerryjliu0/status/2130474352839979517) presented LlamaIndex's OCR lineup, starting with OCRia-nano-1 (8.1M parameters), routing between models to "approximate CE performance at half the price." He also announced [Extract v2.5](https://x.com/jerryjliu0/status/2105692426577056106) — frontier agents tuned for document extraction that outperform Opus 5.5 and GPT-6 Sol while being 30%–4x cheaper.
- **LLMJunky (am.will).** Recent posts praised [Qwen4 35B](https://x.com/LLMJunky) as "genuinely impressive for its size" with only 3.8B active parameters, and noted a [viral Threads post](https://x.com/LLMJunky/status/2127549228465435079) where "even the anti-AI people are struggling to hate it." Also active in yesterday's Cloudflare/crypto drama threads.
- **Mitsuhiko (Armin Ronacher).** His most recent substantive post ([Nov 17](https://x.com/mitsuhiko/status/2122779146803933487)) asked followers what they want to know about his agentic coding setup after a podcast appearance. Active in yesterday's roundup on the Rust project's AI stance and the Cloudflare drama.
- **Thariq (@trq212).** Left Anthropic as reported in the [Nov 26 roundup](2026-11-26-thariq-joins-openai-google-puts-workspace-agents-behind-mcp-anthropic-rewrites-messages-api-in-rust-1password-breach.html). His last surfaced post ([Oct 6](https://x.com/trq212/status/2107504677143368163)): "working at a higher level of abstraction has always required understanding the lower level ones, I don't think coding agents changes this."
- **Karpathy.** No new December posts confirmed from his own account. The most viral recent Karpathy content is third-party coverage of a "Delete Everything, Keep Graph" lecture framing the progression LLM → Prompt → Agent → Loop → Graph.

---

*Report compiled December 10, 2026. Some stories sourced from web search snippets — links to x.com posts could not be fetched directly due to network restrictions. Direct site access to nitter.net, x.com, simonwillison.net, and latent.space was blocked in this environment; content was gathered via web search results.*
