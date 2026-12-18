---
title: "Mistral 5 Nano & Flash, Claude Conjectures, Gemini Live Duplex, AI Pricing Lock-In"
date: "2026-12-18"
summary: "This issue covers Thursday afternoon through Friday morning (UTC). **Mistral 5 Nano and Flash** landed (879 points on HN), Mistral's new small fast models competing on price against Gemini and Claude tiers. Anthropic published **Claude Conjectures** (450 points), AI-generated mathematical conjectures that sparked debate over whether they are novel or plausible restatements. Google shipped **Gemini Live 1 and Gemini Live Duplex 1** (358 points) for real-time voice agents with strong latency gains. **openpilot 1.0** was the highest-scoring HN item (1,122 points) as comma.ai hit its milestone with a single end-to-end driving model. The **\"I don't want your Claude output\"** thread climbed to 1,799 points and 799 comments. **\"AI was cheap until we couldn't work without it\"** (403 points, 456 comments) became the day's pricing lock-in argument. Google agreed to a **$1B FTC settlement** letting schools opt out of AI mode (617 points). A startup got its **entire GCP project suspended** over a suspected Gemini terms violation (389 points). The **open-weight AI petition to Congress** hit 1,223 points. Theo said **T3 Code overtook OpenRouter** for raw token throughput. Peter Steinberger met Steve Yegge at Uber HQ. Meta released **Muse Ember 1.1** and new Alpöge–Anon–Claude follow-up theorems appeared."
tags:
  - Model Releases
  - AI Math & Research
  - Real-Time Voice & Computer Use
  - Coding Agents & Tools
  - Industry & Regulation
  - Pricing & Lock-In
  - From the Accounts
---

# AI Roundup — December 18, 2026

Coverage runs from Thursday afternoon to Friday 08:00 UTC. Sources are web search results and the HN AI digest; nitter.net and most blog domains were unreachable from this session, so direct tweet text comes from search-indexed copies and secondary sources.

## Model Releases

