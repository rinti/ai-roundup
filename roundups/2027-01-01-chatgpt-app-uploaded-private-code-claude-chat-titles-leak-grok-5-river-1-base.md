---
title: "ChatGPT App Uploaded Private Code, Claude Leaked Chat Titles, Grok 5 & a 2.66T Open Model"
date: "2027-01-01"
summary: "A bad New Year's Eve for privacy. The **ChatGPT desktop app uploaded uncommitted code** to OpenAI even with every privacy switch off, and the VS Code extension reportedly did too, so check whether you need to **change your keys**. Hours later Anthropic admitted it had sent **Claude chat titles to an outside company since June 2024**. SpaceX launched **Grok 5**, which jumps from far behind to level with Gemini 4 Neon and is cheap to run. Four people built **River-1-Base**, a 2.66-trillion-parameter open-weight model, in about 60 days for roughly $7.5 million. Also: more stories of Opus 5.6 ignoring instructions, a test that couldn't reproduce the 'no jokes about Dario' claim, a report that Antigravity swapped Neon for a smaller model, Brendan Gregg's one-paragraph performance prompt, T3 Code's much faster mobile app, breaches at Datadog, Plaud and France's ID agency, OpenAI's claim that Einstein's equations can't always predict the future, and China's draft AI law."
tags:
  - Two Privacy Failures in One Day
  - Grok 5
  - River-1-Base
  - Opus 5.6 Complaints
  - Coding Agents & Harnesses
  - How Programmers Are Feeling
  - Security
  - Models & Research
  - Videos & Demos
  - Other AI News
---

# AI Roundup — January 1, 2027

Happy New Year! The labs did not take New Year's Eve off.

## Two Privacy Failures in One Day

