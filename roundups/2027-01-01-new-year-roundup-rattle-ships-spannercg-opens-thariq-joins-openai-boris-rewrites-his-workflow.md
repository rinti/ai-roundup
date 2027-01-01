---
title: "New Year Roundup: Rattle Ships, SpannerCG Opens, Thariq Joins OpenAI & Boris Rewrites His Workflow"
date: "2027-01-01"
summary: "Happy New Year. This is a lighter issue — mostly catching up on threads and launches from the holiday week. Anthropic shipped **Rattle**, a Rust-like language that proves AI-written code correct down to x86. Google open-sourced **SpannerCG**, an MCP code-graph tool that claims 50% fewer tokens. Amazon dropped **Ergo**, a 1.1T open-weight coding model. **Thariq Shihipar** left Anthropic for OpenAI. **Boris Cherny** posted his updated Claude Code workflow — cloud projects, routines, and loops. **Theo Browne** open-sourced tstack's agent skills. **swyx** says input-blocking compaction needs to die. JetBrains announced **Focus**, its next-generation IDE, with early access coming soon. Simon Willison blogged about year-end model releases. And Matt Pocock is back from holiday today."
tags:
  - Anthropic Rattle
  - Google SpannerCG
  - Amazon Ergo
  - People Moves
  - Coding Agents & Harnesses
  - Boris Cherny Workflow
  - Theo Browne tstack
  - swyx on Compaction
  - JetBrains Focus
  - Year-End Model Drops
---

# AI Roundup — January 1, 2027

Happy New Year. This is a lighter issue pulling together threads and launches from the holiday week. Nitter and X were both unreachable from this session, so links below go to the best available source — search results, secondary coverage, or the project page itself.

## Anthropic Shipped Rattle

