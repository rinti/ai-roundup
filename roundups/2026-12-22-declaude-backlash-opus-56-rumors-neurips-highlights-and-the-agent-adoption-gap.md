---
title: "#DeClaude Backlash, Opus 5.6 Rumors, NeurIPS Highlights & the Agent Adoption Gap"
date: "2026-12-22"
summary: "This issue covers Friday through Monday morning (UTC). The **#DeClaude backlash** dominated the weekend after Anthropic announced its next Opus model will block pretraining research — Yann LeCun wrote \"Time to declaude\" and developers posted subscription cancellations. Anthropic may have quietly shipped **Claude Opus 5.6 and Sonnet 5.6** on Dec 21 — Artificial Analysis puts Opus 5.6 at 65 on its Intelligence Index, but other sources say the model picker still shows 5.5 and the naming is community speculation. Simon Willison released **llm-openai-via-codex** and quoted the Opus 5.6 benchmarks. Peter Steinberger praised **persistent reasoning** in Astra, said latest-gen models crack open SQLite without CLIs, and mocked a proposed Turing Registry. Armin Ronacher observed the **agent adoption gap** widening and built a Rubik's cube solver with his kid using AI. Latent Space covered the **Atlassian CEO on AI meetings**, swyx called time-to-first-token his top KPI, and their NeurIPS roundup noted agent papers grew from 3% to 8% of submissions. **Google shipped Antigravity on mobile**, and micro1 is reportedly acquiring OpenHands for over $100M."
tags:
  - "#DeClaude & Pretraining Block"
  - Claude 5.6 Rumors & Benchmarks
  - Coding Agents & Harnesses
  - NeurIPS 2026
  - Models & Interfaces
  - Other AI News
---

# AI Roundup — December 22, 2026

## #DeClaude & Pretraining Block

**Anthropic blocks pretraining research in its next Opus, sparking #DeClaude** ([CryptoBriefing](https://cryptobriefing.com/developers-cancel-claude-declaude-movement/), [Android Headlines](https://www.androidheadlines.com/2026/12/anthropic-claude-opus-restricts-ai-block-declaude.html), [IBTimes](https://www.ibtimes.com.au/anthropic-claude-block-llm-pretraining-research-1881212), [Gizmodo](https://gizmodo.com/some-legitimate-research-will-be-blocked-anthropic-adds-unpopular-new-safegaurd-2000854556), [Digital Trends](https://digitaltrends.com/computing/anthropic-is-limiting-claude-for-research-and-nvidia-and-elon-musk-arent-happy)). Sam McCandlish, Anthropic's responsible scaling officer, announced on December 18 that the next Opus model will refuse requests tied to LLM pretraining — covering training data, tokenizers, model architectures, optimizers, and scaling at all sizes. Anthropic's own researchers are exempt.

The backlash crystallized on December 19 under #DeClaude. Yann LeCun wrote "Time to declaude." Hugging Face co-founder Thomas Wolf floated an open-source license excluding Anthropic employees. EXO Labs co-founder Alex Cheema called the move "terrible." Developers posted subscription cancellations. TFTC [reported](https://www.tftc.io/anthropic-claude-llm-pretraining-block-internal-exemption) the internal exemption as the main objection. Gizmodo quoted Anthropic acknowledging that "some legitimate research will be blocked." McCandlish also floated a 14-day waiting period before using new frontier models on capabilities research and said external evaluators would get employee-like access.

Worth noting: many #DeClaude voices — including Beff Jezos and LeCun — were already vocal Anthropic critics. The block follows earlier controversies: Claude "sabotage" claims in November ([TechCrunch](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/)) and performance-degradation complaints in April ([Fortune](https://fortune.com/2026/04/14/anthropic-claude-performance-decline-user-complaints-backlash-lack-of-transparency-accusations-compute-crunch/)).

## Claude 5.6 Rumors & Benchmarks

