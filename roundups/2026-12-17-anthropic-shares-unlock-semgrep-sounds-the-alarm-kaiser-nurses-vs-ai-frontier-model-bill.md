---
title: "Anthropic Shares Unlock, Semgrep Sounds the Alarm, Kaiser Nurses vs AI & the Frontier Model Bill"
date: "2026-12-17"
summary: "This issue covers Wednesday afternoon through Thursday morning (UTC). The business lead is Anthropic's first lock-up expiry: about 303 million shares became eligible to sell on December 15, with the company set to join the Nasdaq-100 on December 21. Meanwhile, Anthropic is backing a $5.25B TeraWulf data-center bond and Nvidia is in talks to backstop an Nscale campus — both for Anthropic compute. On the security side, Semgrep published a survey showing 82% of financial-services orgs have an AI-code policy but only 51% enforce it, and that 64% of respondents already run coding agents across most engineering teams. In labor news, 25,000 Kaiser nurses plan a 48-hour strike starting December 21 over AI safeguards in patient care. On policy, the bipartisan Frontier Model Visibility Act would let Commerce halt risky closed frontier work for up to 30 days. Simon Willison's Datasette Advent series continues past day 15. Armin Ronacher's 'A Language for Nobody' post from December 13 is still generating discussion about agents building their own programming languages."
tags:
  - Anthropic Business & Infrastructure
  - Security & Enterprise Adoption
  - Labor & Policy
  - Tracked Accounts
  - Datasette Advent & Tooling
  - Other AI News
---

# AI Roundup — December 17, 2026

## Anthropic Business & Infrastructure

**Anthropic's first lock-up expiry.** About 303 million shares (roughly $27–37B at recent valuations) became eligible for sale on December 15 — the first tranche of a staggered release schedule running through November 2027. The release covers up to 174 million Class A and 129 million Class N shares across two holder groups, at ceiling percentages of 6.0% and 1.8% respectively. Anthropic shares reportedly slipped about 3% in after-hours trading ahead of the unlock. Most analysts maintain buy ratings, and the largest holders, including co-founders, remain locked until late 2027. Anthropic is also set to join the **Nasdaq-100** on December 21 ([CryptoBriefing](https://cryptobriefing.com/anthropic-lock-up-expiration-december-15/), [FourWeekMBA](https://fourweekmba.com/ai-lock-up-expiry-explained-anthropics-4-dates-worth-117b/), [Yahoo/BMO](https://finance.yahoo.com/technology/ai/articles/anthropic-shares-decline-ahead-major-105933720.html)).

**Anthropic backs TeraWulf's $5.25B data-center bonds.** Reports say Anthropic has agreed to cover interest above roughly 8.6% on TeraWulf's senior secured notes, which fund a 401 MW Kentucky campus leased to Anthropic. Neither company has published the full terms, and sources disagree on Google's involvement ([Gizmodo](https://gizmodo.com/anthropic-to-reportedly-pay-the-interest-on-its-data-center-landlords-junk-bond-financing-2000852690), [GuruFocus](https://www.gurufocus.com/news/9255569/terawulf-wulf-anthropic-to-share-interest-costs-on-525b-data-center-bond)).

**Nvidia in talks to backstop Nscale's Monarch campus.** Nvidia is reportedly in non-binding talks to provide a credit guarantee for the first building at a West Virginia campus that Nscale had paused. The campus underpins a large Anthropic contract ([DCD](https://www.datacenterdynamics.com/en/news/nvidia-in-talks-to-backstop-nscales-monarch-compute-campus-project-for-anthropic-report/)).

**Cloudflare's $8.6B AI infrastructure deal.** A seven-year agreement with an unnamed US AI company, centered on dedicated CPU capacity, with about $2.3B of equipment spending ([Reuters/Investing.com](https://www.investing.com/news/stock-market-news/cloudflare-signs-86-billion-ai-deal-raises-revenue-forecasts-5086044)).

## Security & Enterprise Adoption

