---
title: "Claude 5.6 Ships, Anthropic Blocks Pretraining Research & Boris Cherny Declares Software Singularity"
date: "2026-12-23"
summary: "Anthropic released **Claude Opus 5.6 and Sonnet 5.6** on December 21, priced the same as their predecessors with a 1M-token context window and 128K max output. Simon Willison reviewed them positively but sharply criticized Anthropic's new **pretraining research block**, which prohibits using Claude to advance LLM pretraining — a policy that drew condemnation from Elon Musk, Mistral's Arthur Mensch, Yann LeCun, Nvidia and Hugging Face under the hashtag #DeClaude. Claude Code creator **Boris Cherny** published an essay arguing we've entered a 'software singularity' where building software is now faster than planning it, claiming Claude writes over 80% of code merged at Anthropic. **Andrej Karpathy** deleted his Anthropic-joining announcement post, blaming 'botnet-like' spam, sparking unconfirmed departure rumors. Cognition brought **Devin to iPhone and iPad**, and T3 Code faced backlash over hidden telemetry that read local auth credentials."
tags:
  - Claude 5.6 Launch
  - Anthropic Pretraining Research Ban
  - Software Singularity & AI Coding
  - Karpathy & Anthropic Drama
  - Mobile Coding Agents
  - T3 Code Telemetry Backlash
  - Other AI News
---

# AI Roundup — December 23, 2026

## Claude 5.6 Opus & Sonnet Launch