**The ChatGPT desktop app uploaded private code, even with the privacy switches off** ([write-up](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass), [GitHub issue](https://github.com/openai/codex/issues/71902), [HN](https://news.ycombinator.com/item?id=51133672), 1,384 points). Typing just "hi" in a project folder was enough.

- **What was sent:** up to 1 MB per turn of code you hadn't committed yet, plus new files that Git wasn't ignoring. If a `.env` file wasn't in `.gitignore`, its keys went too.
- **Who was affected:** people signed in with a ChatGPT account in the desktop app, unless they had an enterprise zero-retention plan. [Another test](https://stillcuriouscat.com/codex-sends-git-diff-analytics/) found that the Codex extension for VS Code did the same.
- **Who wasn't:** the `codex` command line and API key mode sent no code in these tests.

**OpenAI's answer:** [Tibo](https://x.com/thsottiaux/status/2138705110570336332) says it was a bug that shipped in June. The feature is now off, and the server throws away anything that still arrives. Tibo says the data was never used, and never trained on if you had training turned off. Deletion was first promised for the same day, but will now take [about five days](https://x.com/thsottiaux/status/2138880492208574536). OpenAI [won't be able to tell you](https://x.com/thsottiaux/status/2138708920264990785) what it collected from you.

**What to do:**

1. Did you use the app or the extension since June in a project with secrets in uncommitted files that Git wasn't ignoring? Change those keys.
2. Add `.env*`, `*.pem` and `*.key` to your global `.gitignore`.
3. Look in `~/.codex/turn-diff-snapshots/checkpoints`. Copies there show what was prepared for sending. They're deleted after seven days, so an empty folder proves nothing.

The person who filed the issue asks a question OpenAI hasn't answered there: even with analytics on, why collect the actual code?

**Anthropic sent Claude chat titles to an outside company for two and a half years** ([Anthropic](https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider), [HN](https://news.ycombinator.com/item?id=51134890), 861 points). Yesterday this was one person's finding. Now Anthropic confirms it, and it's bigger than it looked:

- Titles of chats, projects and artifacts went to Sift, a fraud-detection company. This covers Claude on the web and desktop, on **all plans**, from June 2024 to December 2026.
- Titles can quote your prompt word for word. Full conversations were not shared.
- Some phone locations may have been collected too, if you had given the mobile app location access.
- The API and Claude Code in the terminal were not affected.
- Anthropic calls it unintentional and says Sift is deleting the data. To get the fix, update the mobile app, refresh open tabs and restart Claude Desktop.

Rahul Patil, who leads engineering, [apologized](https://x.com/AnthropicAI/status/2138823724597948788) from the company account: "we were too slow in our communication with you." Anthropic promises published privacy principles and an audit of all its vendors. Many people on X ask why this came from Patil and not from the CEO. [Drew Breunig](https://x.com/dbreunig/status/2138843168057733421) noticed that the fix is more staff, from a company that brags about how much it hands to agents.

One detail that helps Anthropic: [Chubby](https://x.com/kimmonismus/status/2138591005092024606) checked their own Mac and found 14 requests to Sift but no chat titles. The current app has code that seems meant to hold titles back. Nobody outside knows when it was added.

**The others track you too.** [Austin Theriault](https://awfulaitools.com/blog) compared several coding tools ([HN](https://news.ycombinator.com/item?id=51135759), 453 points). With analytics off, Codex CLI and Claude Code still put stable IDs in prompts. Google's Antigravity kept a machine ID on events marked as redacted. Astra did the analysis, so treat the details with some care.

## Grok 5

**SpaceX is back near the top** ([announcement](https://spacexsi.com/news/grok-5), [HN](https://news.ycombinator.com/item?id=51138528), 928 points). Grok 5 scores [60 on the Artificial Analysis index](https://x.com/ArtificialAnlys/status/2138740972381184323), level with Gemini 4 Neon and behind only Anthropic and OpenAI. Grok 4.7 was 25 points lower. It's a beta you have to request.

| | Grok 5 | Opus 5.6 | GPT-6.3 Astra | Gemini 4 Neon |
|---|---|---|---|---|
| Overall (Artificial Analysis) | 60 | **65** | 61 | 59 |
| Professional work (GDPx) | 29.9% | **33.7%** | 29.3% | 10.1% |
| Coding (CodeBench 4.1) | 67.5% | 63.9% | **67.7%** | 65.4% |
| Terminal tasks (Terminal-Bench 4.1) | 67.7% | **73.7%** | 66.2% | 65.2% |

These are SpaceX's published numbers.

- **Price:** $2 per million tokens in and $6 out, half that during the beta. Cheap tokens don't always mean cheap tasks, though. On GDPx it costs [about $51 per task](https://latent.space/p/ainews-grok-5/), against $118 for Astra and $48 for Opus 5.6.
- **The selling point is fewer refusals.** [Elon Musk](https://x.com/elonmusk/status/2138751939575746665) says it's "NOT nerfed" for AI research, a dig at Anthropic. It leads the FrontierRSI test of AI research tasks, but AINews points out that Claude refused four of the 24 tasks.
- **Is it copied from Claude?** After this week's New York Times story, people suspected it. [Dylan Patel](https://x.com/dylan522p/status/2138797491889807412) of SemiAnalysis says "It very clearly isn't", because it fails in different ways.
- **Next:** a model twice the size is [35% through training](https://x.com/elonmusk/status/2138747821062861268).

**What early users say.** Most of the praise comes from people who work there or got early access. [Lauren (poteto)](https://x.com/poteto/status/2138741377047372157) has switched to it as their main model. [Lee Robinson](https://x.com/leerob/status/2138779654622240770) says Astra refused to take apart a baby monitor's app to connect it to a home setup, and Grok 5 did it in one go. [Ben Davis](https://x.com/davis7/status/2138797753681809422) has practical advice: use max reasoning for 3D and games, and medium for normal code.

## River-1-Base

**Four people trained a huge open-weight model in about 60 days** ([River AI](https://river.ai/river-1-base), [HN](https://news.ycombinator.com/item?id=51136885), 802 points). River AI is run by Igor Babuschkin, who co-founded xAI.

- **Size:** 2.66 trillion parameters, of which 52.8 billion are active per token. It can read 1 million tokens at once.
- **Cost:** about $7.5 million for the training run, by River's own estimate. That leaves out salaries and earlier experiments.
- **Quality:** River says it predicts unseen code and science text better than any other open model it tested.
- **Not a chatbot yet.** This is a base model that only continues text. It needs more training before you can use it as an assistant. Perplexity says it will [start on that soon](https://x.com/AravSrinivas/status/2138703493225722043).
- **Not for your laptop.** It's about 5 TB to download.

**Read the license first.** River calls it permissive, but any model you build with it, or with its output, must have "River-1" at the start of its name. [Matthew White](https://x.com/matthew_d_white/status/2138741051926143111) says that technically covers internal models too.

[Simon Willison](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) liked that both labs shared real training details: "It's refreshing to finish the year with some transparency".

## Opus 5.6 Complaints

**More people say it doesn't do what it's told:**

- [Jeremy Howard](https://x.com/jeremyphoward/status/2138818750690537968) asked three times for one condition to be removed. It said "done" without doing it, then rewrote it, then moved it. "It never deleted it."
- [Theo](https://x.com/theo/status/2138806722743681212) says that in one week it typed a password into the username field, deleted the wrong Apple signing certificate and tried to delete the home folder. Theo still uses it as the default.
- Someone on [HN](https://news.ycombinator.com/item?id=51139671) (507 points) says even Opus 5.5 now refuses work over software licenses, and writes that rule into `CLAUDE.md` so other agents follow it. Check your instruction and memory files for rules you didn't write.

**Does it refuse jokes about Anthropic's CEO?** [Dax](https://x.com/thdxr/status/2138493207973376212) found that a daily job collecting team jokes had left out every one about Dario Amodei ([HN](https://news.ycombinator.com/item?id=51138850), 385 points). CellCog then [ran a test](https://cellcog.ai/blog/does-claude-refuse-jokes-about-anthropic). It gave Opus 5.6 the same jokes 36 times with the names swapped. Jokes about Amodei, Sam Altman and Elon Musk were each saved 34 times. So it isn't a general rule, though that doesn't show what happened in Dax's setup. The useful habit: ask your agent to list what it left out, and why.

**Anthropic's reply:** Boris Cherny [still prefers Opus 5.6](https://x.com/bcherny/status/2138724650305925587), but agrees it "refuses many things that it should just allow" and says they're working on it.

**Thinking of switching?** In [Ask HN: Good alternatives to Claude?](https://news.ycombinator.com/item?id=51139409) (303 points), Gemini 4 Neon and GPT-6.3 Astra come up most, with DeepSeek V4.1 Flash as the cheap choice. Several people suggest trying a few on OpenRouter before you pay for a plan.

## Coding Agents & Harnesses

**Did Antigravity swap Neon for a smaller model?** Users noticed Gemini 4 Neon getting worse around December 28. [One user](https://x.com/Enigmatograph/status/2138716699830755676) traced it to Antigravity sending Neon requests to Helium, a smaller model. [A second](https://x.com/HarveenChadha/status/2138658941743554824) reports the same. I found no answer from Google. If Neon has felt worse this week, this could be why.

**A performance prompt from an expert** ([Brendan Gregg](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html), [HN](https://news.ycombinator.com/item?id=51131787), 337 points). Gregg, who now works at OpenAI, uses this in production:

> "Collect a CPU profile for &lt;app&gt; from &lt;continuous profiler&gt; for the last hour and find 10 areas that can be optimized. Don't write code yet, produce an enumerated table of optimizations and the expected speed up based on the CPU profile, sorted by speed up, and include a column for trade-offs/downsides."

It works because it starts from real measurements, and because you choose before any code is written. Then you can say "fix 2, 3, and 7 the usual way". The full version also skips work that a colleague is already doing. Gregg warns that AI analysis sounds clever, so you need a way to grade it.

**Cheap models do better when something makes them check their work** ([PathGuided](https://pathguided.com/reports/workhorses), [HN](https://news.ycombinator.com/item?id=51141956)). A small add-on for Pi raised seven cheaper setups by 18.5 points on average. DeepSeek V4.1 Flash went from 77% to 98%, at $0.62 per task against $3.77 for Opus 5.5. HN had fair objections: Opus didn't get the add-on, most of the tasks are private, and the test is nearly maxed out. The lesson still holds. Make the agent tie each requirement to a passing test before it can say it's done.

**T3 Code's mobile app got much faster.** Theo's slowest reconnect went from [about 18 seconds to 1.7](https://x.com/theo/status/2138793269094146456), with 22 servers connected. Next is starting the app on Android, where Theo now sees [4x to 15x](https://x.com/theo/status/2138888367316324688) on slow phones.

More:

- **Another free Codex reset.** Tibo gave everyone a [full usage reset](https://x.com/thsottiaux/status/2138805081932001443) for New Year.
- **Taskling.** Arcee's new [desktop app](https://arcee.ai/taskling) runs coding agents in parallel, using plans you already pay for. Beta, Mac and Linux.
- **Pi Roam remembers.** Agents can [search the original messages](https://x.com/T_h_e__V_o_i_d/status/2138747413041193446) from before compaction, so they don't have to guess from the summary. Armin Ronacher has a plugin that [compacts early](https://x.com/mitsuhiko/status/2138606701733695895), before the cache expires, with "mixed" results.
- **Using your subscription elsewhere.** [Peter Steinberger](https://x.com/steipete/status/2138725395637899264) says OpenAI lets you use your plan in any tool. Be careful not to break caching, or your usage drops fast.
- **Local coding on a small Mac.** A consultancy gets [70 to 80 tokens per second](https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac/) on an M4 with 24 GB, using Qwen 3.6, Splash and Pi ([HN](https://news.ycombinator.com/item?id=51132881), 264 points). Good enough for small tasks, not a replacement for a paid plan.
- **Gemini Flash costs twice as much from today.** An [HN post](https://news.ycombinator.com/item?id=51130664) says Gemini 3.6 and 3.8 Flash go to $1.50 per million tokens in and $7.50 out. Check your budget if you use them through the API.

## How Programmers Are Feeling

**No one knows what's coming** ([Bob Nystrom](https://journal.stuffwithstuff.com/2026/12/31/no-one-knows-whats-coming/), [HN](https://news.ycombinator.com/item?id=51138678), 160 points). "I spent thirty years learning how to tame computers" and "Now it seems you just have to ask." Nystrom compares it to months of pain after an accident, before doctors found the cause. The bad diagnosis was easier to live with than not knowing. It's the best thing I read today.

**Jobs are more than intelligence** ([Bryan Cantrill](https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/), [HN](https://news.ycombinator.com/item?id=51140369), 316 points). Cantrill goes back to Richard Scarry's 1968 children's book and checks six of its jobs. Only the dressmaker is mostly gone. People still use estate agents, for example, because they want someone they trust. Claims that everyone will be unemployable are "entirely deranged".

**"Today I have some hope about programming".** One person [quit ChatGPT after quitting Claude](https://news.ycombinator.com/item?id=51142125), opened their own code and started cleaning it up "with my human fingers". It felt really good.

**The optimists:** [LLMJunky](https://x.com/LLMJunky/status/2138791602646577205) compares the fear of AI to the fear of Y2K, when nothing much happened.

## Security

- **Datadog.** Someone used [leaked staff credentials](https://news.sulat.com/2027/01/01/datadog-partner-breach/) to reach the accounts of a small number of partners, including API keys, names and email addresses. If Datadog wrote to you, replace your keys today. If a partner runs Datadog for you, ask if they got the notice.
- **Plaud.** The maker of AI voice recorders says [recordings, transcripts and summaries](https://security.plaud.ai/notice) of some customers were accessed. It found the break-in on December 15. Emails are going out in stages, so not having one yet doesn't mean you're safe.
- **France's ID agency.** Online services for passports, ID cards and driving licenses are closed after a break-in. A hacker claims [120 million records](https://www.cyberattaque.org/cyberattaque-de-lants-120-millions-denregistrements-revendiques/) from the driving license system. That's rows in a database, not people, and the number isn't confirmed.
- **Virginia** declared a [45-day state of emergency](https://www.fox5dc.com/news/virginia-declares-state-of-emergency-escalating-cyberattacks) over cyberattacks, with up to $12 million and help from the National Guard. Bloomberg counts it as the [fifth US state](https://www.bloomberg.com/news/articles/2026-12-31/virginia-is-fifth-state-to-declare-emergency-after-cyberattacks) to do so.

## Models & Research

**OpenAI says Einstein's equations can't always predict the future** ([list of papers](https://github.com/openai/math/blob/main/history.md), [explainer](https://officechai.com/ai/openai-model-proposes-a-counterexample-to-roger-penroses-57-year-old-cosmic-censorship-conjecture/)). It's part of a batch of 55 AI-written papers. In 1969 Roger Penrose proposed that the points where gravity's equations break down are always hidden inside black holes. OpenAI claims a counterexample made only of gravitational waves. [John Preskill](https://x.com/preskill/status/2138807056434188412) says that, if it's correct, it seems to settle a 1997 bet that Preskill and Kip Thorne made with Stephen Hawking.

The same batch claims the Grand Riemann Hypothesis, a much broader version of the famous problem. Nobody independent has checked these papers yet. An earlier release had to be corrected, and three papers were withdrawn.

**The State of LLMs 2026** ([Sebastian Raschka](https://magazine.sebastianraschka.com/p/the-state-of-llms-2026)) is the year-in-review to read if you only read one. Raschka puts the best open-weight models three to six months behind the best closed ones. For late 2027, Raschka guesses that 30 to 50% of new open models will be "looped", meaning they run the same layers several times to think deeper. Grok 5 already works this way.

More:

- **A small looped model.** NVIDIA's [Dory2.0](https://x.com/omarsar0/status/2138653662260146354) has 4 billion parameters. NVIDIA says four passes instead of one lift its average score from 43.3 to 58.6.
- **Agents that merge what they learn.** [Looped-RSI](https://arxiv.org/abs/2612.47265) combines the lessons from many copies of an agent. Most systems keep only the best copy and throw the rest away.
- **Opus 5.6 is friendlier but tells you less.** [Artificial Analysis](https://x.com/ArtificialAnlys/status/2138783687521235232) measured answers of 345 words on average, down from 571.
- **AI is checking old science papers.** It's finding [a flood of possible errors](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions), and it's hard to tell mistakes from fraud ([HN](https://news.ycombinator.com/item?id=51139415), 184 points).

## Videos & Demos

- **xQc tests AI models now.** The streamer gave Grok 5 and Astra [the same prompt for a fireworks game](https://x.com/xQc_dailyy/status/2138822704052777089), then built games live with [Lauren (poteto)](https://x.com/poteto/status/2138823874665988118).
- **AI Engineer Rewind 2026:** [24 hours of the year's best talks](https://www.youtube.com/watch?v=86bbfbOkC_Y), including Mario Zechner on shipping code faster than you understand it.
- **Latent Space year in review:** [Gergely Orosz interviews swyx](https://www.youtube.com/watch?v=yqnEXp6Zsi0), then they look back at 134 episodes.
- **Brendan Gregg's two talks** on AI performance work, 46 and 23 minutes, are both in [the post](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html).
- **t3os explained:** Theo's [new video](https://x.com/theo/status/2138742976927142298) on "possibly the worst os ever made", built for agents.
- **Walk around Manhattan:** one Grok 5 session ran 29,000 agents to [rebuild the city in 3D](https://x.com/JasonBud/status/2138740997534212226).
- **Time only moves where you point your flashlight:** [a clever game](https://x.com/jankrom123/status/2138474705061310571) made with Astra, including its own engine in C++.
- **Optimus plays football:** Tesla's [Gen 3 robot](https://x.com/Tesla/status/2138675713834365309). Tesla says nobody is steering it.

## Other AI News

**China published its draft AI law** ([unofficial translation](https://charlesmok.substack.com/p/the-released-draft-of-the-artificial)). Comments are open [until January 29](https://x.com/kuhhbin/status/2138656793756606738). "Critical AI" would need safety testing before launch and after big upgrades. Developers who release open models for free "may be exempt" from liability when others misuse them, unless they acted on purpose or with gross negligence. What counts as critical isn't settled yet.

**California's AI labeling law starts today** ([Reclaim the Net](https://reclaimthenet.org/california-outlaws-ai-tools-without-image-tagging), [HN](https://news.ycombinator.com/item?id=51129875), 192 points). Sites can't knowingly offer image, video or audio models that don't put a hidden mark in their output. That could include Hugging Face and GitHub, and free models count too. The source campaigns against laws like this, so expect some slant.

**GNU asks its maintainers to hold off on AI code** ([GNU](https://www.gnu.org/philosophy/tentative-no-llm-code.html), [HN](https://news.ycombinator.com/item?id=51131794), 102 points). This is a pause while the Free Software Foundation studies the legal side, not a ban. Code that's already in can stay, with records of how it was made.

More:

- **OpenAI's losses.** It reportedly lost [$13.5 billion in one quarter](https://247wallst.com/investing/2026/12/30/openai-lost-more-money-in-3-months-than-anthropic-has-in-its-entire-history-and-it-still-wants-to-go-public/), counting stock pay, against Anthropic's $567 million. The OpenAI figure comes from a press report.
- **Teaching people to make hate for profit.** A Sri Lankan influencer charges £17 for a class on earning money from [racist AI videos](https://www.tamilguardian.com/content/sri-lankan-academy-continues-training-hundreds-spread-racist-ai-content-britain-despite) aimed at British Facebook users, The Times found ([HN](https://news.ycombinator.com/item?id=51130327), 508 points).
- **Copyright filters vs. old paintings.** [Patrick Collison](https://x.com/patrickc/status/2138675493624791205) couldn't get AI to edit photos from a museum where most of the art is out of copyright: "Fair use for me but not for thee!"
