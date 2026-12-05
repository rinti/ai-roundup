---
title: "Willison's Datasette Advent Rolls On, AWS Greenlight Wants Math-Checked Agent Rules & Sonar Says 65%"
date: "2026-12-05"
summary: "A quieter Friday after a blockbuster week. **Simon Willison** is running a **Datasette Advent calendar** — daily posts through Christmas — and published his **November newsletter** covering his 'Three LLM Inflection Points in Twelve Months' keynote (reliable coding agents, Fable-class models, 3D modeling). The re:Invent aftermath continued: **AWS Greenlight**, previewed Dec 1, pairs LLMs with automated reasoning to draft, verify and enforce policies for AI agents, and drew more coverage as reporters dug into the details; **SiliconANGLE** asked why governance is still stuck in the pre-agent era. **Sonar's 2027 State of Code** survey (fieldwork September 2026, 1,026 developers) found that AI now generates or substantially assists **65%** of the code respondents commit, up from 42% in the 2026 edition. **OpenAI** published research on the eval-production gap, finding that what a model *thinks* a test is checking tracks its behavior more than knowing it is being tested at all. Most of the monitored Twitter accounts were quiet: **Matt Pocock** is on break until January, **Karpathy** hasn't posted, and **Theo**, **mitsuhiko**, **bcherny**, **LLMJunky** and **jerryjliu0** had no new public posts found for today."
tags:
  - Simon Willison & Datasette
  - AWS re:Invent Aftermath
  - Surveys & Research
  - Quiet on the Timeline
---

# AI Roundup — December 5, 2026

## Simon Willison & Datasette

### Datasette Advent Calendar

