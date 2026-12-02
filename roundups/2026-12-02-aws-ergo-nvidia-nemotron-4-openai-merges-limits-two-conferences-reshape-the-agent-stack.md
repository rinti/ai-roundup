---
title: "AWS Launches Ergo, NVIDIA Debuts Nemotron 4, OpenAI Merges Codex/ChatGPT Limits & Two Conferences Reshape the Agent Stack"
date: "2026-12-02"
summary: "Two conferences on the same day reshape the agentic coding stack. At AWS re:Invent, **Amazon** ships **Ergo**, a 1.1T open-weight coding model on Bedrock at $1/M input tokens, plus **Greenlight** for agent governance and **Claude Managed Agents on-premises**. At GTC DC, **NVIDIA** unveils **Nemotron 4** for multi-day coding agents, the **Vera RTX PRO Server**, and an **Anthropic × OpenShell** safe-agent integration with CrowdStrike's kill switch. **OpenAI** merges ChatGPT and Codex into a shared usage pool and schedules a global reset at 4 PM PST. **Simon Willison** blogs about Astral's ty reaching production-ready status and kicks off a datasette advent calendar. Yesterday's **Cursor → Grok Build** rebrand keeps generating heat, with **Steinberger** calling the Grok brand a poor fit for enterprise and **Theo** conceding T3 Code is a harness. **Willison's** 'Three LLM Inflection Points' essay and **Pocock's** Software Factories course continue to drive discussion."
tags:
  - AWS re:Invent & Amazon Ergo
  - NVIDIA GTC DC & Nemotron 4
  - OpenAI Merges Limits
  - Agentic Coding & Harnesses
  - Simon Willison
  - Other AI News
---

# AI Roundup — December 2, 2026

## AWS re:Invent: Amazon Ergo and the Agentic Cloud

### Amazon ships Ergo, its first open-weight model

Amazon's headline AI announcement at re:Invent in Las Vegas is **Ergo**, a 1.1-trillion-parameter mixture-of-experts model with 55 billion active parameters per token, aimed squarely at agentic coding. It's Amazon's first in-house open-weight model.