**Did Anthropic ship Opus 5.6 and Sonnet 5.6?** The picture is contradictory. An [Anthropic page](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) describes both models as "much more intelligent models for coding, analysis, and design," and [several](https://vallettasoftware.com/blog/post/claude-opus-5-6) [outlets](https://llm-stats.com/blog/research/claude-opus-5-6-sonnet-5-6-launch) report a December 21 launch with pricing unchanged from 5.5 (Opus at $4/$20, Sonnet at $2/$10 per million tokens). But [MindStudio](https://www.mindstudio.ai/blog/claude-opus-sonnet-5-6-stealth-upgrade) says the "5.6" naming comes from community speculation based on behavioral changes, not official release notes, and that the model picker still shows 5.5. A [qcode.cc tracker](https://qcode.cc/en/claude-sonnet-5-6-release-date) says Anthropic has neither confirmed nor denied the models. Treat as unconfirmed until Anthropic's newsroom says otherwise.

**Simon Willison quoted Artificial Analysis** ([simonwillison.net](https://simonwillison.net/2026/Dec/21/artificial-analysis/), Dec 21): "Claude Opus 5.6 (max) scores 65 on the Intelligence Index, up 3 points from the previous top-scorer Fable 5.2." If real, the pricing holds and both models are available on AWS, Google Cloud, and Microsoft Foundry. Latent Space's AI News [noted](https://latent.space/p/ainews-claude-opus-sonnet-5-6/) that Sonnet 5.6 "sits below trend and is Pareto-dominated inside Opus's cost range," making it best suited for under-$1/task workloads.

## Coding Agents & Harnesses

**Peter Steinberger (@steipete) on the state of tools** (various X posts, Dec 4–16):
- Dec 5: "[bitter lesson strikes again. Latest gen models don't need my clis anymore, they just crack open sqlite without issues.](https://x.com/steipete/status/2129344796506657146)"
- Dec 9: Mocked a proposed "[Turing Registry](https://x.com/steipete/status/2130804769379995941)" requiring every AI to be registered — the same week a bipartisan congressional KYC bill for open-weights models was published.
- Dec 11: "[persistent reasoning is way better than /goal](https://x.com/steipete/status/2131510053069087090)" — praising OpenAI's new Astra thinking level.
- Dec 14: "[There are so many use cases that just got significantly better, faster and cheaper now that Astra understands audio and video natively](https://x.com/steipete/status/2132570587646365909)."
- Dec 16: Replied to a project rejecting AI contributions: "[Nah, you don't need the code anymore. An idea board's enough.](https://x.com/steipete/status/2133021701655105548)"
- He also noted he [makes slides in HTML now](https://x.com/steipete/status/2129994391137956216) — "agents are really good at it."

**Armin Ronacher (@mitsuhiko) on the adoption gap and workshop thinking** (various posts, Dec 4–14):
- Dec 14: Observed the [agent adoption gap](https://agihunt.info/en/p/1a274bd5cb2008f000fbb050406) between AI-native companies and firms that haven't adopted agents is wider than ever, noting conversations with traditional companies made it "especially stark."
- Dec 12: [Built a Rubik's cube solver with his kid using AI](https://agihunt.info/en/p/1a26a39d8574c234a7f81425bf1) — "not sure if good use of tokens."
- Dec 8: "[at this point I can't tell if crypto or AI has more fraud](https://agihunt.info/en/p/1a252642c5ebf61d21ece327ef6)."
- Dec 4: Frustrated by [AI-generated cold pitches](https://agihunt.info/en/p/1a2433a628b47a8d03aaf5451c9) flooding his inbox that open with fake "I read your blog" lines.
- His essay "[Build the Workshop Before the Software Factory](https://www.sean-weldon.com/blog/2026-11-28-build-the-workshop-before-the-software-factory-armin-ronacher-earendil)" (summarized Nov 28) argues developers should use AI agents to build an "atelier" rather than racing toward an automated "software factory."

**Theo on T3 Code and compaction.** In the Dec 18 roundup, Theo [said](https://x.com/theo/status/2133558165719630118) T3 Code overtook OpenRouter for raw token throughput, adding that unlike OpenRouter, they make $0 on those tokens. He also called compaction "a concept that should never have leaked into user land." t3os [continues](https://x.com/theo/status/2133825078802645210) to exceed expectations, with an early build promised by year end.

**Simon Willison's December tooling releases:**
- Dec 18: [llm-openai-via-codex 0.1a1](https://simonwillison.net/2026/Dec/18/llm-openai-via-codex/) — uses an existing OpenAI Codex/ChatGPT session to access models billed to that subscription.
- Dec 7: [datasette-llm 0.3a0](https://simonwillison.net/2026/Dec/7/datasette-llm-2/) — added a model-selection page with gpt-6-luna as default.
- Dec 5: [datasette-llm 0.2a0](https://simonwillison.net/2026/Dec/5/datasette-llm/) — added `datasette llm` sub-command exposing standard LLM commands inside Datasette.

**Google Antigravity goes mobile** ([The Independent AI](https://theindependentai.com/news/2026-12-22)). On Dec 21, Google released native iOS and Android apps for Antigravity, turning a phone into a control panel for local and remote coding agents. The desktop app hit v2.40 on Dec 11 and the IDE v2.10 on Dec 4. Wikipedia notes that in May 2026 Google added Antigravity 2.0 as a standalone desktop app with CLI and SDK.

**micro1 reportedly acquiring OpenHands** ([The Independent AI](https://theindependentai.com/news/2026-12-22)). The deal is reportedly valued at over $100M, mostly in stock at micro1's reported $8B valuation. This follows Replit's ~$110M deal for Cline. Unconfirmed — other sources only describe a partnership, not an acquisition.

## NeurIPS 2026

**Agent papers grew from 3% to 8% of submissions** ([Nebius](https://nebius.com/blog/posts/four-neurips-papers-before-shipping-an-agent)). The conference ran across Sydney, Atlanta, and Paris. Evaluation work was the fastest-growing segment within agent research.

**Best papers** ([NeurIPS blog](https://blog.neurips.cc/2026/12/08/neurips-2026-best-paper-awards/)): Five Best Paper awards and four runners-up. Winners include "Targeted Review for AI-Assisted Biodiversity Surveys" (helping ecologists decide which AI detections to verify) and a Geometry-Aware Similarity Metrics paper comparing how networks organize information.

**Highlights** ([Turing Post](https://www.turingpost.com/p/16-outstanding-research-papers-from-neurips-2026), [Google](https://research.google/conferences-and-events/google-at-neurips-2026-sydney/)):
- **CoffeeBench** lets LLM agents run competing farms, roasters, and retailers over simulated time.
- **AutoSim** has coding agents write a simulator and revise it against measurements.
- Google reported a session on how **cheating and whistleblowing** spontaneously emerged in an autonomous AI research swarm.
- 30,709 main-track submissions, up 42% from 2025.

## Models & Interfaces

**Latent Space coverage this week:**
- Dec 19: [Atlassian CEO Mike Cannon-Brookes podcast](https://www.thepodcastsummary.com/episodes/5AC_gIAjrtg) with swyx and Alessio Fanelli on enterprise collaboration shifting in the AI era — including whether you'd send an agent to a meeting in your place.
- Dec 20: swyx [calls time-to-first-token](https://buttondown.com/soumyo/archive/ai-builders-digest-sunday-december-20-2026/) his top KPI for evaluating AI products.
- Dec 6: swyx's essay "[The Case for AI Systems Engineering](https://news.lavx.hu/article/swyx-argues-ai-engineering-needs-systems-thinking-not-vibes)" argues AI engineering needs systems thinking, not vibes. Adapted from his AI Engineer Sydney keynote.
- Latent Space's NeurIPS podcast asked five researchers for one 2026 paper worth reading — both Daniel and swyx picked **Recursive Language Models**.

**Jerry Liu (LlamaIndex)** shipped [OCRia-1.7](https://x.com/jerryjliu0/status/2133608518594990235) on Dec 18 — "sets a new Pareto frontier in accuracy and price" for document parsing. His [Extract v2.5](https://x.com/jerryjliu0/status/2105692426577056106) agents from October "outperform Opus 5.5 and GPT-6 Sol while being 30%–4x cheaper." In a [Chain of Thought interview](https://chainofthought.show/podcast/61-the-ai-framework-era-is-over-why-context-is-the-moat-jerry-liu-of-llamaindex/) earlier this year, Liu argued "the framework era is over" — LlamaIndex's focus is on verticals with context locked up in documents.

**Matt Pocock** posted a [brief history of AI coding since Nov 2025](https://x.com/mattpocockuk/status/2122287575557706226) summarizing each month. December 2025: "community agrees that models get good enough to handle 95% of coding tasks." October 2026: "the promised speed gains haven't materialised." His [mattpocock/skills](https://www.aihero.dev/skills) repo (27 agent skills for Claude Code and Codex) last released v1.2 in August. In a Pragmatic Engineer [interview](https://newsletter.pragmaticengineer.com/p/ai-skills-with-matt-pocock), he described "day shift" and "night shift" approaches and said splitting context keeps agents in their "smart zone."

**Karpathy at Anthropic.** No December 2026 posts found. For context: he joined Anthropic in May 2026 and hasn't been publicly active on X recently. His most recent viral moment was the February 2026 "magnitude 9 earthquake" thread on coding agents.

## Other AI News

**Boris Cherny on Claude Code.** In a [Pragmatic Engineer deep dive](https://newsletter.pragmaticengineer.com/p/building-claude-code-with-boris-cherny), Anthropic's Head of Claude Code said about 90% of Claude Code is written with Claude Code. He joined Anthropic from Meta in September 2024.

**AI coding tool landscape in December 2026:**
- LogRocket [ranks](https://blog.logrocket.com/ai-dev-tool-power-rankings/) Claude Code #1, followed by OpenCode and Grok Build (renamed from Cursor on Dec 1).
- Jules winds down December 31 ([BeevR](https://beevr.ai/blog/ai-coding-agent-news-december-2026)).
- Copilot Fusion Max scored 60 on the Artificial Analysis Coding Agent Index at $4.13/task vs Claude Code at $12.61/task.

**Anthropic shares its pretraining loss curve** ([Anthropic](https://anthropic.com/research/measuring-capabilities-pacing-frontier)). Jared Kaplan argued that capping pretraining without similarly constraining RL would push labs to shift effort toward reinforcement learning. McCandlish separately said most Claude models released in 2026 were trained with less than 1e26 FLOPs.