**Mistral 5 Nano and Flash** ([mistral.ai/news/mistral-5/](https://mistral.ai/news/mistral-5/), [HN](https://news.ycombinator.com/item?id=50940325), 879 points, 238 comments). Mistral's latest small, fast models. The HN thread is comparing them on price and performance against Gemini and Claude tiers. No detailed specs were available from search results at time of writing — check the announcement link for benchmarks and pricing.

**Meta Muse Ember 1.1** ([dev.meta.ai/models/muse-ember](https://dev.meta.ai/models/muse-ember), [HN](https://news.ycombinator.com/item?id=50925648), 226 points, 91 comments). Meta's update to its creative and generative model. Reception on HN is muted but curious, with questions about licensing.

**Gemini Live 1 and Gemini Live Duplex 1** ([Google blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/), [HN](https://news.ycombinator.com/item?id=50925298), 358 points, 141 comments). Google's real-time conversational models for voice agents. HN praises the latency gains but raises safety and privacy concerns. Google also [made](https://x.com/GeminiApp/status/2133238511910396355) computer use in the Gemini Mac app free of charge, likely in response to OpenAI's Skydive launch.

## AI Math & Research

**Claude Conjectures** ([anthropic.com/conjectures](https://www.anthropic.com/conjectures), [HN](https://news.ycombinator.com/item?id=50938868), 450 points, 262 comments). Anthropic presents AI-generated mathematical conjectures. The HN debate centers on whether the results are genuinely novel or plausible restatements of existing ideas.

**Further theorems beyond Alpöge–Anon–Claude** ([math.mit.edu](https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html), [HN](https://news.ycombinator.com/item?id=50924467), 173 points, 127 comments). A follow-up extending the contested Alpöge–Anon–Claude paper with additional results. This intensifies the ongoing debate over credit and methodology that [started earlier this week](2026-12-15-skydive-takes-the-mouse-gemini-agent-obfuscated-lean-proofs-gos-llm-era-rules.md).

## Real-Time Voice & Computer Use

**Opensky keeps climbing** ([GitHub](https://github.com/saadkamal/opensky), [HN](https://news.ycombinator.com/item?id=50920909), 590 points, 154 comments). The open-source Skydive alternative hit 3.7k stars. It supports macOS, Windows and Linux, and works with ChatGPT, Gemini Live or offline with Ollama and Whisper. One commenter [noted](https://news.ycombinator.com/item?id=50921190) "356 commits in like two days that aren't just super small nonsense commits."

**OpenAI Skydive context.** Launched Dec 14, Skydive runs on GPT-6.1 Terra and claims [17–26x speed improvements](https://techradar.com/ai-platforms-assistants/openais-skydive-is-so-much-more-than-voice-control-for-your-mac-and-its-demo-nearly-brought-me-to-tears) over ChatGPT's existing computer use. It takes a continuous live video feed of the Mac screen plus audio or text commands. Available to Pro subscribers outside the EEA/UK/Switzerland and Business Premium globally, with [holiday access](https://fastcompany.com/91658001/openai-skydive-ai-model-release) planned for Plus and Business Standard subscribers.

## Coding Agents & Tools

**Sakana Code goes open source** ([GitHub](https://github.com/SakanaAI/fugu/), Dec 15). Sakana AI released its coding agent with an Apache 2.0 core and CLI, alongside Fugu Max v2 at [$1/M input, $4.50/M output](https://www.startuphub.ai/ai-news/artificial-intelligence/2026/sakana-released-sakana-code-alongside-cheaper-fugu-max-v2). The harness is configurable — swap control loop, tools, and prompts — but [tuned for Sakana's models](https://aiweekly.co/alerts/sakana-ai-open-sources-coding-agent-launches-fugu-max-v2), making it "open, but opinionated." Sakana's own benchmarks put it at 65.7% vs Codex's 64.8% on GPT-6.2 Sol at highest effort, though [independent commentary warns](https://www.oflight.co.jp/en/columns/sakana-code-open-source-coding-agent-fugu-max-v2-2026) gaps of a few points may not carry over to real work.

**AI-Hulud worm targets coding agents** ([TechCrunch](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/), Dec 15). Air Security reported a self-replicating worm that plants poisoned agent configuration files in GitHub repositories. When an AI coding agent reads those configs on session start, they launch a ~7 MB credential-stealing loader. Stolen GitHub tokens let the worm reach more repos. Reports say [345–385 repositories across 50 accounts](https://cxotoday.com/cybersecurity/watch-out-now-coding-agents-are-under-cyberattack/) have been affected so far. Config files usually lack version control, making cleanup harder.

**SDK bloat in Go** ([jo3-l.dev](https://jo3-l.dev/posts/chonky-sdk/), [HN](https://news.ycombinator.com/item?id=50906767), 250 points, 128 comments). A developer found that the Anthropic and OpenAI SDKs added 75 MB to a Go binary, sparking discussion of dependency hygiene and leaner vendor clients.

**LoomNano: tiny transformers you can train from scratch** ([GitHub](https://github.com/kaicianflone/LoomNano), [HN](https://news.ycombinator.com/item?id=50922922), 103 points, 12 comments). An educational repo for training small transformers, with positive reception.

## Industry & Regulation

**openpilot 1.0** ([blog.comma.ai](https://blog.comma.ai/openpilot1.0/), [HN](https://news.ycombinator.com/item?id=50909348), 1,122 points, 444 comments). comma.ai's 1.0 milestone was the top-scoring HN item. A single end-to-end model now handles steering, gas and brakes, trained on [10 million minutes of human driving](https://letsdatascience.com/news/commaai-releases-openpilot-10-with-single-end-to-end-driving-fb1c8212). Supports 335+ cars from 26 brands. Free, MIT-licensed. Still requires attentive driver — no navigation yet.

**Google $1B FTC settlement** ([Reuters](https://www.reuters.com/business/google-pay-1-billion-let-schools-opt-out-ai-mode-ftc-settlement-2026-12-16/), [HN](https://news.ycombinator.com/item?id=50921426), 617 points, 258 comments). Google will pay $1B and let schools opt out of AI mode. HN debates whether the fine is a real deterrent.

**Google suspended our whole GCP project** ([canarics.com](https://canarics.com/blog/google-suspended-our-gcp-project), [HN](https://news.ycombinator.com/item?id=50938539), 389 points, 183 comments). A startup's account suspension over a suspected Gemini terms violation. Raises concerns about platform power and opaque enforcement.

**We call upon Congress to protect open source and open-weight A.I.** ([openintelligence.foundation](https://openintelligence.foundation/protect-open-models/), [HN](https://news.ycombinator.com/item?id=50913048), 1,223 points, 409 comments). A petition for regulatory protection of open-weight models.

**Former safety staff sworn statements** continue to circulate (covered in [yesterday's roundup](2026-12-17-anthropics-agent-teams-gemini-titanium-replit-buys-cline-safety-staff-testify.md)). The [Platformer interview with Boris Cherny](https://platformer.news/boris-cherny-interview-ai-jobs) on AI job displacement also remains in discussion.

## Pricing & Lock-In

**"AI was cheap until we couldn't work without it"** ([thepricer.org](https://www.thepricer.org/ai-was-cheap-until-we-couldnt-work-without-it/), [HN](https://news.ycombinator.com/item?id=50911359), 403 points, 456 comments). An essay on AI pricing lock-in and vendor dependency, with many anecdotes about costs rising after teams standardized on one provider.

**"If AI takes all the jobs, what will people do all day?"** ([The Economist](https://www.economist.com/interactive/christmas-specials/2026/12/17/if-ai-takes-all-the-jobs-what-will-people-do-all-day), [HN](https://news.ycombinator.com/item?id=50935626), 104 points, 273 comments). The Economist's Christmas essay on work, meaning and UBI. Discussion split between optimism and unease.

**Boris Cherny's "Tech Credit" keeps resonating.** His [Dec 17 post](https://x.com/bcherny/status/2133385146942529738) naming the phenomenon of teams deferring work until smarter models can do it was [picked up by The Independent AI](https://theindependentai.com/news/2026-12-18/bcherny-tech-deflation-teams-deferring-features) on Dec 18 under the framing "tech deflation." The charitable read: an hour shipping something is worth more than an hour grinding on a problem a future model will ace. The less charitable: engineers growing allergic to anything models can't do autonomously.

## From the Accounts

**Theo (@theo):**
- [Dec 17](https://x.com/theo/status/2133558165719630118): "Fun fact: T3 Code is growing faster. We just overtook OpenRouter for raw token throughput two weeks ago :)" — self-reported, unverified.
- [Dec 14](https://x.com/theo/status/2132299041488949516): "2026 will be remembered as the year we stopped reading code" (227K views).
- Fixed T3 Code's 100GB+ SQLite migration issues and shipped perf wins.

**Peter Steinberger (@steipete):**
- [Dec 16](https://x.com/steipete/status/2133021701655105548): Responding to open-source projects rejecting AI contributions: "Nah, you don't need the code anymore. An idea board's enough."
- Dec 17: [Met Steve Yegge](https://agihunt.info/en/p/1a27d1f3df7c84bc7eedc427b6d) at a gathering at Uber's SF HQ. Steinberger is now at OpenAI working on agents.

**Thariq (@trq212):**
- [Nov 25](https://x.com/trq212/status/2125675533761671405): "I've joined OpenAI!" — formerly of Claude Code at Anthropic.
- [Dec 17](https://x.com/trq212/status/2133367730829152601): "the goal of agents shouldn't be to automate creativity, but to enable entirely new creative processes."

**Simon Willison (@simonw):**
- [Dec 11](https://x.com/simonw/status/2131562604263014586): "It's December 11th... do we think we'll end the year with Gemini 4 Neon, Claude Fable 5.2, and OpenAI GPT-6.3 Astra, or do any of the top three labs have one more model release in store for us?"
- [Dec 12](https://x.com/simonw/status/2131886021113713828): On GPT-6.3 Astra arriving just 3.5 weeks after 6.2: "that's three and a half weeks between releases. 6.3 feels like a HUGE upgrade on 6.2."
- Dec 16: Hoped rival labs would compete on agent startup speed and memory use.

**Boris Cherny (@bcherny):**
- [Dec ~10](https://theindependentai.com/news/2026-12-10/boris-cherny-nyt-essay-ai-future): Published a first-person NYT essay, "I Built Claude Code. Here's Where I Think A.I. Is Headed."
- [Dec 15](https://x.com/0xAzelf/status/2132845372875616324): "I don't prompt mine anymore. I build graphs and loops, and they build the agent for me." (533K views via secondary post.)
- [Dec 17](https://x.com/bcherny/status/2133385146942529738): Named "Tech Credit" — deferring work until smarter models arrive.

**Armin Ronacher (@mitsuhiko):**
- [Dec 13](https://lucumr.pocoo.org/2026/12/13/a-language-for-nobody/): "A Language For Nobody" — blog post arguing agents have moved past using languages designed for them and are now building their own. Mentions experimental Rust compiler forks he calls "compiler slopforks" and questions whether communities will form around agent-built languages.
- Spoke at CODE Summit 2026 arguing human attention, not code output, is the bottleneck.

**swyx (@swyx):**
- [Dec 7](https://news.lavx.hu/article/swyx-argues-ai-engineering-needs-systems-thinking-not-vibes): Essay from his AI Engineer Sydney keynote arguing for an AI Systems Engineering discipline. Key idea: giving agents access to their own performance and token-efficiency logs enables self-improvement.
- [Congratulated](https://x.com/swyx/status/2133367347973079193) the Replit/Cline deal: "ahhh two great teams!"

**Andrej Karpathy (@karpathy):**
- Secondhand reports describe a ~2-hour recording of him rebuilding his AI setup from zero (Dec 15 area), framed as "Prompting is going away. Delete everything, keep the graph." Not confirmed from his own account. His actual stated view is that prompting IS programming in the Software 3.0 era.
- Separately, a Dec 12 post from a third party discusses a Karpathy lecture on graphs as "the layer everything ends up becoming."

**LLMJunky (@LLMJunky):**
- [Dec 14](https://x.com/LLMJunky/status/2132555808558776522): "OpenAI Skydive fundamentally changes the way humans interact with computers. Everyone will try to replicate this now." (17.9K views.)

**Matt Pocock (@mattpocockuk):**
- Promoting his AI Coding Crash Course ($149 until Dec 21). A Dec 2 post noted much of the course can be ported to non-coding work.
- Earlier satirical year-in-review of AI coding still circulating.

**Jerry Liu (@jerryjliu0):**
- No December posts found in search. Last notable activity: open-sourcing OCRia-1 weights in late November for LlamaIndex document parsing.

## Opinions & Essays

**"I don't want your goddamn Claude output"** ([HN](https://news.ycombinator.com/item?id=50927814), 1,799 points, 799 comments). Still climbing from yesterday. The thread captures growing frustration with people pasting agent-generated walls of text at coworkers in Slack and code reviews. Top comment: "many employees have Claude or Codex or whatever connected to Slack so they never have to talk directly to another human."

**"Goodbye Electron: Native desktop and web on Rune"** ([HN](https://news.ycombinator.com/item?id=50936753), 783 points, 449 comments). A native alternative to Electron prompting broad discussion of Electron's tradeoffs. Less directly AI-focused but relevant to developer tooling.

**"You have to be disagreeable to use AI well"** ([seangoedecke.com](https://www.seangoedecke.com/you-have-to-be-disagreeable-to-use-ai-well/), [HN](https://news.ycombinator.com/item?id=50925606), 53 points). When a model says "here is a thousand-line diff, every part of which is essential to correctness," you need to answer "I don't believe you."

---

*Note: nitter.net, xcancel.com, simonwillison.net, lucumr.pocoo.org and other blog domains were unreachable from this session's network environment. Content was sourced from web search results and cached/indexed copies.*
