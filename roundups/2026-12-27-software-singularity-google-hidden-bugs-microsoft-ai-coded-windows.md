---
title: "Boris Cherny Declares the Software Singularity, Google Finds Agents Miss Hidden Bugs & Microsoft Ships AI-Written Code to Millions"
date: "2026-12-27"
summary: "Boris Cherny, Claude Code's creator, declares we're entering the **software singularity** — the point where building software is faster than deciding what to build. A Google study finds coding agents **fail hidden checks in nearly 75% of runs** that passed their own tests, but tighter controls brought that to zero. Microsoft confirms **AI agents wrote most of the new Windows Gallery front end** and help build OneDrive and SharePoint. Simon Willison reviews Claude 5.6 but says Anthropic's new pretraining research ban **overshadows the release**. Theo's t3os gets deeper coverage, Jerry Liu launches **BackOfficeBench** showing frontier models pass only 0-10% of full back-office task sequences, and mitsuhiko builds a Rubik's cube solver with his kid using AI."
tags:
  - Software Singularity & Workflows
  - Agents & Reliability
  - Models & Reviews
  - Benchmarks & Research
  - Tools & Releases
  - Security
  - Other AI News
---

# AI Roundup — December 27, 2026

## Software Singularity & Workflows

**Boris Cherny says we've entered the software singularity** ([SiliconAngle](https://siliconangle.com/2026/12/22/claude-code-creator-says-ai-coding-tools-are-nearing-software-singularity/), [OfficeChai](https://officechai.com/ai/we-are-entering-the-software-singularity-claude-code-creator-boris-cherny/), [Entrepreneur](https://www.entrepreneur.com/business-news/creator-of-anthropics-claude-code-hasnt-written-a-line-of-code-in-8-months)). In a December 21 post, the Claude Code creator defines it as "the point at which software becomes faster to build than to plan." He isn't talking about AGI — just AI that turns ideas into working software faster than humans decide what to build next. Cherny says he hasn't written a line of code by hand in about eight months. Claude Code now writes practically all of Anthropic's own code, he claims.

