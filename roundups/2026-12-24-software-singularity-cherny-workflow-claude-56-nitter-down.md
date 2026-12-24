---
title: "Software Singularity, Cherny's Workflow, Claude 5.6 & Christmas Eve Quiet"
date: "2026-12-24"
summary: "Boris Cherny declared a **software singularity** and shared an updated Claude Code workflow. Simon Willison shipped **llm-anthropic 0.32** with Claude 5.6 support. Karpathy's deleted Anthropic post sparked departure rumors he denied. Theo said **2026 will be remembered as the year we stopped reading code**. swyx reported from **AIE + NeurIPS Sydney** on agents, bots and systems engineering. Mitsuhiko demoed an **AI agent controlling a 3D printer**. Steipete argued **code is no longer needed** and an idea board is enough. Devin shipped on iPhone and iPad. Note: nitter.net was unreachable from this environment, so coverage relies on web search results rather than direct timeline scrapes."
tags:
  - Boris Cherny & Software Singularity
  - Claude Code Workflow
  - Simon Willison & LLM Tooling
  - Karpathy & Anthropic
  - Theo & Code Reading
  - swyx & NeurIPS Sydney
  - Mitsuhiko & Agents
  - Steipete & AI Takes
  - Broader AI News
---

# AI Roundup — December 24, 2026

> **Note:** nitter.net was blocked in this session's network environment, so this roundup is built from web search results, blog posts and news coverage rather than direct timeline scrapes. Some timestamps and wording may be approximate.

## Boris Cherny: Software Singularity & Updated Workflow

**Boris Cherny, who created Claude Code, published an essay arguing we've entered the "software singularity."** The [essay](https://x.com/bcherny/status/2135821781680509089) went up on December 21 and drew wide coverage ([The Decoder](https://the-decoder.com/claude-code-creator-boris-cherny-says-the-software-singularity-has-arrived/), [Yahoo Tech](https://tech.yahoo.com/ai/claude/articles/claude-code-creator-says-entering-164631166.html), [Superpowerdaily](https://superpowerdaily.com/posts/boris-cherny-says-claude-code-writes-nearly-all-code-merged-at-anthropic), [AICoder](https://aicoder.com/news/news-20261222-x-discussion-boris-cherny-software-singularity)).

His definition: the point where **building software becomes quicker than deciding what to build**. He frames it as narrower than the technological singularity — it doesn't require machines smarter than humans, only AI that turns ideas into working code faster than people can decide what to build next.

Key claims:
- Claude wrote a low single-digit share of merged code at Anthropic when Claude Code launched in February 2025. That rose to more than 80% about fifteen months later, and **"nearly 100%" today**.
- Some Anthropic engineers now produce **100x more code** than two years ago.
- His team **stopped long-term roadmapping** because AI advances too quickly to predict.
- Large infrastructure projects still take months and need significant human steering.
- In March he shipped a bug that made Claude forgetful for two weeks — it passed every human and automated check, and Opus 4.6 missed it on review.

