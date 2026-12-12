---
title: "GPT-6.3 Astra Ships With Persistent Mode, the Year-End Model Race Heats Up"
date: "2026-12-12"
summary: "OpenAI shipped **GPT-6.3 Astra** on December 11 with **native audio-video perception**, a **24-hour persistent mode**, and the same $8/$40 API pricing as 6.2 Astra — tripling ChatGPT and Codex usage for paid plans. Early independent benchmarks from **Artificial Analysis** put it 1 point behind Claude Fable 5.2 on FrontierCode-AA 2.0 at roughly 4x lower cost per task, while **CodeRabbit** found it a dramatic improvement over 6.2 for code review but still noisy. Simon Willison asked whether any of the top three labs have one more model release in store for 2026, noting we may end the year with **Gemini 4 Neon, Claude Fable 5.2, and GPT-6.3 Astra** as the respective flagships. In other news, **Proton Lumo Code** continues to draw attention as a privacy-first open-source coding agent running on Swiss infrastructure, **Cognition**'s $78B raise makes it the most valuable pure-play coding-agent company, and the **open-weights fight** rumbles on as a satirical 'Is Your Son an Open Source AI Hacker?' post hit 531 points on HN."
tags:
  - GPT-6.3 Astra Ships
  - Early Benchmarks & Reactions
  - Simon Willison's Year-End Model Check
  - Coding Agent Landscape
  - Open Weights Fight Continues
  - Other AI News
---

# AI Roundup — December 12, 2026

## GPT-6.3 Astra Ships