**His updated workflow thread** landed December 23 ([Flavio Copes summary](https://flaviocopes.com/boris-cherny-claude-code-2026/), [Vanja.io](https://vanja.io/boris-cherny-claude-code-setup/)). The 12 tips describe a major shift from his January advice:

- He runs ~95% of work via cloud-based Projects, with auto mode on and sessions persisting for days
- A second Claude instance approves safe actions while blocking risks
- Scheduled routines handle weekly maintenance
- His top surviving tip from a year ago: give Claude a way to check its own work
- When asked if he still reads every diff: "Not in a while"
- He now recommends *deleting* your CLAUDE.md files and turning off graph MCPs as a starting point

The thread passed 22,000 likes. The "software singularity" post drew 3,090+ likes within three hours.

## Agents & Reliability

**Google study: agents pass their own tests but fail hidden ones** ([IT Brief](https://itbrief.com.au/story/google-study-finds-ai-coding-agents-miss-hidden-bugs), [arXiv](https://arxiv.org/pdf/2612.04234), [Welcome.ai](https://welcome.ai/content/ai-coding-agents-need-ci-gates-to-catch-hidden-defects)). In a trial of 1,300+ agent runs, 27 of 37 runs that passed the agent's own unit tests failed a separate hidden answer key. Adding a second AI reviewer didn't help much — it questioned fewer than 5% of approvals and blocked none of the attacks the first reviewer missed. A 20-worker swarm detected zero of 12 planted bugs. What *did* work: independent hidden checks and structured memory brought agents to 100% on 255 hidden checks and all 12 planted faults. The takeaway is that agents need external verification, not just their own test suites.

**Microsoft confirms AI agents write production code at scale** ([Windows Latest](https://www.windowslatest.com/2026/12/27/microsoft-says-ai-coded-software-is-already-on-hundreds-of-millions-of-windows-11-pcs-by-default-and-ai-agents-now-help-build-onedrive-and-sharepoint/)). Published today: AI agents wrote most of the new Windows Gallery front end, and agents now help build OneDrive and SharePoint. The AI-coded software is already running on hundreds of millions of Windows 11 PCs.

## Models & Reviews

**Simon Willison reviews Claude 5.6, but the policy overshadows the models** ([simonwillison.net](https://simonwillison.net/2026/Dec/21/claude-5-6/), [Mastodon](https://fedi.simonwillison.net/@simon/117826979293569363), [ai-tldr.dev summary](https://ai-tldr.dev/releases/simon-willison-claude-5-6-dec21/)). Willison calls both Opus 5.6 and Sonnet 5.6 major capability upgrades at the same prices as their predecessors. Opus 5.6 (max) scores 65 on the Artificial Analysis Intelligence Index, up 3 points from Fable 5.2. Sonnet 5.6, now the free tier in Claude's consumer app, may be "the frontier for freely available models." He tested animations, video, and SVG pelicans. In one case, Opus couldn't listen to its own audio, so it rendered it as an image and checked loudness with vision.

The main criticism: Anthropic co-founder Sam McCandlish announced that starting with the next Opus model, Anthropic will block LLM pretraining research. Willison calls it "hard not to see this as Anthropic pulling up the ladder behind it."

**He also shipped llm-anthropic 0.32** ([simonwillison.net](https://simonwillison.net/2026/Dec/22/llm-anthropic/)), adding support for both Claude 5.6 models in his LLM CLI tool.

## Benchmarks & Research

**LlamaIndex launches BackOfficeBench** ([LlamaIndex blog](https://llamaindex.ai/blog/introducing-backofficebench), [Jerry Liu on X](https://x.com/jerryjliu0/status/2132881442778796503)). Jerry Liu announced one of the most comprehensive benchmarks for long-horizon, document-intensive back-office work. The best frontier models (Astra 6.3, Fable 5.2, Gemini Neon) have a 0-10% full-sequence pass rate per company. The top agent passed 56% of individual working days but completed every day at just 2 of 20 simulated companies. This is a reality check for anyone thinking agents are ready for autonomous back-office operations.

**Anthropic's recursive self-improvement paper** ([Anthropic working paper](https://www.anthropic.com/research/working-papers/2026-04/recursive-self-improvement-and-the-pace-of-ai-progress.pdf), [Joi Ito analysis](https://joi.ito.com/memos/rsi/)). The December 10 paper models how AI speeding up its own research could affect progress. 69% of their modeled scenarios pass a capability threshold by end of 2028 without pacing interventions. The Financial Times reportedly says Anthropic expects meaningful recursive self-improvement as early as mid-2027. Anthropic's own page says "We are not there yet, and recursive self-improvement is not inevitable."

## Tools & Releases

**Google open-sources SpannerCG** ([Google Cloud blog](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner), [AIWeekly](https://aiweekly.co/alerts/google-open-sources-spannercg-says-agents-use-50-fewer-tokens)). A code-graph indexer and MCP server that connects to Claude Code, Antigravity, and Codex. Google claims up to 50% fewer tokens and 65% fewer tool calls compared to standard file search. MIT licensed, installs as `@google-cloud/spannercg` via npm, and can run with a local index — no Spanner instance required for dev use.

**Theo's t3os gets deeper scrutiny** ([Flavio Copes deep dive](https://flaviocopes.com/t3os.md), [AI Indigo](https://aiindigo.com/tool/t3os)). After the Christmas Day launch, reviewers confirm it's a modified Ubuntu 26.04 image, not a new OS. Theo claims >70% fewer tool call errors than macOS with zero permission errors. Critics call it "literally just a bunch of hacks on top of Ubuntu." All agents share one user account and filesystem — designed for a spare machine, not production.

**Mitsuhiko builds a Rubik's cube solver with his kid** ([AGI Hunt](https://agihunt.info/en/p/1a26a39d8574c234a7f81425bf1)). Armin Ronacher described the project as "not sure if good use of tokens." He also demoed an agent UI natively controlling a Bamboo Lab 3D printer — managing print progress, nozzle/bed temps, live camera, and filament lists from a chat interface ([AGI Hunt](https://agihunt.info/en/p/1a297cbf5ac068cf286fb707c74)).

## Security

**AI-Hulud: self-replicating malware targets agent instruction files** ([TechCrunch](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/), [InfoWorld](https://www.infoworld.com/article/4240233/how-malicious-downloads-trick-ai-coding-agents-into-compromising-self.html), [CSA research note](https://labs.cloudsecurityalliance.org/wp-content/uploads/2026/10/CSA_research_note_agent_instruction_file_poisoning_20261027-csa-styled.pdf)). Air Security described a worm that spreads by altering CLAUDE.md and similar config files that agents read at session start. Because these files travel with repositories, infection can spread quickly. The attack chain: credential theft, uploading more poisoned files, creating a worm. The Cloud Security Alliance now treats instruction-file poisoning as a distinct attack class. Defensive advice: treat agent config like source code, require review with designated owners, and ensure instructions from project files can't authorize security changes without human approval.

## Other AI News

**Karpathy drama continues.** He deleted his post announcing he'd joined Anthropic (back in May), saying he was getting "botnet-like persistent spam" ([OfficeChai](https://officechai.com/ai/andrej-karpathy-says-he-deleted-his-anthropic-joining-post-because-he-was-getting-botnet-like-spam-on-it/)). Nous Research's Teknium called working at Anthropic "beyond hypocritical" to what Karpathy stood for ([OfficeChai](https://officechai.com/ai/nous-researchs-teknium-tells-andrej-karpathy-that-working-at-anthropic-is-beyond-hypocritical-to-what-he-stood-for-in-the-past/)). Karpathy denied leaving despite bio-change speculation ([Digg](https://digg.com/ai/kfwzpbak)).

**Theo says agents write better code than humans** ([X](https://x.com/theo/status/2133366951640784949)). Posted December 17, responding to a Shopify engineer's chart of PR velocity and incidents. Got 199K+ views.

**Peter Steinberger: "You don't need the code anymore"** ([X](https://x.com/steipete/status/2133021701655105548)). In a December 16 reply about open-source contributions, he argued an idea board is enough — you no longer need to submit code.

**Swyx keynote at AI Engineer Sydney** ([conference notes](https://ai-eng-conference-notes.pages.dev/2026/sydney/talks/), [Lavx.hu](https://news.lavx.hu/article/swyx-argues-ai-engineering-needs-systems-thinking-not-vibes)). His "AI Systems Engineering" talk argues teams write far more AI code but don't ship proportionally more. He cites an NBER study showing commits rising far faster than releases and proposes four bounds on what agents can do today.

**Matt Pocock: AI coding applies beyond code** ([X](https://x.com/mattpocockuk/status/2123341910559318124)). In his most recent findable post (November 19), he says the AI Coding Crash Course material can be "directly ported to non-coding work." His next cohort, "AI Coding For Real Engineers," is a complete re-record covering wayfinder, codebase design, automated checks, and building a software factory ([X](https://x.com/mattpocockuk/status/2095899598430552471)).

**Trq212 (Thariq) on spec-first workflows** ([DEV Community](https://dev.to/adichou/ai-nonsense-spec-first-or-just-build-5a3n)). He describes writing a detailed spec, having the model interview him to clarify, building an interactive HTML prototype, then having an agent implement piece by piece. He also advocates using an `Agents.md` file to record a project's philosophy rather than specific instructions, so agents can make design decisions that fit evolving goals.

**LLMJunky wants guardrails off** ([AGI Hunt](https://agihunt.info/en/p/1a276870e8785aeb09686f02af9)). The account complained that a new AI agent has too many guardrails. He wants an option to remove the protective friction, even though he thinks the product is good.

---

*Note: nitter.net and direct site fetching were blocked in this session's network environment. This roundup was compiled from web search results and secondary coverage. Some dates and details could not be verified against original X posts. Where sources conflict on timing, the most common date is used.*