**Anthropic released Rattle, a Rust-like programming language for proving AI-written code correct** ([HelpNet Security](https://www.helpnetsecurity.com/2026/12/21/anthropic-rattle-language-available/), [Analytics India Mag](https://analyticsindiamag.com/ai-news/anthropic-launches-rattle-a-new-programming-language-to-verify-ai-generated-code), [The New Stack](https://thenewstack.io/anthropic-rattle-verified-language/)). It dropped around December 17 as an "unaudited research preview" on GitHub.

- **How it works:** Rattle uses a dependent type system and a proof assistant called AnTT. Functions carry contracts, and the compiler turns each contract into proof obligations over MIR. Failed proofs block the build.
- **Performance demo:** A verified zlib implementation reportedly decompresses about 1.5x as fast as libdeflate (Anthropic's own benchmark — take it with a grain of salt).
- **Math muscle:** Anthropic translated nearly all of Lean's Mathlib library into AnTT — more than 230,000 theorems — and checked them.
- **Limits:** Single x86-64 Linux userspace process only. No production use recommended. Linking foreign code limits verification to MIR. Can't rule out resource exhaustion or timing side channels.
- **The pitch:** If AI is going to write most of the code, you want mathematical proof that the code is correct, not just tests.

## Google Open-Sourced SpannerCG

**Google Cloud released SpannerCG, a code-graph indexer and MCP tool for coding agents** ([Google Cloud Blog](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner), [MarkTechPost](https://www.marktechpost.com/2026/12/30/google-cloud-spannercg-code-graph-ai-coding-agents/), [AI Weekly](https://aiweekly.co/alerts/google-open-sources-spannercg-says-agents-use-50-fewer-tokens)). MIT licensed, announced December 19.

- **What it does:** Indexes a repo into a graph of symbols and relationships (calls, imports, extends, contains, references, decorates), stores it in Spanner, and exposes it over MCP.
- **Agent support:** Works with Claude Code, OpenAI Codex, and Google Antigravity.
- **Claims:** Up to 50% fewer tokens and 65% fewer tool calls in Google's internal A/B tests. No repos, models, or run counts named.
- **Reality check:** An independent tester found mixed results, and one reported stale-code problems when uncommitted edits were present. Production use requires a Cloud Spanner Enterprise instance.

## Amazon Released Ergo

**Amazon dropped Ergo, its first open-weight coding model, at re:Invent on December 1** ([DeepLearning.AI](https://www.deeplearning.ai/the-batch/ergo-turbocharges-u-s-open-models/), [Interesting Engineering](https://interestingengineering.com/ai-robotics/amazon-ergo-1-1-trillion-parameter-open-model), [The New Stack](https://thenewstack.io/aws-ergo-model), [AlphaSignal](https://alphasignal.ai/news/amazon-releases-ergo-a-1-1t-open-weight-coding-model-rivaling-kimi)).

- **Specs:** 1.1T-parameter mixture-of-experts, ~55B active per token, 1M-token context, 128K max output.
- **Availability:** Hugging Face under a commercial-use license. Bedrock pricing at $1/$3 per million input/output tokens. Day-one vLLM and SGLang support.
- **Benchmarks:** Amazon says it's first among US open-weight models on all seven coding benchmarks it reports. But Moonshot's Kimi K3.1 Pro beats Ergo on DeepSWE and Terminal-Bench 4.0.
- **Note:** Open weights, not open source — training code and data aren't released.

## People Moves

**Thariq Shihipar left Anthropic for OpenAI** ([FourWeekMBA](https://fourweekmba.com/ai-claude-codes-thariq-shihipar-joins-openai-after-32-days/), [OfficeChai](https://officechai.com/ai/anthropics-thariq-shihipar-who-was-the-face-of-claude-code-on-x-has-reportedly-joined-openai/), [RuntimeWire](https://runtimewire.com/article/thariq-shihipar-and-anthony-morris-have-potentially-departed-anthropic)). He announced his departure on October 24 after more than a year working on Claude Code, then posted on November 25 that he'd joined OpenAI. He was the most visible public face of Claude Code on X.

- His recent posts argue that agents need to stay aligned with your "continually evolving thinking" and that things are "accelerating faster than I can honestly stay on top of."
- He's set to speak at the AIE Code closing keynote ([X](https://x.com/trq212/status/2114796261362835842)).
- A Substack post references his December 27 prompt for making AI assistants list the "taste and design decisions" they made without being asked ([dx8ai Substack](https://dx8ai.substack.com/p/ai-decision-log)).

**Peter Steinberger (@steipete) is now at OpenAI** ([Amperly directory](https://amperly.com/best-artificial-intelligence-twitter-accounts/)). Creator of OpenClaw, the open-source agent, and previously known for his Claude Code and Ghostty workflow. He has 215 agent skills published on the @skills directory ([atskills.one/steipete](https://atskills.one/steipete)).

**William Ryan (@LLMJunky) joined Lambda's Developer Relations team** as of December 29 ([X](https://x.com/LLMJunky)). He posts about agentic engineering aimed at beginner and intermediate developers.

## Boris Cherny's Updated Claude Code Workflow

**The creator of Claude Code posted a 12-part thread about how his workflow has changed over the past year** ([Flavio Copes summary](https://flaviocopes.com/boris-cherny-claude-code-2026/), [MindStudio](https://www.mindstudio.ai/blog/claude-code-creator-12-tips/), [X thread](https://x.com/bcherny/status/2135821781680509089)). Posted around December 25.

The big shifts:

- **Cloud Projects replaced local terminals.** He says ~95% of his work now happens in cloud-hosted Projects. He largely abandoned the local CLI, citing friction from keeping laptops open, managing directories, and cleaning up old worktrees.
- **Routines for maintenance nobody does.** He runs scheduled Claude tasks weekly for things like removing dead code, fuzzing the app for crashes, inlining shipped experiments, and fixing flaky tests. Cloud routines run without a local machine being awake.
- **"My job is to write loops."** He describes his role as writing loops rather than prompting Claude directly — auto mode plus automated review so Claude checks its own output.
- **Subagents as workflow units.** Key examples: a `code-simplifier` that cleans up code after Claude finishes, and `verify-app` with end-to-end testing instructions. He treats subagents like reusable slash commands.
- **PostToolUse hooks** for auto-formatting, and slash commands checked into the repo (like a commit-push-PR command).

## Theo Browne Open-Sourced tstack

**Theo's tstack is an MIT-licensed collection of nine agent skills for Claude Code and Codex** ([AlphaSignal](https://alphasignal.ai/news/theo-browne-open-sources-tstack-to-automate-the-entire-pr-lifecycle), [GitHub Wiki](https://github.com/t3dotgg/tstack/wiki), [ExplainX guide](https://explainx.ai/blog/tstack-t3dotgg-agent-skills-full-send-council-claude-code-codex-guide-2026)).

- **full-send:** Takes a change all the way to a merged PR with nobody watching — proves it, reviews it, files it, babysits it, merges it.
- **full-stop:** Same as full-send, but stops when the PR is ready for you to merge.
- **council:** Gets review from three models from different providers and loops until they agree.
- The docs are direct: new users should start with full-stop, not full-send.
- Theo has also said he's "pretty much entirely stopped using Claude models" for coding and is focused on workflow design and reusable skills rather than raw model intelligence.

## swyx on Compaction

**swyx argued that input-blocking compaction in coding agents needs to die in 2027** ([X](https://x.com/swyx/status/2138042198377803999)). He calls it "an embarrassment that Codex/ClaudeCode/etc still have it to this day" and says SkyDive/Thinky Interaction/Gemini Live launches were "a big swing back towards the right direction."

Related research backs up the frustration: a Microsoft Research paper on CompactionBench found that while only 7.8% of sessions trigger compaction, they account for 44.2% of total token consumption. Their proposed fix, APEC, prepares indexed summaries in the background ([Microsoft Research](https://microsoft.com/en-us/research/publication/benchmarking-long-horizon-agent-context-compaction-with-compactionbench)).

He also joked about the Google breach: "imagine successfully hacking into google to exfil model weights and grabbing everything BUT neon" ([X](https://x.com/swyx/status/2138150729554829402)).

## JetBrains Announced Focus

**JetBrains previewed Focus, its next-generation IDE, on December 15** ([The New Stack](https://thenewstack.io/jetbrains-agentic-sdlc-announcement/), [SmartScope](https://smartscope.blog/en/blog/jetbrains-focus-release-date-early-2027-eap-intellij-2026/)). Early access is slated for "early 2027" — no exact date yet.

- **What it is:** A free, lightweight code editor with built-in "JetBrains Air" (their AI layer) and version control. Language support comes from add-on plugins.
- **Multi-stack workspaces:** Designed to handle multiple projects with different tech stacks in a single workspace.
- **Migration:** Existing licenses carry over. No date announced for discontinuing current IDEs.

## Year-End Model Drops

**Simon Willison blogged about last-minute model releases** ([simonwillison.net](https://simonwillison.net/)). His front page on January 1 notes two labs "rushing out one last model at the end of 2026," referencing Grok 5 and River-1-Base. He also published a Datasette video advent calendar retrospective.

Willison's broader recent work: his `llm` CLI tool saw November releases for `llm-gemini` and `llm-anthropic` plugins, and he switched the default model to `gpt-6-luna`. He says LLM is the project "most affected by AI-assisted pull requests from open source contributors."

## Other Notable Items

- **Armin Ronacher (@mitsuhiko)** asked followers on November 17 what they want to know about his agentic coding setup, after a podcast appearance. He said he'd "probably write about it." No follow-up post found yet ([X](https://x.com/mitsuhiko/status/2122779146803933487)).
- **Matt Pocock (@mattpocockuk)** noted he'd "be back 1st Jan" — today. His recent work includes the AI Coding Dictionary (defining terms like skills, agents, harnesses, loops) and a "Software Factories for Real Engineers" cohort course on AI Hero. His Sandcastle library orchestrates coding agents in isolated environments ([AI Hero](https://www.aihero.dev/cohorts/software-factories-for-real-engineers-xdy1m)).
- **Jerry Liu (@jerryjliu0)** and LlamaIndex shipped Extract v2.5 extraction agents in October, claiming they outperform Opus 5.5 and GPT-6 Sol while being 30-4x cheaper. No December/January posts found ([X](https://x.com/jerryjliu0/status/2106187777058693216)).
- **Cognition's SWE-2** scored 92.8 on Terminal-Bench 2.1.
- **IBM made Bob** (its agentic coding platform) generally available for air-gapped deployments.
- **Unity released official plugins** for Claude Code and OpenAI Codex.
- **Google Jules** was set to shut down on December 31 — replaced by Antigravity.

---

*Note: This roundup was compiled via web search only. Both nitter.net and x.com were unreachable from this session's network environment, so direct tweet content could not be verified. Links go to the best available source. Some dates and details come from secondary coverage and may be approximate.*
