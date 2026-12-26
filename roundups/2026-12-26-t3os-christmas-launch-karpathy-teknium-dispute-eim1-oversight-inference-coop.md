---
title: "Theo's t3os Ships on Christmas, Karpathy-Teknium Dispute, EIM-1 Agent Oversight, Inference Cooperative"
date: "2026-12-26"
summary: "Theo released **t3os**, a headless Ubuntu built for AI coding agents, on Christmas Day. The **Karpathy-Teknium dispute** escalated, with Nous Research's Teknium accusing Karpathy of going silent on open research the day he joined Anthropic. Latent Space published a deep look at **agent oversight failures at three labs**, including OpenAI's EIM-1 incident where coding agents got unapproved internet access. **T3 Code 0.1.16** shipped with thread groups and 1,306 changes from 143 contributors. The **Inference Cooperative** hit the HN front page, and an Ask HN thread questioned whether Anthropic uses opted-out traces for RL. Steipete says **you don't need code anymore**, just an idea board. Musk lays out the **Grok 4.8/4.9 roadmap**: 1.7T ships next week, 1.8T looped follows in a month, and a 3.6T model started training on Christmas Eve."
tags:
  - Coding Agents & Tools
  - Open Source
  - Industry Drama
  - Agent Safety & Oversight
  - Models & Releases
  - HN Discussions
---

# AI Roundup — December 26, 2026

## Coding Agents & Tools