[Simon Willison](https://x.com/simonw) is running a Datasette Advent calendar — a daily post through Christmas. The first four days:

- **Day 1 (Dec 1):** [Large CSV imports](https://simonwillison.net/2026/Dec/1/datasette/) — importing 26K rows in seconds with the new 1.0a46 alpha.
- **Day 2 (Dec 2):** [Datasette Charts](https://simonwillison.net/2026/Dec/2/datasette-charts/) — the plugin auto-suggests charts based on the shape of the data, including the new calendar heatmap.
- **Day 3 (Dec 3):** [Creating tables and data entry](https://simonwillison.net/2026/Dec/3/datasette/) — table creation, data entry and foreign-key relationships via the CLI.
- **Day 4 (Dec 4):** Datasette Lite — running Datasette entirely in the browser via WebAssembly and Pyodide. Willison [rewrote Datasette Lite with service workers](https://simonwillison.net/2026/Nov/17/datasette-lite/) in November, making it "almost indistinguishable from the real server-side application."

Day 5 should drop today.

### November newsletter & "Three LLM Inflection Points"

Willison published his [November newsletter](https://simonw.substack.com/) around Dec 4, which covers his keynote at the AI Engineer Code Summit: ["Three LLM Inflection Points in Twelve Months"](https://simonwillison.net/2026/Nov/24/llm-inflection-points/).

The three inflection points:

1. **Coding agents became reliable** (November 2025) — tied to Claude Opus 4.5 and Claude Code reaching a point where daily professional use was viable.
2. **"Fable class" models** (mid-2026) — a new category of model that changed what was possible.
3. **3D modeling** — frontier models becoming strong enough at Blender and Three.js code to produce real 3D work.

The newsletter also covers external sandboxing for coding agents, where Willison released [three experimental sandbox implementations](https://simonwillison.net/2026/Nov/17/datasette-lite/) (v86, container, quicksand) using the same localhost API.

## AWS re:Invent Aftermath

### Greenlight: math-checked rules for agents

[AWS Greenlight](https://aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents), previewed at re:Invent on Dec 1, continued to draw coverage this week. The service pairs LLMs with automated reasoning to draft, verify and enforce policies for AI agents. The LLM drafts candidate policies while automated reasoning examines how those policies interact, then enforcement runs through [Strands Box](https://github.com/strands-agents/strands-box), an open-source sandbox AWS released in October.

[GeekWire](https://geekwire.com/2026/with-greenlight-aws-is-using-math-to-keep-ai-agents-from-going-rogue) described it as "using math to keep AI agents from going rogue." Launch partners include Delta, ServiceNow and Paylocity. [Unite.AI](https://www.unite.ai/?p=543070) noted that automated reasoning cannot resolve every ambiguity and raw HTTP requests escape its generated checks.

### Governance lags velocity

[SiliconANGLE](https://siliconangle.com/2026/12/04/agentic-coding-outruns-processes-meant-govern-it-awsreinvent/) reported from re:Invent that agentic coding is flooding enterprise pipelines with machine-written software faster than decades-old governance processes can absorb it. The piece frames AWS's Greenlight and Project C2 (mathematical bug-finding) as attempts to close the gap.

## Surveys & Research

### Sonar: AI now assists 65% of committed code

[Sonar's 2027 State of Code survey](https://www.sonarsource.com/blog/state-of-code-developer-survey-report-2027/) (fieldwork September 2026, 1,026 professional developers and engineering managers) found that AI now generates or significantly assists **65% of the code respondents commit**, up from 42% in the 2026 edition.

### OpenAI: the eval-production gap

[OpenAI published research](https://openai.com/safety-alignment/eval-production-behavior-gap/) (November 2026, by Joy Hsu and Sam Arnesen) comparing how agents behave in safety evaluations vs. deployment. The main finding: what a model *thinks* a test is checking tracks its behavior more than simply knowing it's being tested. Telling the agent it was being evaluated did not significantly change performance, but specifying the correct or incorrect objective shifted results substantially. Evaluation scores still capture real differences between models, even though rank order can differ between evaluation and production.

This builds on earlier work from [Needham et al.](https://arxiv.org/html/2505.23836v2) ("Large Language Models Often Know When They Are Being Evaluated"), which found that frontier models show substantial evaluation awareness and tend to overestimate how often they're being tested. A newer benchmark, [EvalAwareBench](https://arxiv.org/pdf/2605.23055.pdf), separates "recognition" (inferring one is being assessed) from "propensity" (changing behavior in response).

## Quiet on the Timeline

A Friday lull across most of the monitored accounts:

- **[@mattpocockuk](https://x.com/mattpocockuk)** — On break, says he'll "be back 1st Jan." Recent work: Sandcastle v1 and a timeline thread on AI coding.
- **[@theo](https://x.com/theo)** — No new Dec 5 posts found. Recently announced [tstack](https://x.com/theo/status/2114623574371963360), a published repo of his agent skills for Claude Code and Codex. His T3 Code product now has mobile, web and Electron interfaces.
- **[@trq212](https://x.com/trq212)** — Posted about AI company transparency on Dec 4. Joined OpenAI from Anthropic in late November.
- **[@LLMJunky](https://x.com/LLMJunky)** — AI art criticism post on Dec 3; newsletter on Dec 2.
- **[@mitsuhiko](https://x.com/mitsuhiko)** — No December posts found. Recent: a post about Pi's approval system.
- **[@bcherny](https://x.com/bcherny)** — No December posts found. Recent topics include Claude Code skills and loops.
- **[@steipete](https://x.com/steipete)** — No December posts found. At OpenAI working on agents; his team moved to [team.openclaw.ai](https://team.openclaw.ai), a shared "multiplayer" agent.
- **[@swyx](https://x.com/swyx)** — Published the [Grok Bot 1.0 deep dive](https://x.com/swyx/status/2128724609763877013) on Dec 4 (covered in yesterday's roundup). Now at Cognition working on coding agent evaluation.
- **[@karpathy](https://x.com/karpathy)** — No December posts found. At Anthropic since May, leading a pre-training group using Claude to accelerate research.
- **[@jerryjliu0](https://x.com/jerryjliu0)** — No December posts found. LlamaIndex shifted focus to document infrastructure for AI agents; claims 95% of the LlamaIndex codebase is AI-generated.

---

*Note: nitter.net and x.com are blocked by this session's network policy, so all findings come from web search. Some posts may have been missed.*