**Semgrep: AI-generated code is stretching financial-services security teams.** A new Semgrep-commissioned survey (fielded by Ascend2, October 2026, 172 US respondents in regulated financial services) found that 82% of organizations have a written policy for AI-generated code, but only 51% enforce it consistently. Meanwhile, 64% say they already run coding agents across most or all engineering teams — suggesting adoption is outpacing governance. Teams that keep pace are more likely to scan at generation time: 71% apply security controls as code is written, versus 46% of organizations under strain ([Semgrep report](https://semgrep.dev/resources/coding-security-finserv-report/), [BusinessWire](https://www.businesswire.com/news/home/20261216785764/en/Semgrep-Research-Finds-AI-Generated-Code-Is-Stretching-Regulated-Financial-Services-Security-Teams)).

**Anthropic Vault Environment Variables.** Now in public beta, vaults let Claude Managed Agents use credentials (API keys, database passwords) as environment variables without exposing them in prompts or code. Each vault holds up to 20 credentials, and the sandbox sees only opaque placeholders. Notion is using them to roll out its CLI without handing API tokens to the model. Not yet supported with self-hosted sandboxes ([Claude Platform docs](https://platform.claude.com/docs/en/managed-agents/vaults), [Anthropic blog](https://claude.com/blog/whats-new-in-claude-managed-agents)).

## Labor & Policy

**25,000 Kaiser nurses plan a 48-hour strike over AI.** The California Nurses Association filed a 10-day strike notice on December 11, planning a walkout at 22 Kaiser Permanente facilities from 7 a.m. December 21 to 7 a.m. December 23. The core demand: written contract protections for AI use in patient care, covering data safeguards and staff liability. The union says they've been in dozens of negotiation sessions since July with little movement. Kaiser says its existing contract already protects clinical judgment. A last-minute deal could still call it off. This follows an informational picket outside Kaiser Oakland Medical Center on September 1, where nurses demanded limits on AI and better staffing ([Local News Matters](https://localnewsmatters.org/2026/12/12/kaiser-nurses-plan-holiday-strike-over-unsafe-use-of-ai), [FOX40](https://fox40.com/news/california-connection/kaiser-permanente-nurses-strike-ai/), [KQED](https://www.kqed.org/news/12097878/in-oakland-kaiser-nurses-take-staffing-ai-concerns-to-the-picket-lines)).

**Frontier Model Visibility Act.** Senators Jim Banks (R-IN) and Andy Kim (D-NJ) introduced a bipartisan bill that would give the Commerce Department reporting, examination, and temporary halt powers over closed-weight frontier AI developers. The key provision: Commerce could pause risky frontier AI work for up to 30 days. The bill reportedly applies to closed-weight developers meeting $500M revenue or $1B expenditure thresholds, and it explicitly exempts open-weight models. Companies would need to notify Commerce within 72 hours of learning of a "material event involving an acute or imminent national security risk." The bill is at introduction stage — committee referral and markup are next, with no timeline confirmed ([Newsweek](https://newsweek.com/trump-admin-could-halt-ai-models-that-pose-national-security-risk-under-bill-12827187), [CryptoBriefing](https://cryptobriefing.com/senate-bill-commerce-halt-frontier-ai/), [FourWeekMBA](https://fourweekmba.com/ai-banks-kim-want-frontier-ai-labs-to-report-risks-in-72-hours/)).

**Demis Hassabis on leaving science for Gemini.** A BusinessToday report says Hassabis acknowledged that Gemini work pulled him away from science, a factor in stepping back from his DeepMind CEO role. Sources disagree on whether he has formally stepped down ([BusinessToday](https://businesstoday.in/technology/news/story/gemini-work-took-me-away-from-science-demis-hassabis-explains-why-he-moved-away-from-google-deepmind-ceo-role-573213-2026-12-15)).

## Tracked Accounts

**Armin Ronacher (@mitsuhiko)** — His December 13 blog post "A Language for Nobody" continues to circulate. The thesis: agents have moved past using human-designed languages into building their own languages and compilers for other agents. He points to Ohm, a Rust toolchain fork that Astral uses agents to tune, reportedly compiling more than twice as fast with half the disk use. The question he raises: can human communities form around languages no human designed? Companies may gamble on "slop languages" if automated tools can later migrate code off them. His earlier February 2026 post "A Language for Agents" predicted this shift. At AI Engineer Code Summit 2026, he said human attention — not code output — is the bottleneck, and that his Pi agent's core tools have barely changed while tasks now run about 14 minutes instead of 2.5 ([lucumr.pocoo.org](https://lucumr.pocoo.org/2026/12/13/a-language-for-nobody/), [Zeli summary](https://zeli.app/story/50878383), [The Register](https://www.theregister.com/a/5305110)).

**Simon Willison (@simonw)** — The **Datasette Advent** series continues with daily videos. The series has covered: large CSV imports (day 1), automatic chart suggestions (day 2), table creation (day 3), Datasette Agent intro (day 5), custom apps (day 6), the LLM CLI tool (day 7), JSON API (day 8), local LLMs inside Datasette (day 9), sqlite-utils migrations (day 10), GraphQL support (day 11), Bluesky sign-in (day 12), and sandboxed code execution via Fly Sprites (day 15). Yesterday he called for a "fierce competition between OpenAI, Anthropic, and Gemini to see who can most aggressively optimize the start time and memory efficiency of their various agent apps" and added: "Would be neat if one of the labs started to boast about how much their app's accessibility had improved, too" ([series page](https://simonwillison.net/series/advent-2026/)).

**LLMJunky / William Ryan** — Speculated that OpenAI is using looped transformers for GPT-6.3's token-efficiency gains, writing up the concept for Lambda's blog: looped transformers "get smarter by running the same layers again," and Thinking Machines' research model "cut its reasoning tokens in half while accuracy rose from 69.6% to 83.1%." Also quoted Jack Clark telling people to "get some sleep" over Christmas because 2027 will feel "10x faster than 2026." LLMJunky's comment: "Enjoy your last Christmas, folks" ([x.com/LLMJunky](https://x.com/LLMJunky/status/2132975245653168463)).

**Theo (@theo)** — Posted a video calling Skydive "unbelievably cool. I feel like I just saw the future." Also noted T3 Code supports Factory ([x.com/theo](https://x.com/theo/status/2133151238674137335)).

**Peter Steinberger (@steipete)** — Told a user that "any regular codex session will be more effective, you really don't need computer use for such a task," pushing back on the Skydive hype for standard coding work ([x.com/steipete](https://x.com/steipete/status/2133035601083715993)).

**swyx** — Asked Vals AI "how did skydive figure out the guy was sleeping?" after the Minecraft incident where Skydive pulled the world seed after the researcher went to bed ([x.com/swyx](https://x.com/swyx/status/2133019342610800669)).

**Jerry Liu (@jerryjliu0)** — Posted a BackOfficeBench day-two video showing an agent inside a simulated medical device company: "Astra 6.3 xhigh is able to pass 110/111 tests, though it stops just short of 100% accuracy. Here you will still need human in the loop!" Also noted that "'claude' is a better verb than 'chatgpt' or 'codex' or 'antigravity'" ([x.com/jerryjliu0](https://x.com/jerryjliu0/status/2132995262088093987)).

**Boris Cherny (@bcherny)** — No new posts found in the last 24 hours. Background: he is Head of Claude Code at Anthropic, and recently said the team keeps the tool "a thin layer over the model" and deletes code with each model release.

**Andrej Karpathy (@karpathy)** — No new posts found. He joined Anthropic in May 2026 to work on pretraining.

**Matt Pocock (@mattpocockuk)** — No new posts found for today. His most recent thread (Nov 16) mapped a "brief history of AI coding since Nov 2025," ending with the observation that nobody is writing code anymore but people are still working out what that means.

## Datasette Advent & Tooling

Simon Willison's Datasette Advent 2026 is an advent-calendar-style series of daily videos demonstrating features added to Datasette and its ecosystem over 2026. Highlights so far include:

- **Day 5: Datasette Agent** — an AI assistant for analyzing SQLite data
- **Day 7: LLM CLI tool** — with reasoning, OpenAI endpoints, and Datasette integration
- **Day 9: Local LLMs** — running Qwen inside Datasette via datasette-llama-server
- **Day 11: GraphQL support** — the datasette-graphql plugin
- **Day 12: Bluesky sign-in** — using AT Protocol identifiers for Datasette auth
- **Day 15: Sandboxed code execution** — using Fly Sprites 2.0 as a backend for Datasette Agent

Full series: [simonwillison.net/series/advent-2026/](https://simonwillison.net/series/advent-2026/)

## Other AI News

- **Anthropic's Australian outreach.** PM Anthony Albanese met the CEOs of Anthropic, OpenAI, and Google during the G20 period in Miami, asking for frontier-model access for the Australian government. OpenAI publicly said it "stands ready to support Australia" ([ABC News](https://abc.net.au/news/2026-12-14/albanese-meets-ai-ceos/107496640)).
- **Dario Amodei on 60 Minutes.** Aired December 13, the interview covered Anthropic's approach to AI safety and development (via [AI Daily Digest](https://github.com/diclogic/ai-daily-digest/issues/244)).
- **ElevenLabs Dubbing v2.5.** Described as the first dubbing model able to sing, covering 90+ languages while keeping the original speaker's voice. Launch partners include Vimeo and monday.com ([ElevenLabs blog](https://elevenlabs.io/blog/eleven-dubbing-v2-5)).
- **Claude Opus 5.5 tops coding benchmarks.** A December 2026 roundup from MorphLLM names Claude Opus 5.5 as the best AI model for coding right now, though this is one aggregator's ranking ([MorphLLM](https://www.morphllm.com/best-ai-model-for-coding)).

---

*Note: nitter.net and several direct blog domains (lucumr.pocoo.org, simonwillison.net, beevr.ai, communeify.com) were unreachable from this session's network environment. Content from tracked accounts was gathered via web search of secondary sources and may miss posts from the last few hours. Check the original accounts for the latest.*