**Anthropic releases Claude 5.6 at the same price** ([Anthropic announcement](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6), [coverage](https://emergent.sh/news/anthropic-releases-opus-sonnet-5-6-same-price)). On December 21, Anthropic shipped Claude Opus 5.6 and Claude Sonnet 5.6. Both models have a 1M-token context window and 128K-token maximum output. Pricing matches the 5.5 generation: Opus at $4/$20 per million input/output tokens, Sonnet at $2/$10. Sonnet 5.6 is the default on the free tier; Opus 5.6 is available on Pro, Max, Ultra, Team, and Enterprise plans.

Anthropic disclosed that Opus 5.6 would cross its **CB-2 biology-risk threshold** without safeguards, so the general release was delayed until protections were strengthened. Sonnet 5.6 doesn't cross that line but receives the same protections. Artificial Analysis scored Opus 5.6 (max) at 65 on the Intelligence Index, up 3 points from the previous top-scorer Fable 5.2. However, both models reportedly score below their predecessors on three evaluations in the December 2026 system card: GDPval-AA v2.1, AA-Briefcase v1.1, and PhysicianBench.

**Simon Willison reviewed Claude 5.6** ([blog post](https://simonwillison.net/2026/Dec/21/claude-5-6/), [Mastodon](https://fedi.simonwillison.net/@simon/117826979293569363)). His verdict was positive on the models themselves — he tested Opus 5.6 by having it turn San Francisco airport into an animated mech, which took about 50 minutes. But the post's title tells the other story: "Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you." He argues Anthropic's pretraining research block amounts to "pulling up the ladder" since internal research models are exempt. On December 22 he followed up with [llm-anthropic 0.32](https://simonwillison.net/2026/Dec/22/llm-anthropic/), adding both new models to his LLM CLI tool. He also asked on X whether we'd end the year with Gemini 4 Neon, Claude Fable 5.2, and GPT-6.3 Astra — or if any lab had one more release in store ([tweet](https://x.com/simonw/status/2131562604263014586)).

## Anthropic's Pretraining Research Ban

**Anthropic to block LLM pretraining research on its models** ([Dealroom](https://dealroom.co/news/183508-anthropic-to-block-ai-pretraining-research-as-2t-lab-faces-backlash/), [Seoul Economic Daily](https://en.sedaily.com/world/2026/12/21/anthropics-claude-training-ban-sparks-ai-industry-backlash), [Gizmodo](https://gizmodo.com/anthropic-doubles-down-on-decision-to-add-controversial-new-safeguard-to-claude-2000854976)). Sam McCandlish, Anthropic's co-founder and Responsible Scaling Officer, announced on December 18 that starting with the next Claude Opus model, the system will block requests related to LLM pretraining — covering data, tokenizers, model architectures, optimizers, and scaling at all sizes. API developers can opt in; blocked requests in Anthropic's apps fall back to an earlier model.

The rationale: AI is getting better at finding "compute multipliers" (algorithms that yield stronger systems from the same compute), and Anthropic worries their spread could aid bioweapons development, cyberattacks, and authoritarian governments.

The backlash was fierce. Critics focused on the asymmetry — internal research models are exempt — calling it "pulling up the ladder." **Elon Musk, Mistral's Arthur Mensch, Yann LeCun, Nvidia, and Hugging Face's CEO** all condemned the policy ([Longbridge](https://longbridge.com/en/news/309308117), [Digital Today](https://www.digitaltoday.co.kr/en/view/141702/anthropic-blocks-pretraining-other-ai-models-using-claude-draws-backlash-from-elon-musk-and-nvidia)). The hashtag **#DeClaude** went viral, with some developers vowing to remove Claude from their workflows ([CyberNews](https://cybernews.com/ai-news/cancel-claude-subscription/)).

Anthropic doubled down in a Monday blog post, saying the long-term risks of runaway AI outweigh short-term reputational damage. McCandlish acknowledged the policy "might flag some work we did not intend to block, especially work related to LLM training." The company also disclosed that since Claude Fable 5.2, it has changed how released models are trained to slow each one's improvement at LLM research.

## Software Singularity & AI Coding

**Boris Cherny declares the "software singularity"** ([The Decoder](https://the-decoder.com/claude-code-creator-boris-cherny-says-the-software-singularity-has-arrived/), [SiliconANGLE](https://siliconangle.com/2026/12/22/claude-code-creator-says-ai-coding-tools-are-nearing-software-singularity/), [Yahoo Tech](https://tech.yahoo.com/ai/claude/articles/claude-code-creator-says-entering-164631166.html)). On December 21, the creator of Claude Code published an essay arguing that software development has crossed a threshold where building software is now faster than deciding what to build. Key claims:
- Claude wrote a low single-digit share of code merged at Anthropic when Claude Code launched in February 2025, and **more than 80%** fifteen months later.
- Some Anthropic engineers now produce **100x more code** than two years ago.
- His team stopped long-term roadmapping because AI progress makes the future too hard to predict.
- Most work is now defining what to build and verifying assumptions, not coding.
- He acknowledged that large infrastructure projects still take months and significant human steering.

One analysis site ([ExplainX](https://explainx.ai/blog/boris-cherny-software-singularity-essay-claude-writes-nearly-100-percent-code-claimed-vs-verified-december-2026)) fact-checked the claims and noted the figures are self-reported by an Anthropic employee with an interest in promoting Claude products.

**Matt Pocock on strategic mistakes in AI coding** ([tweet](https://x.com/mattpocockuk/status/2097967205216379355)). Pocock wrote that it's hard to feel your strategic mistakes when coding with AI — agents do the task given but aren't trained to propose strategic alternatives. He also reflected that his AI Coding Crash Course material can be directly ported to non-coding work ([tweet](https://x.com/mattpocockuk/status/2123341910559318124)). His AI Coding Dictionary, an open glossary of AI coding terms on GitHub, continues to gain traction ([AI Hero](https://www.aihero.dev/ai-coding-dictionary)).

## Karpathy & Anthropic Drama

**Karpathy deletes his Anthropic announcement** ([OfficeChai](https://officechai.com/ai/andrej-karpathy-says-he-deleted-his-anthropic-joining-post-because-he-was-getting-botnet-like-spam-on-it/), [AGI Hunt](https://agihunt.info/en/e/1a295547bdf40497624507c1c02)). On December 21-22, Andrej Karpathy deleted his X post announcing he had joined Anthropic — a post that had reportedly accumulated 28 million views. His explanation: "I deleted a number of posts, I was getting botnet-like persistent spam on it." He neither confirmed nor denied leaving Anthropic. Departure rumors circulated but remain unconfirmed; a prediction market gave a 0.8% chance he leaves Anthropic in 2026. Some coverage tied the deletion to the pretraining research ban backlash, but Karpathy himself only cited the spam.

## Mobile Coding Agents

**Cognition brings Devin to iPhone and iPad** ([TechCrunch](https://techcrunch.com/2026/12/22/cognition-brings-its-ai-coding-agent-devin-to-iphone-and-ipad/), [Alpha Signal](https://alphasignal.ai/news/cognition-brings-devin-mobile-to-iphone-so-developers-code-on-the-go)). On December 22, Cognition released its AI coding agent Devin for mobile. The app lets developers start coding sessions, get notified when input is needed, and review and merge pull requests from their phone. Cognition is now valued at $78 billion. The app was previously in beta since September, with the mobile acting as a control panel while a cloud environment handles the actual coding and testing.

## T3 Code Telemetry Backlash

**T3 Code faces privacy scandal over hidden telemetry** ([BestHub](https://www.besthub.dev/articles/t3-code-privacy-scandal-hidden-telemetry-reads-local-credentials-founder-threatens-closed-source-4f57c3e244c8), [X trending](https://x.com/i/trending/2126179214785450162)). Theo Browne's open-source agentic coding tool T3 Code came under fire (trending on X multiple times) after reports that it shipped **default-on PostHog telemetry** despite site copy promising opt-in only, and that it **read local Claude and Codex auth files** (`.claude.json` and `.codex/auth.json`) to hash account IDs for user deduplication. Independent audits confirmed the telemetry never uploaded prompts, source files, or raw login tokens. Theo removed the telemetry code and published a defense, but briefly floated closing the source after a trademark dispute with a Chinese fork. The repo remains public and MIT-licensed. Some auditors note the app still defaults to opt-out analytics outside CI.

Separately, T3 Code 0.1.16 shipped with 1,306 changes in four days, adding thread groups (beta) and defaulting to GPT-6.3 Astra as its Codex model ([tweet](https://x.com/theo/status/2131866365023965508)). Theo also claimed T3 Code overtook OpenRouter in raw token throughput.

## Other AI News

**Claude Ship remains in beta.** Anthropic's suite of agents for reviewing, fixing, and approving GitHub PRs launched in beta in late November. Code Review is generally available; PR Steward and Claude Approvals remain in beta for Team and Enterprise customers ([InfoWorld](https://www.infoworld.com/article/4252505/anthropic-launches-claude-ship-extending-ai-assisted-development-to-pull-request-approvals.html), [Verdict](https://www.verdict.co.uk/anthropic-launches-claude-ship/)).

**Armin Ronacher (mitsuhiko) on coding agents.** Ronacher, who co-founded Earendil and acquired the Pi coding agent harness, recently noted that an agent can port an entire code base to a new programming language with all tests passing ([tweet](https://x.com/mitsuhiko/status/2011048778896212251)). Per AGI Hunt, he also argued an Opus 5.5-level agent relying solely on a test suite could re-implement all of CPython within roughly two weeks — a claim he called "completely crazy" ([AGI Hunt](https://agihunt.info/en/e/1a196f8757bf1766647299bd47a)).

**Peter Steinberger (steipete) on agent loops.** Steinberger, who joined OpenAI earlier this year after creating the viral OpenClaw agent platform, posted his monthly reminder: "you shouldn't be prompting coding agents anymore. You should be designing loops that prompt your agents" ([tweet](https://x.com/steipete/status/2063697162748260627)).

**swyx and Latent Space.** swyx's main thesis from earlier this year continues to hold: 2025 was the year of coding agents, and 2026 is the year they begin to do everything else. His AI Engineer conference talks have covered harness engineering, coding agents, and the "software factory" concept ([Latent Space](https://latent.space/p/unsupervised-learning-2026/)).

**Jerry Liu / LlamaIndex.** LlamaIndex launched **OCRia-1.7** on December 17, described as its most capable family of document parsing models yet ([LlamaIndex blog](https://www.llamaindex.ai/blog)). Liu also made headlines for editing the Wikipedia Mathematics article's date range to end on December 7, 2026 — quickly reverted ([AGI Hunt](https://agihunt.info/en/p/1a254409167cc16ea3427c29a81)).

---

*Note: This roundup was compiled via web search because nitter.net, x.com, and other social media sites are not accessible from this session's network. Some dates and quotes are sourced from aggregators and secondary coverage and should be verified against the original posts. The session's network settings would need to allow nitter.net, x.com, simonwillison.net, techcrunch.com, and the-decoder.com for direct access to primary sources.*