- **Speed:** 400+ output tokens/sec on Bedrock via Trainium3 chips. A "Turbo" mode on specialized Trainium3SR hardware hits 2,200 tokens/sec in limited preview. ([VentureBeat](https://venturebeat.com/technology/amazon-debuts-open-weights-ai-model-ergo-running-at-up-to-2-200-tokens-per-second-on-its-trainium-chips/), [The Neuron](https://www.theneuron.ai/news/amazon-says-its-new-ergo-coding-model-can-hit-2200-tokens-a-second/))
- **Price:** $1 per million input tokens, $3 per million output tokens on Bedrock. ([SmartScope](https://smartscope.blog/en/blog/amazon-ergo-1-1t-parameter-open-weight-model-2026/))
- **Availability:** Generally available on Amazon Bedrock and free on Hugging Face. Fine-tuning supported on SageMaker AI. Available in Kiro. ([TechCrunch](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/))
- **Context window:** 1 million tokens.
- **Benchmarks:** Amazon claims first place among US open-weight models on seven internal coding benchmarks. Independent coverage notes it lags behind flagship proprietary models on ultra-long tasks. ([MarkTechPost](https://www.marktechpost.com/2026/12/01/amazon-ergo-open-weight-coding-model/))
- **License:** Amazon Ergo Open-Weights License — free commercial use, but hosting as a service for third parties requires a separate agreement once gross revenue exceeds $20M over 12 months.
- **Internal agent use:** Amazon says its own coding agents use Ergo to help design chips, working with limited human involvement for up to a week at a time. VP Ron Diamant framed this as standard practice. ([APAC News Network](https://apacnewsnetwork.com/2026/12/amazon-launches-ergo-ai-model-and-new-trainium3-chip/))

### Bedrock gets agent governance and on-premises Claude

- **Greenlight** (preview): A policy-control service for setting and enforcing agent permissions. Coverage differs on the mechanism — one source describes "mathematical proofs," another calls it straightforward IAM-style policy control. AWS IAM now gives agents verifiable identities. ([InsideAI](https://insideai.news/news/artificial-intelligence/aws-reinvent-2026-announcements/16401/))
- **Bedrock Gateway** (limited preview): Smart routing picks a model per request across Anthropic and OpenAI families, based on complexity. ([About Amazon](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates))
- **Claude on-premises:** Enterprise customers can run Claude in their own data centers for the first time, through AWS AI Factories and Bedrock. Claude Managed Agents for Amazon Bedrock is in preview. ([Yahoo Tech](https://tech.yahoo.com/ai/claude/articles/aws-making-anthropic-claude-available-140000600.html))
- **OpenAI on Bedrock:** Expanded partnership brings more OpenAI models and agent features to Bedrock's managed agent infrastructure. ([AI Learning Guides](https://ailearningguides.com/openai-aws-bedrock-reinvent-2026-guide/))

## NVIDIA GTC DC: Nemotron 4 and Safe-Agent Infrastructure

NVIDIA's GTC Washington, D.C. event ran the same day, and coding agents dominated the keynote.

### Nemotron 4 for multi-day coding agents

Kari Briski (VP, Open Models & GenAI Software) announced the **Nemotron 4** family for long-running agent tasks. NVIDIA says these models support coding agents that work for days and "soon, weeks." Nemotron 4 Super launches first, in Q1 2027. ([The Next Web](https://thenextweb.com/news/nvidia-vera-rtx-pro-server-openshell-ai-agents))

### Vera RTX PRO Server and Kyber Galaxy

- **Vera RTX PRO Server:** Pairs Vera CPUs with RTX PRO 6000 Blackwell GPUs for agent workloads. Ships H1 2027. ([MarketBeat](https://marketbeat.com/instant-alerts/event-nvidia-unveils-ai-agent-servers-and-spacex-orbital-computing-platform-at-gtc-2026-12-01/))
- **Kyber Galaxy:** A space-qualified version of the Vera Rubin NVL72 system (72 Rubin GPUs, 36 Vera CPUs), developed with SpaceX. ([VLSI Korea](https://www.vlsi.kr/en/nvidia-gtc-dc-2026-keynote-en/))

### OpenShell × Anthropic × CrowdStrike

NVIDIA expanded **OpenShell**, its open-source agent security runtime, and donated it to the CNCF. Justin Boitano announced a partnership with Anthropic to combine self-hosted Claude Managed Agents with OpenShell, giving regulated industries control over what agents can access. CrowdStrike is bringing its **Falcon Guardian AI Kill Switch** to OpenShell. ([WebProNews](https://www.webpronews.com/nvidia-openshell-reference-architecture-safe-ai-agents-gtc-berlin/), [The Circuitry](https://thecircuitry.to/article/nvidia-expands-openshell-as-crowdstrike-adds-an-ai-kill-switch-mx59oena))

Chris White (NVIDIA) described coding agents as "one of the most common ways businesses put AI agents to work." ([NationPress](https://www.nationpress.com/sciencetech/nvidia-flags-coding-agents-at-gtc))

## OpenAI Merges ChatGPT and Codex Usage Limits

Starting in December, **ChatGPT and Codex draw from a single shared token pool** for Plus, Pro, Business, and Enterprise subscribers. Ordinary ChatGPT conversations in Instant mode won't consume the shared quota. OpenAI says most users won't notice, but heavy users of both products may hit limits sooner.

A **global usage reset** was scheduled for approximately 4 PM PST on December 2. ([TechBriefly](https://techbriefly.com/2026/12/01/openai-to-reset-paid-chatgpt-work-and-codex-usage-december-2/), [Dataconomy](https://dataconomy.com/2026/12/01/openai-schedules-global-chatgpt-work-and-codex-usage-reset/))

Some developers are already reporting switching to Claude Code for better efficiency on tasks like Figma-to-code conversions. ([DEV Community](https://dev.to/shivaysinghrajput/openai-merged-your-chatgpt-and-codex-budgets-heres-how-to-survive-the-shared-meter-3k85))

## Agentic Coding & Harnesses

### Cursor → Grok Build reverberations continue

Yesterday's rebrand of Cursor to Grok Build (covered in [yesterday's issue](2026-12-01-anthropics-lattice-papers-land-cursor-becomes-grok-build-dario-and-openai-propose-speed-limits-antigravity-tos-fixed.md)) is still generating strong reactions:

- [Peter Steinberger](https://x.com/steipete/status/2127518604203864384) (6K likes): "Grok brand to me is low-guardrails, unhinged NSFW anime Annie, not a serious enterprise product." He [added](https://x.com/steipete/status/2127525347046645916): "I can't imagine they are happy about this change either."
- [Theo](https://x.com/theo/status/2127649789584241038) joked about the naming chaos when Tibo asked if they should rebrand Codex to Cursor.
- The rewrite was done by agent swarms in ~6 weeks. Lauren (poteto) [explained](https://x.com/poteto/status/2127474814063645003) that one engineer "spun up a swarm of agents in Projects to singlehandedly build a proof of concept."

### Steinberger on the agent workflow plateau

Peter [wrote](https://x.com/steipete/status/2127601591977164996) that after 18 months of setting up overnight agent runs, he realized "everyone's building the same thing and whatever's hard/slow now will be easy/fast in n+1 time." He's now ["down to ~7h a day instead of 16"](https://x.com/steipete/status/2127610027452387778), focused on "deciding what to build. Building fewer things with more care and thinking."

### Theo concedes T3 Code is a harness

After months of insisting otherwise, [Theo posted](https://x.com/theo/status/2127339634900578580) (4.6K likes): "I give up. You can call T3 Code a harness." T3 Code now has ~550K users and 140K weekly actives, generating about 15.1 trillion tokens/day according to Theo's own analytics. ([Latent Space wiki](https://latent.space/wiki/theo-browne/), [T3 Code wiki](https://ai.miraheze.org/wiki/T3_Code))

### Pocock × Ronacher × Zechner: How Pi creators think about code

Matt Pocock hosted a live interview with Armin Ronacher (@mitsuhiko) and Mario Zechner (@badlogicgames), the creators of Pi, the minimalist self-modifying coding agent that powers OpenClaw. The discussion covered how to use coding agents to produce reliable, maintainable software. Ronacher has been using Pi almost exclusively for his agentic coding since January 2026. ([X announcement](https://x.com/mattpocockuk/status/2120554967035433183))

## Simon Willison

### ty reaches production-ready status

Willison [flagged](https://simonwillison.net/2026/Dec/1/ty/) Astral's **ty** Python type checker on December 1. The post notes that migrating to ty internally at OpenAI resulted in a "median 24x speedup and 73% reduction in peak memory usage." Astral now recommends ty for production use. ([simonwillison.net](https://simonwillison.net/2026/Dec/1/ty/))

### Datasette advent calendar begins

The **datasette 1.0a46** release's headline feature is large CSV imports, which Willison plans to demonstrate in the first video of an advent calendar series running up to Christmas. ([simonwillison.net](https://simonwillison.net/2026/Dec/1/datasette-2/))

### "Three LLM Inflection Points in Twelve Months" (ongoing discussion)

Willison's November 24 keynote essay continues generating discussion. The three shifts he identified:

1. **Reliable coding agents (Nov 2025):** Claude Opus 4.5 was "the first model I used with Claude Code that usually got things right on the first try." OpenAI's GPT-5.1 Codex models produced a similar jump.
2. **Fable-class models (June–July 2026):** Starting with Claude Fable 5, these models work proactively toward goals rather than responding to prompts.
3. **3D modeling and games (Sep–Oct 2026):** Willison told Opus 5.5 his real-time strategy game "needed to be more fun." The model spent 12 hours playtesting and rebalancing.

He leaves open whether Claude Fable 5.2 represents a fourth inflection point. ([AIWeekly summary](https://aiweekly.co/alerts/simon-willison-names-three-llm-inflection-points-in-a-year), [ContentDelta](https://contentdelta.com/a/2026-11-26/simon-willison-identifies-key-llm-inflection-points))

## Other AI News

### Anthropic delays next model, publishes lattice cryptanalysis

- **Pretraining pause:** Dario Amodei announced on Nov 30 that Anthropic has pushed back pretraining of its next-generation model by at least six weeks, to January 2027, citing the need for stronger security measures. The company says it found and fixed over 18,000 security issues internally. ([MacObserver](https://www.macobserver.com/news/anthropic-delays-next-claude-model-urges-openai-and-google-to-follow/))
- **Lattice cryptanalysis:** Anthropic's four papers on quantum lattice algorithms landed yesterday. The key result is a quasi-polynomial-time quantum algorithm for some Ring- and Module-LWE problems. The Cryptography Incident Review Group calls it "galactic" — far slower than existing attacks at real key sizes. No practical impact on today's encryption. ([CBS News](https://www.cbsnews.com/news/anthropic-claude-theoretical-encryption-crack-internet-security/))

### Ronacher's AI Engineer Code Summit talk

Armin Ronacher spoke at the AI Engineer Code Summit (Nov 10–12) on "The Software Atelier." His argument: engineers should build a "workshop" before scaling output from a "software factory." His Pi agent data shows that while the core tools barely changed, 90th-percentile task runs grew from ~2.5 minutes to 14+ minutes as models improved. Daily prompts stayed flat at 120–190, but agent working time grew — human attention, not agent capability, is now the bottleneck. ([AI Engineer](https://ai.engineer/code/2026/talks/armin-ronacher), [AIWeekly](https://aiweekly.co/alerts/ronachers-pi-audit-human-attention-caps-ai-code-gains))

### Pocock's Software Factories course wraps

Matt Pocock's **Software Factories for Real Engineers** cohort (started Nov 9, 2-week async) has likely wrapped. The course covers automated review, codebase design, DDD, mutation testing, and feedback loops for building agent-driven software factories. Primarily uses Claude Code. $1,295 at full price. ([X announcement](https://x.com/mattpocockuk/status/2115538750147023323))

### Also

- **Google Antigravity ToS fixed.** Yesterday's update now allows other harnesses to call AGY, and violations only impact AGY access with an appeal path — no more Google-account-wide bans. Gemini 3.8 Flash and Argon are leaving AGY.
- **BSV publishes AI coding guardrails.** The BSV Association released "Coding With Agents," a toolkit with 38 guardrails for blockchain apps. Agents must stop and request approval before each mainnet broadcast. ([TokenPost](https://tokenpost.com/news/technology/65792))
- **Jules goes read-only.** Google's Jules coding agent shuts down on December 31, 2026.

---

*Note: This roundup was compiled via web search. Direct access to X/Twitter and several blog domains was blocked from this environment, so coverage is based on search results, secondary sources, and aggregator summaries. Links to original tweets and blog posts are included where found but may not all be directly accessible.*