**On December 23, Cherny shared an updated workflow thread** ([Sulat coverage](https://news.sulat.com/2026/12/24/boris-cherny-claude-code-workflow/)) describing how his Claude Code habits have changed over the past year. He now runs most of his work in **Claude Code's Projects feature**, with **routines handling maintenance** like fixing tests or updating docs, and reserves local runs for rare hardware debugging. The thread reportedly drew 747K+ views.

## Simon Willison: llm-anthropic 0.32 & Claude 5.6 Coverage

**Simon Willison released [llm-anthropic 0.32](https://simonwillison.net/2026/Dec/22/llm-anthropic/)** on December 22, adding Claude Opus 5.6 and Sonnet 5.6 support to his LLM CLI tool.

He also [quoted Artificial Analysis benchmarks](https://simonwillison.net/2026/Dec/21/artificial-analysis/) for Opus 5.6, where the model scored 65 on the Intelligence Index. His [December 21 blog post](https://simonwillison.net/2026/dec/21/claude-5-6) covers the Claude 5.6 launch, noting that Sonnet 5.6 is now the **free-tier model** for Claude's consumer product.

Earlier in December:
- **Dec 12 on X:** He [asked](https://x.com/simonw/status/2131562604263014586) whether the year would end with Gemini 4 Neon, Claude Fable 5.2, and GPT-6.3 Astra, or if any lab had one more release.
- **Dec 5:** Released [datasette-llm 0.2a0](https://simonwillison.net/2026/Dec/5/datasette-llm/), adding an `llm` sub-command to Datasette.

## Karpathy: Deleted Anthropic Post & Departure Rumors

**Andrej Karpathy deleted his May 2026 post announcing he joined Anthropic**, sparking departure rumors ([OfficeChai](https://officechai.com/ai/andrej-karpathy-says-he-deleted-his-anthropic-joining-post-because-he-was-getting-botnet-like-spam-on-it/), [AGI Hunt](https://agihunt.info/en/e/1a295547bdf40497624507c1c02)). He later said the deletion was because of **"botnet-like persistent spam"** and dismissed the departure claims as "weird misinformation." Neither Karpathy nor Anthropic has issued an official statement. Treat the status as unresolved.

**Nous Research's Teknium** publicly [criticized the move](https://officechai.com/ai/nous-researchs-teknium-tells-andrej-karpathy-that-working-at-anthropic-is-beyond-hypocritical-to-what-he-stood-for-in-the-past/), calling Karpathy's role at Anthropic "beyond hypocritical." Karpathy hasn't responded publicly.

A clip of his December 2025 coding-agents thread resurfaced around December 23 with quote posts and implementation notes ([Futurum](https://futurumgroup.com/insights/karpathys-thread-signals-ai-driven-development-breakpoint/)).

## Theo: "2026 Will Be Remembered as the Year We Stopped Reading Code"

**Theo posted on December 14:** ["2026 will be remembered as the year we stopped reading code"](https://x.com/theo/status/2132299041488949516) ([AGI Hunt](https://agihunt.info/en/p/1a27261023daad260770586f309)). The post lines up with Boris Cherny's similar claim that he stopped reading code about six months ago.

Other Theo activity this month:
- **T3 Code controversy:** His open-source multi-agent app drew criticism over user tracking. He said it would stop using Claude and Codex config files to identify users. Critics noted an unsalted hash can still be matched back.
- **Dec 9 video:** Covered how GPT-6.2 code reviews can trigger runaway changes.
- **Dec 5 video:** Covered Google's Antigravity ban scare and updated terms.

## swyx: AIE + NeurIPS Sydney Field Notes

**swyx attended AI Engineer Sydney (Dec 7-8) alongside NeurIPS** and posted [field notes](https://x.com/swyx/status/2130021565748429019):

- **42% more NeurIPS submissions** than 2025
- 20-30% of papers flagged as P(AI)>90% by Pangram
- A "huge move from RL papers back to fundamentals"
- Trending topics: continual learning, looped transformers, recursive LMs/agents, world models

His keynote became a Latent Space essay, **["The Case for AI Systems Engineering"](https://latent.space/p/aisys/)** ([coverage](https://news.lavx.hu/article/swyx-argues-ai-engineering-needs-systems-thinking-not-vibes)), arguing that the field has settled into hype and finger-pointing and proposing constraints-based thinking drawn from Goldratt and Meadows.

**Dec 4:** He posted a [deep dive on Grok Bot 1.0](https://x.com/swyx/status/2128724609763877013), where a developer's bot talks to a coworker's bot in Slack, figures out a change, and comes back with a PR.

## Mitsuhiko (Armin Ronacher): 3D Printer Agent & More

**Dec 21:** Armin Ronacher [demoed an AI agent controlling a Bambu Lab 3D printer](https://agihunt.info/en/p/1a297cbf5ac068cf286fb707c74), showing print progress, nozzle/bed temperatures, a live camera feed, and loaded filament list.

Other December posts:
- **Dec 14:** [Noted the agent adoption gap](https://agihunt.info/en/p/1a274bd5cb2008f000fbb050406) between AI-native companies and traditional firms feels wider than ever.
- **Dec 12:** Built a Rubik's cube solver with his kid using AI — described it as ["not sure if good use of tokens"](https://agihunt.info/en/p/1a26a39d8574c234a7f81425bf1).
- **Dec 8:** [Joked](https://agihunt.info/en/p/1a252642c5ebf61d21ece327ef6) he can no longer tell if crypto or AI has more fraud.
- **Dec 4:** [Complained](https://agihunt.info/en/p/1a2433a628b47a8d03aaf5451c9) about AI-generated cold emails flooding his inbox.
- **Dec 2:** [Asked](https://x.com/mitsuhiko/status/2128213264983335070) "Where is Laravel for x86_64 assembler?" — arguing that fast, type-safe compiled languages make sense in the AI era.

## Steipete (Peter Steinberger): Code Is No Longer Needed

**Dec 16:** Replying to a complaint about open-source projects rejecting AI contributions, Steinberger [argued](https://x.com/steipete/status/2133021701655105548) that **code is no longer needed and an idea board is enough**.

**Dec 13:** In a [Stanford GSB interview](https://agihunt.info/en/p/1a26caa4215ed676fcee18e8738), he argued that AI agents have undermined open source's assumption that a pull request reflects real human effort, since maintainers now face mass-generated PRs.

**Dec 1:** [Joked](https://x.com/steipete/status/2127976238937784585) that Codex still talks about "handwritten code."

He was also named in [Time's "Unexpected Main Characters of AI in 2026"](https://time.com/article/2026/12/23/ai-main-characters-2026/) list published Dec 23.

## Other Accounts

**Thariq (@trq212):** No confirmed December 2026 tweets found. He [left Anthropic in October](https://x.com/hqmank/status/2113983310984556746) and joined OpenAI. His most recent findable post argues that building with AI is hard because the agent must stay aligned with your continually evolving thinking.

**Jerry Liu (@jerryjliu0):** No tweets found via search. LlamaIndex published a blog post on December 14 asking whether AI agents can run a back office, and launched **OCRia-1.7**, a new document-parsing model family, on December 17.

**LLMJunky (am.will):** Most recent findable posts are from early December, including coverage of an AI short film going viral on Threads and a newsletter about building with AI.

## Broader AI News (Dec 22-24)

- **Claude Opus 5.6 and Sonnet 5.6** launched December 21. Opus 5.6 became the default in Claude Code. Sonnet 5.6 replaced Sonnet 5.5 as the free tier ([Bloomberg](https://bloomberg.com/news/articles/2026-12-21/anthropic-unveils-ai-models-after-claude-restrictions-spark-criticism), [CNBC](https://www.cnbc.com/2026/12/21/anthropic-claude-opus-sonnet-5-6-models.html)). Claude Duet got up to double usage for eligible plans through January 3.
- **GPT-6.2 Cyber** announced by OpenAI alongside GPT-Ada entering private preview ([CNBC](https://www.cnbc.com/2026/12/21/anthropic-claude-opus-sonnet-5-6-models.html)).
- **Devin shipped on iPhone and iPad** (Dec 22), letting developers delegate tasks, review PRs, and merge code from their phone ([TechCrunch report via aggregators](https://aiagentsdirectory.com/news)).
- **Claude Code 2.1.357** released December 23 ([Tesseract](https://tesseract.dev/reports/coding-agents/month/2026-12/)).
- **METR published two reports** from inside Anthropic (Dec 22) — covered in [yesterday's roundup](./2026-12-23-metr-inside-anthropic-openai-safety-cases-blood-lang-bots-vs-projects.md).
- **Approval fatigue study:** 88,787 agent tasks and 1.14M tool calls examined how developers handle permission requests and when an LLM classifier can make the approval decision.
- **Hugging Face** launched a local LLM leaderboard that includes quantized model variants.

## Videos & Podcasts

- **Theo:** Dec 9 video on GPT-6.2 code review triggering runaway changes; Dec 5 video on Google's Antigravity ban scare.
- **swyx:** Dec 4 deep dive on [Grok Bot 1.0](https://x.com/swyx/status/2128724609763877013) — bots talking to bots in Slack and filing PRs.
- **Karpathy:** His December 2025 coding-agents talk [resurfaced](https://thedailyscout.com/s/kuf4PSbozhY) with new clips and implementation notes around Dec 23.
