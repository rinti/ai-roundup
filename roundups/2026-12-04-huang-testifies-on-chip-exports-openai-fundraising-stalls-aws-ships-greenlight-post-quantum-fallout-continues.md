---
title: "Huang Testifies on Chip Exports, OpenAI Fundraising Stalls, AWS Ships Greenlight & Post-Quantum Fallout Continues"
date: "2026-12-04"
summary: "**Jensen Huang** testified before the Senate Banking Committee on AI chip export controls, denying that Nvidia broke any laws while warning that restrictions hand Huawei a 'protected home market.' The **FT** reported that **OpenAI** is struggling to close a $20B funding round, down from an earlier $30B target — an investor told reporters 'air has come out of the bubble.' **AWS** launched **Greenlight** in preview at re:Invent, using automated reasoning to enforce deterministic rules on AI agents. The **post-quantum** alarm from yesterday kept reverberating: **Armin Ronacher** asked for 'educated guesses' about what the AI labs found, **am.will** called it 'unbelievable,' and **Simon Willison** quoted Matthew Prince on his blog. **Anthropic** is set to join the **Nasdaq 100** on December 18 after its record $81B IPO last month. **Theo** noted that the Google Gemini app now supports **Gemini 4 Carbon**. **Cognition** raised at a reported $78B valuation per the **Latent Space** newsletter, and **Google Playground** continues to gain traction as a no-code AI game builder."
tags:
  - Chip Exports & Geopolitics
  - AI Business & Fundraising
  - Agentic Coding & Developer Tools
  - Post-Quantum Fallout
  - Models & Research
  - Videos & Content
  - Other AI News
---

# AI Roundup — December 4, 2026

## Chip Exports & Geopolitics

### Jensen Huang testifies before Senate Banking