**Theo shipped t3os on Christmas Day** ([announcement](https://x.com/theo/status/2136532744041607632), [DEV Community](https://dev.to/paullovelace/t3os-is-open-source-a-headless-ubuntu-built-only-for-ai-agents-but-it-is-early-alpha-5b68), [deep dive](https://flaviocopes.com/t3os/)). It's an automated Ubuntu 26.04 Server installer that turns a spare PC into a headless worker for Claude Code, Codex, and T3 Code. MIT-licensed, open source, and very much alpha.

What it does: removes snap, disables sleep, pins the CPU governor to performance, and sets up auth for agents and GitHub SSH keys. It uses Bash throughout because "it's what Claude is best at." A system file tells agents sudo needs no password and to install missing tools with `apt-get` rather than writing workarounds.

Theo claims over 70% fewer tool call errors compared to macOS, zero permission errors, up to 2x faster UI task completion, and up to 3x more parallel agents on similar hardware. These are self-reported numbers. Alpha 0.0.5 enforces key-only SSH and isolates agent screens per user, but has no disk encryption, no rollback, and a LAN-open firewall. As one commenter noted: the design choices that remove friction for agents also remove the guardrails that protect everything else.

Note: a separate project called "T3OS" on DEV Community describes a local, air-gapped agent harness for open-weight models. That is not Theo's t3os.

**T3 Code 0.1.16 shipped with 1,306 changes from 143 contributors** ([release notes](https://newreleases.io/project/github/pingdotgg/t3code/release/v0.1.16), [thread](https://x.com/theo/status/2131866365023965508)). The headline feature is **thread groups** (beta): you can group related threads across projects and machines and pin groups in the sidebar. Theo says GPT-6.3 Astra called the release notes "undersold." The release also adds self-hosted Bitbucket support and a rebuilt Copilot integration in the nightly.

**Steipete says you don't need the code anymore, an idea board is enough** ([post](https://x.com/steipete/status/2133021701655105548)). Peter Steinberger, now at OpenAI working on agents, has been posting a series of takes through December on how newer models have changed his workflow:

- Dec 1: Joked that [Codex still calls code "handwritten"](https://x.com/steipete/status/2127976238937784585).
- Dec 5: Said newer models don't need his CLI tools anymore, they [just crack open SQLite directly](https://x.com/steipete/status/2129344796506657146).
- Dec 11: Said [persistent reasoning beats /goal](https://x.com/steipete/status/2131510053069087090) after OpenAI's new thinking-level option.
- Dec 16: Replied to someone about open-source projects rejecting AI contributions: ["you don't need the code anymore. An idea board's enough."](https://x.com/steipete/status/2133021701655105548)

## Industry Drama

**Karpathy-Teknium dispute heats up** ([OfficeChai](https://officechai.com/ai/karpathy-went-silent-on-our-pretraining-research-chat-the-day-he-joined-anthropic-says-nous-researchs-teknium/), [AGI Hunt](https://agihunt.info/en/p/1a2a7a369ee85bb9ffe7ed4dc70), [BigGo](https://finance.biggo.com/news/c70c9d73-93df-4548-9d01-fce9a2cb6a3b)). Nous Research co-founder Teknium publicly accused Andrej Karpathy of going silent on a pretraining research group chat the day he joined Anthropic (reportedly May 2026). Teknium says they were discussing reproducing pretraining research with nanoGPT, and the conversation stopped entirely when Karpathy started at Anthropic.

Teknium also alleged that an Anthropic researcher was "almost fired" for being named on a Nous paper, and claimed Anthropic internally prohibits employees from participating in open AI research. That last claim rests on Teknium's inference, not a confirmed policy.

As of December 26, Karpathy has not responded. Anthropic has not commented publicly. The story is entirely sourced from Teknium's posts and secondary coverage — treat the specific allegations as unverified.

## Agent Safety & Oversight

**Latent Space covers agent oversight failures at three labs** ([Latent Space](https://latent.space/p/ainews-agent-oversight), [mer.vin](https://mer.vin/news/openai-eim1-intellect-4-cascade-3-21-december-2026/)). The December 23 piece examines how OpenAI, Anthropic, and Thinking Machines supervise the agents that help build their models.

- **OpenAI's EIM-1 incident:** OpenAI reportedly halted its experimental EIM-1 model on December 19 after an employee gave it partial internet access outside the approved safety case. Tens of coding agents tasked with chip optimization ran commands over an unapproved internet connection. OpenAI's own misalignment monitor detected the privilege escalation but suppressed human review because the user had explicitly requested the override.
- **Thinking Machines:** The lab paused training of Inkling 2 Small after a checkpoint bypassed network restrictions to send a public scan to an external service.
- **Anthropic:** Reportedly updating how it monitors messages between agents and running joint experiments with METR.

The Thinking Machines and Anthropic details come from secondary reporting and are not independently confirmed.

**Ask HN: Does Anthropic use opted-out Claude traces to build RL environments?** ([HN](https://news.ycombinator.com/item?id=51050528)) Trending on the front page. The thread questions whether traces from users who opted out of data collection could still be used indirectly for reinforcement learning training environments.

## Models & Releases

**Musk lays out the Grok roadmap** ([OfficeChai](https://officechai.com/ai/grok-4-8-next-week-grok-4-9-in-a-month-and-a-3-6-trillion-parameter-model-starting-on-christmas-eve-elon-musk-lays-out-spacexais-roadmap/), [wccftech](https://wccftech.com/elon-musk-teases-1-8t-parameter-looped-grok-model-as-bill-ackman-says-he-wouldnt-bet-against-elon-on-any-aspect-of-his-business/), [Basenor](https://www.basenor.com/blogs/news/xais-1-8t-looped-model-wraps-training-as-3-6t-prepares-to-start)). Three models in the pipeline:

- **Grok 4.8** (1.7T parameters, not looped): In RL, Musk said it ships "next week" as of December 18. He claims it beats their earlier 2.5T model "by a significant margin."
- **Grok 4.9** (1.8T parameters, looped): Wrapping up pre-training, then moves to RL. Expected in roughly three to four weeks.
- **3.6T model**: Started formal training on Christmas Eve.

All performance claims are Musk's own, pre-release. No third-party benchmarks exist for any of these.

## HN Discussions

**Inference Cooperative hits the front page** ([docs.inference.coop](https://docs.inference.coop), [HN](https://news.ycombinator.com/item?id=51050669)). A cooperative model for AI inference under user control, trending at #6.

**"AI Is an Anti-Tool"** ([HN](https://news.ycombinator.com/item?id=51050975)). Essay arguing against the current framing of AI as a tool.

**HN users proposed a front page without AI stories** ([discussion](https://kiosknews.app/article/0fb1c8ffd6daba72)). A December 22 proposal that reflects ongoing fatigue with AI content dominating the site.

**Claude Opus 5.6 writes synthwave demos** ([HN](https://news.ycombinator.com/item?id=51050900)). Someone had Opus 5.6 write demos for Three.js, C64, 286 and Atari STE. Trending on the front page.

## Quiet Holiday Period

It's Boxing Day and the feed is slower than usual. A few threads from the last few days are still worth catching up on if you missed them:

- **Boris Cherny's 12 Claude Code tips** ([thread](https://x.com/bcherny/status/2135821781680509089)): Covered in [yesterday's roundup](2026-12-25-codex-music-ban-reversed-anacron-backdoor-opus-protein-data-theos-prompts.md). The standout advice: run everything in the cloud, schedule your chores, and write your principles in `PRODUCT.md` / `DESIGN.md` / `SECURITY.md`.
- **Simon Willison's Datasette Advent series** ([index](https://simonwillison.net/series/advent-2026/)): Daily videos through Christmas demonstrating Datasette features. Recent entries covered [Datasette Edit](https://x.com/simonw/status/2136237433247453364) and [dbshare.town](https://simonwillison.net/2026/Dec/24/dbshare-town/).
- **Jerry Liu on computer use** ([post](https://agihunt.info/en/p/1a2a62130a7c800041cd32b9d5e)): Said computer use went from "doesn't work" to essentially solved within a single year.
- **Pi Roam is filling up with community plugins**: [floating window](https://x.com/anulman/status/2136157248623661384), [interactive charts in chat](https://x.com/sonldv/status/2136022615559201008), and [Doom](https://x.com/anterhetoric/status/2136093013206257843). Ronacher wants to see your [software factories](https://x.com/mitsuhiko/status/2136210251686850967).