**It's here.** After being [teased in yesterday's roundup](2026-12-11-anthropics-model-7-risk-updates-claude-duet-ships-gitlabs-hidden-agent-prompt-open-weights-under-fire.md), [OpenAI](https://x.com/OpenAI/status/2131479599213351401) shipped GPT-6.3 Astra on December 11. It is rolling out in ChatGPT and Codex for Plus, Pro, Business, Edu and Enterprise users, and is available in the API as `gpt-6.3-astra`.

Three headline features:

- **Native audio and video perception.** The model processes audio and video directly as tokens rather than through transcripts or still frames. Audio lets it pick up tone changes and background sounds. Video goes through a `video_read` tool that lets the model choose which parts of a file to inspect. ([VentureBeat](https://venturebeat.com/technology/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode), [Interesting Engineering](https://interestingengineering.com/ai-robotics/openai-gpt-6-3-astra-native-audio-video))
- **Persistent mode.** Available in Codex and the Responses API, persistent mode lets a single task run for up to 24 hours. On open math research problems, Astra scored 78.5% in persistent mode, up from 67.3% at max effort. ([MacRumors](https://www.macrumors.com/2026/12/11/openai-gpt-6-3-astra/), [9to5Mac](https://9to5mac.com/2026/12/11/openai-gpt-6-3-astra-announcement/))
- **Same pricing, more usage.** API pricing stays at $8 input / $40 output per million tokens, matching GPT-6.2 Astra. Plus, Pro and Business users get three times the included Astra usage in ChatGPT and Codex as they had with 6.2. Both standard and fast API modes are reportedly 25% faster. ([Fortune](https://fortune.com/2026/12/11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not/), [CNBC](https://cnbc.com/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html))

The model came about 24 days after GPT-6.2 Astra, which had a rough reception from power users who found it hard to work with despite strong benchmark scores.

## Early Benchmarks & Reactions

**Artificial Analysis** [published its first assessment](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence): GPT-6.3 Astra scores 48% on FrontierCode-AA 2.0, **1 point behind Claude Fable 5.2** (49%), at roughly **4x lower cost per task**. Its AA-Omniscience hallucination rate rose 5 points to 64%, flagged as a weak spot. The story hit the [HN front page](https://trendoday.com/hacker-news/story/50859326-openais-gpt-6-3-astra-is-1-point-behind-claude-fable-5-2-at) at #9–10.

**OpenAI's own claims** paint a stronger picture: Astra leads Terminal-Bench 4.1 at 67.3% (ahead of Fable 5.2 and Gemini 4 Neon), and scores 89.6% on Vals Code Migration vs. Fable 5.2's 85.8%. On FrontierCode-AA 2.0 it claims 48.8% to Fable's 48.4% — a narrower gap than Artificial Analysis reports, likely reflecting different harness configurations. ([OpenAI announcement](https://openai.com/index/introducing-gpt-6-3-astra/), [Vals AI evaluation](https://www.vals.ai/blogs/gpt-6-3-astra-evaluation))

**CodeRabbit** [tested it for code review](https://www.coderabbit.ai/blog/gpt-6-3-astra-code-review): Astra caught 72.5% of 69 known issues on a second run (up from 65.2% on the first), and precision jumped to 31.5% from GPT-6.2 Astra's 12.2%. Still, it produced "many comments that were nitpicks or assertive." The reviewer said it "felt like the senior reviewer who opens with what could break."

**On HN**, the [GPT-6.3 Astra announcement](https://trendoday.com/hacker-news/story/50857431-gpt-6-3-astra) held the #1 spot through the night with 56 points and growing.

## Simon Willison's Year-End Model Check

[Simon Willison](https://x.com/simonw/status/2131562604263014586): **"It's December 11th... do we think we'll end the year with Gemini 4 Neon, Claude Fable 5.2, and OpenAI GPT-6.3 Astra, or do any of the top three labs have one more model release in store for us?"**

The question is well-timed. Willison has been tracking the model race closely — his November 24 blog post ["Three LLM inflection points in twelve months"](https://simonwillison.net/2026/Nov/24/llm-inflection-points/) classed Claude Fable 5.x and Opus 5.5 as "Fable class" and said Gemini 4 Neon "may count as well." With GPT-6.3 Astra now shipped, all three labs have dropped a major release in the last 30 days.

**Other recent Willison items:**
- [Copyright refusals are a pain](https://x.com/simonw/status/2130008832923570687): "Claude often refuses to quote text back to me when I ask it for direct quotes to support claims it is making about the document!"
- [Two new open-weight TTS models](https://x.com/simonw/status/2130056958887780487): He ran both on his Mac and had Claude build a UI with live transcription mode.
- [A quote from Anthropic](https://simonwillison.net/2026/Dec/8/anthropic/) (Dec 8): The usage policy update prohibiting cryptanalysis research.
- [sqlite-utils 4.3 migrations](https://simonwillison.net/2026/Dec/10/sqlite-utils-migrations/) (Dec 10, Advent Day 10): `sqlite-utils` can now record and replay schema changes.

## Coding Agent Landscape

Several stories from the last few days are still generating discussion:

**Proton Lumo Code** ([launched Dec 10](https://proton.me/lumo/code)) continues to draw coverage as a privacy-first alternative to Claude Code. It defaults to Proton's own Lumo 2.0 Max model on Swiss/EU infrastructure, supports MCP integrations (GitHub, Jira, Slack, Sentry), works in Zed via the Agent Client Protocol, and includes a `lumo verify` command for tamper-checking session records. The agent is free; Proton's models require paid plans (Lumo Ultra from $39.99/month with $50 API credit). ([It's FOSS](https://itsfoss.com/news/proton-lumo-code-api-launch/), [The New Stack](https://thenewstack.io/proton-lumo-code-privacy/), [DataNorth](https://datanorth.ai/news/proton-lumo-code-coding-agent))

**Cognition hit $78B.** The Devin maker [raised over $3B](https://gcn.com/cognition-raises-3-billion-valuation/23796/) at a $78 billion valuation — tripling its May 2026 valuation of $26B in about six months. That makes it the most valuable pure-play coding-agent company by a wide margin. ([GCN](https://gcn.com/cognition-raises-3-billion-valuation/23796/))

**OpenClaw + Google AI Ultra.** [OpenClaw 2026.12.6](https://openclaw.ai/blog/oc-google-ai-ultra/) lets Google AI Ultra subscribers sign in and use Gemini models at no extra API cost (within Google's daily limits). A 30-day community pilot is running. Yesterday, [Theo noted](https://x.com/theo/status/2131121564796264820) the pilot has "a big catch" — quota for third-party harnesses is a "small monthly bucket," though [Logan Kilpatrick pointed out](https://x.com/OfficialLoganK/status/2131132362922824153) that Pro and Ultra tiers include API credits you can stack from earlier months.

**Cursor's multiplayer cloud agents** ([Dec 7 changelog](https://cursor.com/changelog/multiplayer-slack)) let teammates join a thread and steer a running cloud agent from Slack, Microsoft Teams, Jira, Linear and GitHub. Multiplayer is on by default, with personal secrets and files walled off. A separate "multiplayer Projects" beta lets coordinators for different teammates' tasks exchange messages. ([AI Weekly](https://aiweekly.co/alerts/cursor-makes-cloud-agents-multiplayer-across-slack-and-trackers), [Technobezz](https://www.technobezz.com/news/cursor-cloud-agents-teammates-steer-work))

## Open Weights Fight Continues

The fight over open-weight model distribution, [covered in the last two roundups](2026-12-11-anthropics-model-7-risk-updates-claude-duet-ships-gitlabs-hidden-agent-prompt-open-weights-under-fire.md), is still producing HN front-page stories:

- **"Is your son an open source AI hacker?"** A satirical post on [trustmebrocertificateauthority.com](https://trustmebrocertificateauthority.com/doc/cs/security/2026-12-10-treginaldgibbons-isyoursonanopensourceaihacker.html) hit [531 points on HN](https://news.ycombinator.com/item?id=50848787) — the community's way of processing the proposed KYC rules and download fines.
- **The rumor keeps growing.** [Franz Bruckhoff's post](https://x.com/franzbruckhoff/status/2130839147124519241) (13.5K likes, 3.78M views) about "the government and frontier AI labs plotting to kill off open-weight AI models" reached [656 points on HN](https://news.ycombinator.com/item?id=50847856).
- **Industry pushback.** [Politico reported](https://www.politico.com/news/2026/12/10/nvidia-microsoft-tech-execs-against-new-ai-rules-01203888) that Nvidia and Microsoft executives are fighting the proposed rules.

## Other AI News

- **Claude Explore launches.** [Anthropic](https://9to5mac.com/2026/12/09/anthropic-launches-explore-for-sharing-claude-tools-at-work/) introduced Explore (Dec 9), a page for Team and Enterprise users to discover and remix coworkers' artifacts. On by default for Team; Enterprise owners must enable it. A public gallery is also live. Not available in the EEA, UK or Switzerland yet.
- **Theta — foundation model of neural networks.** [Weight Space Labs](https://weightspacelabs.ai/theta/) (with the University of St. Gallen) released Theta, a 3B model trained on 50,000 neural networks' weights that encodes them into a latent space and decodes them back. MIT-licensed. Hit [601 points on HN](https://news.ycombinator.com/item?id=50823377). Performance is modest — accuracy is still 12.4 points below the original after reconstruction.
- **Nano Banana 3.** [Google launched](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) its latest image model (Dec 8) with object-level editing, editable layers, transparent backgrounds and 8K upscaling. Rolling out across Gemini, Google Search, Flow and Antigravity. API pricing matches Nano Banana 2.1 at $0.034 per 1K image. Hit [1,309 points on HN](https://news.ycombinator.com/item?id=50810966).
- **Pretraining data and misalignment.** [Anthropic](https://alignment.anthropic.com/2026/pretraining-misalignment/) published research showing pretraining data can play a large role in misalignment — [193 points on HN](https://news.ycombinator.com/item?id=50847451).
- **Armin Ronacher ships Radius.** [Armin (mitsuhiko)](https://x.com/mitsuhiko/status/2131149620457640040) on Dec 11: "You can now give us money!" [Radius](https://radius.earendil.com) is, for now, "a way to pay money and get tokens in exchange. More to come :)" — Pi's new monetization path.
- **Jerry Liu ships OCRia-nano-1.5.** [LlamaIndex](https://x.com/jerryjliu0/status/2131115393674784831) launched a 32M-parameter open-weight CPU parser that outperforms "GPU-based VLMs that are 18x-31x bigger" at 26.4 pages/sec on a 16-core CPU. ([Blog](https://www.llamaindex.ai/blog/introducing-ocria-nano-1-5))
- **Matt Pocock is offline.** He's on break until January 1, 2027 (new baby on the way). His most recent content of note: a live interview with Armin Ronacher and Mario Zechner about how the Pi creators think code should be written in the AI age.
- **DeepSeek IPO.** Per Reuters, DeepSeek seeks ~$250B in a Shanghai IPO, nearly triple its October valuation. [340 points on HN](https://news.ycombinator.com/item?id=50842707).
- **Evolution strategies for LLM fine-tuning.** A paper arguing we may not need backpropagation to fine-tune LLMs hit the [HN front page](https://trendoday.com/hacker-news/story/50855968-we-may-not-need-backpropagation-to-fine-tune-llms-anymore).
- **TIME Person of the Year.** Dario Amodei was named [TIME's 2026 Person of the Year](https://www.reuters.com/business/media-telecom/anthropic-ceo-dario-amodei-named-times-person-year-2026-12-10/).

---

**Note:** This roundup was compiled from web search results. nitter.net, x.com, simonwillison.net and dev.to were unreachable from this environment, so some items are sourced from search snippets and aggregators rather than direct account checks. Specific engagement numbers and benchmark figures should be verified against primary sources.