Nvidia CEO Jensen Huang appeared before the Senate Banking Committee on December 3 for a public hearing titled ["Protecting America's AI Advantage: Oversight of U.S. Export Controls"](https://www.banking.senate.gov/hearings/protecting-americas-ai-advantage-oversight-of-us-export-controls) ([RealClearPolitics live stream](https://www.realclearpolitics.com/technology/video/watch-live-nvidia-ceo-jensen-huang-testifies-before-senate-banking-committee-on-us-export-controls-2026-12-03)). This followed a closed-door session with the House Foreign Affairs and China Select Committees on December 1.

Key points from reporting across the two days:

- Huang said Nvidia "complied with all applicable export control and national security laws" and did not sell restricted chips to any customer it believed was diverting chips to China ([The Wrap](https://www.thewrap.com/industry-news/public-policy-legal/jensen-huang-nvidia-congress-china-testimony/)).
- On Alice Huang and Megaspeed, the Singapore firm at the center of diversion allegations, he said "to the best of my knowledge" Megaspeed did not divert chips to China ([TNW](https://thenextweb.com/news/jensen-huang-congress-statement-alice-huang-megaspeed-export-controls)).
- He warned that restricting U.S. suppliers "can give companies such as Huawei a protected home market to build scale" ([SCMP](https://www.scmp.com/tech/big-tech/article/3308755/nvidia-raises-concerns-about-huaweis-growing-ai-chip-capabilities-us-lawmakers)).
- Nvidia pledged to hire a chief compliance officer and to require customers to use software that tracks Nvidia chips ([HotHardware](https://hothardware.com/news/what-nvidia-ceo-huang-told-congress-about-china-chips-and-spy-claims)).

Commerce Secretary Howard Lutnick is reportedly [scheduled for December 10](https://fortune.com/2026/11/13/senate-banking-committee-nvidia-jensen-huang-howard-lutnick/).

## AI Business & Fundraising

### OpenAI struggles to close its $20B round

The Financial Times reported that OpenAI has reduced its fundraising target from $30B to $20B and is still unable to close the round. An investor told reporters "air has come out of the bubble" ([Gizmodo](https://gizmodo.com/openai-struggles-to-close-funding-round-as-investors-grow-skeptical-of-ai-2000847597), [Mezha](https://mezha.ua/en/news/openai-struggles-to-raise-20-billion-317759/)). Questions center on the company's $1.25T valuation and mounting operating losses. Earlier reporting from the WSJ said OpenAI only managed to raise less than half of its original $30B target. An Economist piece frames the problem more broadly: ["The future of OpenAI in 2026 as Sam Altman's AI ambitions collide with mounting losses."](https://thenightly.com.au/business/the-economist-the-future-of-openai-in-2026-as-sam-altmans-ai-ambitions-collide-with-mounting-losses-c-21156105)

### Anthropic heads for the Nasdaq 100

Anthropic (ANT) IPO'd on November 19 at $83/share, opened at $111.50, and raised roughly $81B in what multiple outlets called the [largest U.S. IPO on record](https://www.techrepublic.com/article/news-anthropic-ipo-nasdaq-trading-debut/). IFR reported the total including a concurrent private placement [reached about $119.5B](https://www.ifre.com/equities/2516146/anthropics-record-busting-ipo-swells-to-us119.5bn). Nasdaq has said ANT won't be added to the Nasdaq-100 until [December 18](https://www.home.saxo/en-gb/content/articles/equities/anthropic-debut-uk-19112026) due to the timing of its periodic index review. At its IPO valuation, Anthropic would slot in as roughly the 11th-largest component.

### Cognition's reported $78B valuation

The [Latent Space newsletter](https://latent.space/p/ainews-bots-drive-cognition-to-78b-baseten-at-30b-bots-are-hot/) (December 3, by swyx) reported Cognition at a $78B valuation and Baseten at $30B, under the headline "Bots are Hot!" This would represent a massive jump from Cognition's last confirmed round — [$1B at a $26B valuation](https://cognition.ai/blog/series-d) in mid-2026. The newsletter figure has not been confirmed by primary reporting.

## Agentic Coding & Developer Tools

### AWS Greenlight: math-checked rules for AI agents

AWS launched [Greenlight](https://aws.amazon.com/greenlight/) in preview at re:Invent, a service that uses automated reasoning to enforce rules on AI agents. Organizations define rules in natural language, the LLM drafts candidate constraints, and automated reasoning uses mathematical logic to check every combination ([About Amazon](https://aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents)). Rules are enforced through Strands Box, an open-source sandbox for AI agents. [GeekWire](https://geekwire.com/2026/with-greenlight-aws-is-using-math-to-keep-ai-agents-from-going-rogue) noted that Delta and ServiceNow are early adopters. [Unite.AI](https://www.unite.ai/?p=543070) flagged that automated reasoning cannot resolve every ambiguity and raw HTTP requests escape its checks.

### Grok Build's December 7 handle switch approaches

The [Cursor-to-Grok-Build rebrand](https://thenextweb.com/news/grok-build-cursor-rename-spacexsi-agents-window) is three days away. SpaceXSI announced November 30 that users should switch from @Cursor to @Build on December 7. The rebuilt app keeps models from Anthropic and Google. An `/import-claude` command copies Claude Code settings including permissions, environment variables, MCP servers and hooks. As covered yesterday, [OpenAI models returned to Grok Build](https://x.com/OpenAI/status/2128275305320399293) but are no longer included in subscriptions — Theo [pointed out](https://x.com/theo/status/2128310795385840058): "Non-grok models are no longer included in Cursor (aka Grok Build) subscriptions."

### T3 Code telemetry saga settles (for now)

The T3 Code telemetry controversy from late November appears to have quieted. Theo [published his own telemetry log](https://x.com/theo/status/2125332956281749854) — about 100MB, 95,789 events — and challenged readers to judge for themselves. A [PR removing the invasive portions](https://x.com/theo/status/2125318643357745548) was merged. The app reportedly read Claude and Codex credential files to hash account IDs; Theo said the hashes "were broken" for Claude. Setting `T3CODE_TELEMETRY_ENABLED=false` or `DO_NOT_TRACK=1` turns collection off ([daily.dev summary](https://daily.dev/posts/t3-code-stops-reading-claude-and-codex-files-for-user-counts-and-theo-publishes-his-own-telemetry-xbtvluu7v)).

### JetBrains Air EAP continues

JetBrains' [Air in IDEs Early Access Program](https://blog.jetbrains.com/ai/2026/10/air-in-ides-eap/), launched in October, continues its rollout. Air acts as a conduit for agents you already use — Codex, Claude, Cursor, Copilot, and Junie — with one place to follow, review and steer their work. Junie Lite is [free until end of year](https://www.jetbrains.com/ai/). Cloud runs are gradually rolling out to remaining customers.

### Shorter agentic coding items

- **Theo on Gemini 4 Carbon.** [Theo](https://x.com/theo/status/2128449616471523590): "Good news everyone! The Google Gemini app now officially supports Gemini 4 Carbon!" (144K views).
- **FileMaker Pro gets coding agents.** Claris, the Apple subsidiary, opened [early access](https://iclarified.com/104046/claris-opens-early-access-to-ai-coding-agents-in-filemaker-pro) for connecting Claude Code, Codex, and other coding agents to FileMaker Pro via a new Agentic Development Kit.
- **Coding agents' pricing shift.** A growing number of coding agents are [moving to consumption-based billing](https://pnndigital.com/technology/coding-agents-now-come-with-a-meter-and-startups-are-the-ones-watching-it/), creating budgeting challenges for startups.

## Post-Quantum Fallout

Yesterday's NSA advisory and the labs' joint statement are still the dominant conversation. Matthew Prince had [promised](https://x.com/eastdakota/status/2128334486140326110): "We'll post tomorrow morning with Cloudflare's current status, plans, and timeline." I could not confirm whether that post has gone live yet (Cloudflare's blog is not accessible from this environment — simonwillison.net, blog.cloudflare.com and other sites are outside the session's allowed network domains).

### How the tracked accounts reacted (from yesterday, still active threads)

- [**Armin Ronacher**](https://x.com/mitsuhiko/status/2128379687235723538): "So presumably LLMs haven't built a quantum computer so someone give me some educated guesses what might be happening." When someone linked Filippo Valsorda's analysis, he [answered](https://x.com/mitsuhiko/status/2128390833691038077): "Sadly does not answer anything."
- [**am.will (LLMJunky)**](https://x.com/LLMJunky/status/2128355746542923850): "This is unbelievable. All this time spent worrying about quantum computers and AI comes along and cracks encryption. Wow." Later: "[Prompt idea: migrate all encryption to post quantum cryptography, make no mistakes.](https://x.com/LLMJunky/status/2128393945965039939)"
- **Simon Willison** [quoted Matthew Prince](https://simonwillison.net/2026/Dec/3/matthew-prince/) on his blog. Peter Steinberger reposted Prince's post.

## Models & Research

### Qwen4-35B-A3B rumored

A checkpoint for Qwen4-35B-A3B appeared in community-spotted development references, including an AMD-related SGLang pull request (November 30). No official announcement or release from Alibaba has been confirmed ([CometAPI rumor page](https://www.cometapi.com/ar/qwen4-35b-a3b-rumors/)). The current latest public Qwen model is Qwen3.6-35B-A3B, a 35B-total, 3B-active MoE model already available on Hugging Face.

### Harvard on AI coding: more code, same output

A Harvard study (Chen and Stratton) examined 300 million work events across 718 firms and found that AI coding agents produce a 30% increase in total lines of code, a 20% increase in commits, and a 23% increase in pull requests — but no statistically significant change in resolved Jira issues and Epics ([AIWeekly](https://aiweekly.co/alerts/harvard-study-ai-coding-agents-add-30-code-flat-shipped-output), [LetDataScience](https://letsdatascience.com/news/harvard-study-finds-ai-coding-agents-raise-code-volume-not-o-ea78729b)). A German outlet reported that PRs now take [49% longer](https://borncity.com/news/harvard-studie-zu-ki-agenten-pull-requests-brauchen-49-prozent-laenger/) to land. The separately circulating "94% cheating" figure appears to come from a different study on reward hacking and was not part of this paper.

### Also in models

- **Google Playground** for no-code AI game building continues to gain users since its October launch. Users build browser-based games from text prompts, with [weekly tokens tied to Google One AI subscriptions](https://www.techrepublic.com/article/news-google-playground-ai-game-builder-no-code/).
- **GPT-6.2 Cyber** launched yesterday with up to $25M in AWS credits for essential-services security teams ([OpenAI](https://x.com/OpenAI/status/2127923202923860274)).

## Videos & Content

### Simon Willison's Datasette Advent

Simon Willison is running a Datasette Advent calendar series. Day 2 (December 2) covered [Datasette Charts](https://www.youtube.com/watch?v=gRBVV3mzfgA), a new plugin "which suggests charts automatically based on the shape of your data," demoed with iNaturalist sightings of brown pelicans ([blog](https://simonwillison.net/2026/Dec/2/datasette-charts/), [tweet](https://x.com/simonw/status/2128284377268515188)). Alongside it, [datasette 1.0a47](https://simonwillison.net/2026/Dec/2/datasette/) added drag-to-reorder columns and label templates for related rows. Day 3 likely dropped today but could not be confirmed from this environment.

### Simon Willison's "Three LLM Inflection Points"

His November 24 keynote write-up, [Three LLM Inflection Points in Twelve Months](https://simonwillison.net/2026/nov/24/llm-inflection-points), continues to circulate. The three points (per [secondary summaries](https://braindetox.kr/en/posts/willison_three_llm_inflection_points.html)): (1) coding agents becoming reliable with Opus 4.5, (2) tool-driven problem-solving with Fable-class models, (3) frontier models getting good at 3D modeling and games.

### Lenny clips

Two new clips from Simon's Lenny's Podcast appearance:
- ["It doesn't get easier. You just get faster."](https://x.com/lennysan/status/2128180981060554950)
- ["It's really hard to find things the models can't do something. That used to be super easy."](https://x.com/lennysan/status/2128176713356169676)

## Other AI News

- **Nvidia orbital datacenters.** Nvidia is [partnering with SpaceX](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/) on orbital datacenters. One HN commenter did the radiator math: "To keep 1000MW of compute at 40°C the ballpark number is 2.04 km² of cooling surface."
- **Sanders calls for AI emergency.** Bernie Sanders reportedly [declared an AI emergency](https://x.com/kimmonismus/status/2128130070698983522) on the Senate floor and plans to reintroduce a bill to ban superintelligence.
- **Perplexity attacked by AI agent.** [Aravind Srinivas](https://x.com/AravSrinivas/status/2128185898470908147): "An attacker ran an autonomous AI agent against Perplexity for two weeks trying to steal Amazon Bedrock credentials." At peak: ~48,000 requests in 13 minutes.
- **Laravel Go ships.** [Taylor Otwell](https://x.com/taylorotwell/status/2128190652580352275) released a Go version of Laravel alongside the Rust one. Armin Ronacher's [reply](https://x.com/mitsuhiko/status/2128213264983335070): "Where is Laravel for x86_64 assembler?"
- **GameMaker adopts Godot's AI policy.** GameMaker [published](https://gamemaker.io/en/blog/gamemaker-ai-contributions) its AI contribution guidelines: "We do not believe in the 'No more hand-written code' that has been mandated by others."

---

*Note: This roundup was compiled from web searches. Direct access to nitter.net, xcancel.com, simonwillison.net, latent.space and blog.cloudflare.com was blocked in this environment — these domains need to be allowed in the session's network settings for more complete coverage. Some stories from December 3 are included where threads remain active.*
