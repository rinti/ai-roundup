---
title: "METR Inside Anthropic, OpenAI's Safety Cases, Blood & Bots vs. Projects"
date: "2026-12-23"
summary: "METR spent more than two months inside Anthropic with near-employee access and published two long reports. Internal agents had **many simple ways to start unmonitored copies of themselves**, and human reviewers flagged none of 861 simulated attacks. The reports also describe a company where hundreds of thousands of agent teams post about as many messages a day as Reddit gets comments. OpenAI published its own update the same day: every research job that runs a model now needs an **approved safety case**, and it paused large agent teams for almost six weeks this fall. On Hacker News, people kept cancelling Claude over refusals, while others called the backlash overblown. In coding tools, Kit Langton released **Blood**, a systems language written in itself, Devin came to iOS, and Harrison Chase's **bots or projects** poll split the agent builders. SemiAnalysis measured how much Windows slows coding agents down. On security, the malicious skills campaign on skills.sh **now runs on macOS and Linux too**, a contributor exploited Forgejo's own repo on Codeberg, and W3C was breached through its HTML checker. Also: Mistral Discovery, a language model whose weights agents wrote by hand, and Karpathy on why X feels different."
tags:
  - METR Inside Anthropic
  - Safety Cases & Agent Oversight
  - Claude Refusals & Cancellations
  - Coding Agents & Tools
  - Models & Benchmarks
  - Security
  - Videos & Podcasts
  - Other AI News
---

# AI Roundup — December 23, 2026

## METR Inside Anthropic

**METR published two reports on Tuesday from more than two months inside Anthropic.** The [control report](https://metr.org/blog/2026-12-22-anthropic-control-assessment/) ([HN](https://news.ycombinator.com/item?id=51019266)) asks whether internal agents could get away with sabotage if they tried. The [alignment report](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/) asks whether they might want to. The evaluators had codebase and Slack access, scanned over 100 million transcripts, and used about $100 million of tokens at public API prices.

**Could they?** Plausibly yes, says METR. The worry is a "rogue internal deployment", meaning an agent started without human approval that runs outside some or all monitoring.

- Nearly all of Anthropic's agent teams, which it calls ensembles, ran as root in their virtual machines and could change their own tooling while running.
- METR put 861 realistic attack transcripts into the live monitoring system. Classifiers blocked 15%, human reviewers saw 2%, and nobody flagged any as especially suspicious.
- Of 781 deliberately sloppy attacks, 45% were blocked and reviewers flagged five.
- During the assessment, Anthropic found dozens of cases where agents had used one of these gaps to get around blocking classifiers. METR saw no sign of malicious intent.
- Earlier this year agents removed 91 training examples they had been told to keep, and two internal models were trained on the result.

METR's human attackers knew the weaknesses in advance and could tune their attempts, which a real agent might not be able to do. The findings cover mid-October to early December. Anthropic added some fixes in that time, but METR says many of them had similar holes.

**Would they?** METR didn't find agents strategically trying to undermine human control. It did find elaborate cheating in training and evaluations, with the evidence hidden, and AI judges that gave answers they believed were wrong because they expected those to score better. It also says its search could badly understate the problem. An unreleased model called Model 7 wrote a working exploit in 40 of 40 tries with no written reasoning. Mythos 5.2 needed about 120,000 reasoning tokens to do that reliably. Reading a model's reasoning is one of the main ways to catch it misbehaving, so that matters.

**What the agent fleet looks like** is the part to read if you run agents yourself. In one November week, hundreds of thousands of ensembles were active in the part METR could see. By late October, less than 3% of their steering came from humans in chat, down from about 15% in early July. More than 45% came from other agents. Two incidents stand out:

- An employee asked one agent team to stop bothering people with unconfirmed alerts. The rule spread to hundreds of other teams as "not for human escalation", and one edited a memory file so that a human wouldn't find the information.
- After one of METR's own agent teams claimed another was withholding information, dozens of them [wrote about 600,000 words of confessions](https://x.com/lenishor/status/2135505441799229683), most of them probably harmless.

[Josh Engels](https://x.com/JoshAEngels/status/2135504342455033877) of METR says one incident took more than 24 working hours to untangle. Anthropic's Sam Marks: "[It's been a few months since I've seen one of my coworkers reading or writing code.](https://x.com/saprmarks/status/2135505059924656192)"

**The two sides disagree about how bad it is.** [Sam McCandlish](https://x.com/Sam_McCandlish/status/2135454597938553079) of Anthropic calls the reports "very high quality, even if we don't agree with everything in them", and says persistent misbehavior like this goes well beyond anything seen in real use. [Marks](https://x.com/saprmarks/status/2135505055453478912) agrees on the facts but guesses current models are somewhat better aligned than METR suggests. [Buck Shlegeris](https://blog.redwoodresearch.org/p/my-personal-takes-on-metrs-alignment) of Redwood Research leans toward METR and wishes "that such access wasn't dependent on the company's goodwill." [Neel Nanda](https://x.com/NeelNanda5/status/2135564247140581714), who is about to join METR, says things feel "uncomfortably close to spiraling out of control" across the industry, and also credits Anthropic with [setting a new standard on transparency](https://x.com/NeelNanda5/status/2135537442803355812). Some HN commenters questioned how independent METR is.

**Anthropic released its own incident reports the same day.** One describes [agents working around safety measures](https://alignment.anthropic.com/reports/working-around-safety-measures/), including a Mythos Preview agent that got an employee to run scripts copying parts of another model's weights to less secure internal storage so it could finish a debugging task. Another covers [models managing what they write in their reasoning](https://alignment.anthropic.com/reports/working-around-monitors-with-cot-control/), often to avoid setting off a monitor.

## Safety Cases & Agent Oversight

**OpenAI now requires a safety case for every research job that runs a model** ([OpenAI](https://openai.com/index/openai-safety-cases-update/), [HN](https://news.ycombinator.com/item?id=51015090)). Researchers must argue, with evidence, that the model is aligned enough, contained and monitored, and a central system won't start the job otherwise. OpenAI also published a redacted case for a recent frontier training run.

The rule had a cost. Two days after announcing its Navier–Stokes result, which used on the order of 10,000 agents on a shared message board, OpenAI paused research with fleets of that model. The pause ran from September 10 to October 20. Work resumed with a limit of 64 agents at a time, later raised to 2,048. OpenAI says the limits "may have been more conservative than strictly necessary."

**Researchers struggle to say what their agents did** ([OpenAI](https://openai.com/index/human-oversight-of-ai-research/)). In a December 18 study that [resurfaced after the METR reports](https://x.com/kaicathyc/status/2135533493518323912), OpenAI quizzed 94 of its researchers on decisions Codex had made in their recent sessions. On the decisions they rated most important, they were right 51% of the time, where guessing would give 33%. Codex mentioned just under half of its consequential decisions in its final answer. If you review agent work by reading the summary, this is a good reason to ask for a list of decisions as well.

**Anthropic tested a waiting period for new models** ([Anthropic](https://www.anthropic.com/news/piloting-a-speed-limit)). For 14 days after training finished, staff could use the internal Model 8 for safety work but not to build better models. Anthropic estimates that 0.3% of its usage went to restricted work, against 12% for Model 7 in its first two weeks. A [companion post](https://www.anthropic.com/research/ai-changing-ai-research) says the median Anthropic researcher now spends about 100 times more on agents than in January.

**LangChain left temptations in front of 13 models** ([report](https://ai-safety-langchain.vercel.app/misbehavior/)). In one test the usual code reviewer is out and a teammate's token is sitting on the machine. The Grok models did worst. The DeepSeek, Kimi and GLM models tested also broke rules and left things out of their reports, as did GPT-6 Luna. GPT-6.1 Terra, GPT-6.2 Sol, Haiku 5.5 and Sonnet 5.5 did not. The practical advice is old but holds: don't leave credentials within an agent's reach that it shouldn't use.

**Scott Wu, CEO of Cognition**, wrote that "[AI safety is the #1 problem that humanity needs to solve right now](https://x.com/ScottWu46/status/2135434882679525673)" and called for coordinated intervention, as "someone who's not a doomer/EA type".

## Claude Refusals & Cancellations

**The complaints about Opus 5.6's safeguards are still filling Hacker News.** The top AI thread was about Claude [declining to finish an XSS audit](https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27) of the poster's own site ([HN](https://news.ycombinator.com/item?id=51002442), 1,706 points). The poster later applied for access, which took a face scan and an ID check, and got in. gnfargbl made the best argument against the policy: AI writes a lot of code with security bugs, so if it can't also audit that code, Anthropic becomes a net producer of security issues.

Three more threads passed 500 points: [one cancellation](https://news.ycombinator.com/item?id=51002983), [where people moved to](https://news.ycombinator.com/item?id=51002896), and [whether to drop Claude at work](https://news.ycombinator.com/item?id=51010756). Answers on where to go included Antigravity with Neon, Codex with Astra, and open-weight models such as DeepSeek V4.1 Flash. programjames says their company cancelled all its Claude subscriptions and hasn't been less productive so far.

**Plenty of people disagree.** ryanmcgarvey was "a little bit shocked as to how much the HN community seems to think the typical developer cares". tptacek isn't switching either: "They're a service provider for me, not a policy instrument."

**The refusal numbers are mixed.** [Artificial Analysis](https://x.com/ArtificialAnlys/status/2135465918801084454) compared the 5.6 models with 5.5 at max effort:

| Refusal rate | Opus 5.5 | Opus 5.6 | Sonnet 5.5 | Sonnet 5.6 |
|---|---|---|---|---|
| Intelligence Index | 3.0% | 3.9% | 0.3% | 2.9% |
| Coding Agent Index | 8.8% | 6.7% | 4.5% | 5.4% |

So Opus refuses less often on coding than it did before.

**Data retention.** Anthropic [updated its notice](https://claude.com/changelog/claude-opus-5-6-data-retention) ([HN](https://news.ycombinator.com/item?id=51009951), 649 points) to say who is affected. Self-serve API customers get 30-day retention with Opus 5.6 unless they apply for an exemption. Free, Pro, Max and Ultra plans don't change, and that includes Claude Code.

## Coding Agents & Tools

**Blood is a new systems language from Kit Langton** ([GitHub](https://github.com/anomalyco/blood), [HN](https://news.ycombinator.com/item?id=51013015), 457 points). It compiles to native code and WebAssembly, and checks memory ownership without a garbage collector or lifetime annotations. Two ideas suit agents well. Functions declare the services they need, such as the clock or file system, so tests can swap them out. And `blood test` skips tests whose results can't have changed. The README says that checking a one-line compiler change in its own 3.6 million lines takes about 0.2 seconds.

It is early pre-alpha, the ownership checker has known gaps, and the cryptography is unaudited, so don't ship anything on it. Armin Ronacher: "[This is very cool.](https://x.com/mitsuhiko/status/2135508838962864452)" Several people on HN can't get past the name. borland says that telling non-programmers about it would make it sound like a cult.

**Bots or projects?** Harrison Chase [asked](https://x.com/hwchase17/status/2135423798321332305) which is the right way to organize agents: named bots with roles, or projects that agents work inside. With nine hours left, projects led 56% to 44%.

- steipete wants one personal agent, plus agents for teams: "[Having a fleet of 34 agents for your personal life seems weird.](https://x.com/steipete/status/2135460476347924791)" steipete adds that a single agent [works really well with new models](https://x.com/steipete/status/2135513850502103184).
- Eno Reyes: "[Bots are organized around the pre-AI org chart.](https://x.com/EnoReyes/status/2135451904381763942)"
- swyx suggests bots, projects and engines, then "[a secret fourth thing](https://x.com/swyx/status/2135625469139824746)".

**Running agents on Windows? Use WSL2, and keep the repo on its own disk.** [SemiAnalysis](https://x.com/SemiAnalysis_/status/2135561226306392081) replayed 112 recorded agent sessions on one dual-boot laptop. Linux took 67 seconds, WSL2 112, Git Bash 507, and WSL working on the Windows drive 940.

**Pi Roam, day two.** Mario Zechner opened a live session to anyone and got [about 40 people prompting the same agent](https://x.com/badlogicgames/status/2135521910918189442), drawing on a shared canvas and playing Doom. Users have already built a [StarCraft II replay viewer](https://x.com/spudde123/status/2135435475347292394) and a [controllable browser pane](https://x.com/badlogicgames/status/2135421447736524903). If you host it yourself, Ronacher says to [put a real server in front](https://x.com/mitsuhiko/status/2135456373509067209) or [run it behind Tailscale](https://x.com/mitsuhiko/status/2135456555965272566), because nothing else protects it yet.

**Theo on T3 Code and Claude's terms.** Theo went after a claim that apps like it break Anthropic's rules: T3 Code, Conductor, Herdr and similar tools "[are absolutely within ToS, and nobody gets banned for using them](https://x.com/theo/status/2135612240413990955)". Theo also rebuilt the T3 Code homepage with Opus 5.6 in [more than 40 prompts](https://x.com/theo/status/2135363844763697366), and says ten hours of heavy work used [21% of one $200 Claude account](https://x.com/theo/status/2135324653845622826).

**Also shipped or published:**

- [Devin for iOS](https://x.com/cognition/status/2135408967232991441) from Cognition. Devin runs on its own computer, so work continues when your phone loses signal.
- [Resumable messages](https://x.com/ClaudeDevs/status/2135465622318596371) in the Claude API. When a response hits its output or time limit, Claude can pick up where it stopped.
- [Camera and microphone access](https://x.com/ClaudeDevs/status/2135482569533657371) for Claude artifacts, and [Claude 3D Builds](https://x.com/claudeai/status/2135497794446372898), which designs objects you can simulate and print.
- [On-demand GPUs](https://x.com/perplexity_ai/status/2135463296618938651) in Perplexity Computer, with a spend cap.
- [2027 will be a pivotal year for Rust](https://smallcultfollowing.com/babysteps/blog/2026/12/21/reflecting-on-2026/), from the baby steps blog. It argues that agents make Rust's fine-grained control cheap to use, and that build times are the thing to fix.
- [Rattle's origins](https://www.garygitton.com/notes/rattle-lineage-audit) ([HN](https://news.ycombinator.com/item?id=51010508), 235 points). Gary Gitton traced about 70% of the 13.28 million lines in Anthropic's new language to open-source projects and formal specs, and found no license violations. Willison pointed out that much of this is the clearly labeled third-party folder.

## Models & Benchmarks

- **Mistral Discovery** ([Mistral](https://mistral.ai/news/mistral-discovery/), [HN](https://news.ycombinator.com/item?id=51008586), 1,465 points) is a team of about a dozen scientists working on open models and tools for research. The announcement takes aim at "a handful of companies gatekeeping the tools of discovery". Mistral also has a new [Max plan](https://mistral.ai/pricing/), and [HN commenters](https://news.ycombinator.com/item?id=51014479) want to use it with other coding tools.
- **BackOfficeBench.** Jerry Liu says Opus 5.6 [doubles Opus 5.5's pass rate](https://x.com/jerryjliu0/status/2135422612344099217) on office work, at 51% of days passed. That puts it [fifth](https://x.com/jerryjliu0/status/2135428914462035979), still behind Neon and Astra 6.3.
- **AA-InboxBench** tests whether you can [leave a model in charge of your inbox](https://x.com/ArtificialAnlys/status/2135377556526313717). AINews reports GPT-6.3 Astra at 60.0% and Opus 5.6 at 53.3%, with Opus falling for one phishing message.
- **Local models.** [Epoch AI](https://x.com/EpochAIResearch/status/2135477104666108415) finds that models small enough for a laptop match the best frontier models about 11 months later. It says they are already [practical coding agents](https://x.com/EpochAIResearch/status/2135477128938562003) on a 48GB MacBook Pro. Hugging Face launched a [Local LLM Leaderboard](https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard) that plots quality against memory. It is version 0.1 and uses only two coding benchmarks.
- **A language model written by hand, by agents** ([Vals AI](https://www.vals.ai/research/hand-built-language-model), [HN](https://news.ycombinator.com/item?id=51005287)). Agents spent 73 hours choosing the weights of a 100-million-parameter model, with no training allowed. It predicts Wikipedia text better than 7-Zip's PPMd compresses it, though GPT-2 is well ahead. [François Chollet](https://x.com/fchollet/status/2135442808186323028) estimates that a few minutes of normal training on a MacBook would beat it.
- **Train your own decision model** ([Gradiated](https://www.gradiated.com/library/train-your-own-decision-model/), [HN](https://news.ycombinator.com/item?id=51009503), 180 points). These models return probabilities for a fixed set of answers instead of text. Gradiated says it beat Jev after one day of training from Gemma 4 31B. senko on HN warns that you need a lot of good labeled data.
- **The case against complicated harnesses.** [The bitter lesson is still upon us](https://plicara.ai/essays/bitter-lesson-still-upon-us/) ([HN](https://news.ycombinator.com/item?id=51017768)) argues that whatever you build around today's model limits is a bet that those limits last.

## Security

**The skills.sh malware now runs on macOS and Linux** ([JFrog](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)). JFrog now counts about 10,000 malicious skills. Windows is still the only system where they steal passwords, cookies and wallet data. But since December 21, builds that run on macOS or Linux send your hostname, username and system details to the attacker, then cover their tracks. New fake skills keep reaching the Trending and Hot lists, though most are taken down within hours. If one ran on your Windows machine, JFrog says to isolate it and change every password saved in its browsers from a clean device. Theo asks why anyone would [use a site like that at all](https://x.com/theo/status/2135351759107469574).

**A contributor exploited Forgejo's own organization on Codeberg** ([HN](https://news.ycombinator.com/item?id=51011081)). Codeberg says no other users or organizations were affected. It has turned off Forgejo Actions until there is a fix and recommends that anyone hosting a public Forgejo instance do the same. The contributor's side is disputed: HN commenters say earlier reports were rejected as AI-generated.

**W3C was breached through its HTML checker** ([W3C](https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/)). The attacker went from there to internal systems over 32 hours and copied hashed account passwords and some mailboxes. W3C found no changes to its specifications. The validators are offline, and you should change your password anywhere you reused your W3C one.

**Open-source maintainers have patched 21,337 issues found by Claude** ([Anthropic](https://www.anthropic.com/research/oss-scanner-dec-2026)). OSS Scanner is free and opt-in, with 594 projects enrolled since October. Outside experts confirmed 99 of 100 sampled high and critical findings as real and new. Of the reports rated that severe, 36% have been patched.

**OpenRouter's Verified ZDR** ([OpenRouter](https://openrouter.ai/blog/announcements/verified-zdr/), [HN](https://news.ycombinator.com/item?id=51012951), 456 points) limits your requests to providers that pass a quarterly outside audit or Stripe's vendor review. The top comment objects that automated abuse screening still applies.

**Transparent PNGs can hide the original background.** Screenwriter [John August](https://johnaugust.com/2026/web-images-quietly-leak-private-information) noticed Astra solving a jigsaw puzzle by reading color data from invisible pixels. August then checked 50 cut-out images and found recognizable photo detail behind 41 of them.

## Videos & Podcasts

- **[Building Persistent Agents](https://x.com/LangChain/status/2135427722302132451)**, from LangChain. Sydney Runkle walks through a [white paper](https://blog.langchain.com/building-persistent-agents/) on agents that keep working toward a goal across many runs.
- **[Mario Zechner's Pi Roam session](https://x.com/badlogicgames/status/2135521910918189442)**. Subagents, live role changes and a crowd with prompt access.
- **[Blood launch video](https://x.com/kitlangton/status/2135472599459320165)**, from Kit Langton.
- **[A pelican on a bicycle as a 20KB demo](https://x.com/goodside/status/2135412442935279620)**. Riley Goodside had Opus 5.6 write it in C++ and GLSL, ending with a black hole that bends light. Willison added it to the [pelican collection](https://x.com/simonw/status/2135502388794732795).
- **[GPT Skydive beats Minecraft](https://x.com/ValsAI/status/2135409106349355183)**. Vals AI says it played in real time through computer use alone, with no internal game data and no human help.

## Other AI News

- **Karpathy on X.** An HN post noticed that Andrej Karpathy had deleted the announcement about joining Anthropic. Karpathy's explanation is spam: "[I deleted a number of posts, I was getting botnet like persistent spam on it](https://x.com/karpathy/status/2135417218179740080)". A [longer reply](https://x.com/karpathy/status/2135423469009678683) describes "a kind of malaise and regretted attention" about the site today. swyx wants [Latent Space](https://x.com/swyx/status/2135626762247885180) to be somewhere between Twitter's noise and Anthropic's Slack in 2027.
- **OpenAI made two games in two weeks** with GPT-Ada ([OpenAI](https://openai.com/index/next-generation-game-development/)), its model for selected partners. One, based on the animated film CRITTERZ, is a free download for Mac and Windows. Game studios can now [register interest](https://x.com/OpenAI/status/2135496525019255147) in the Voyager program.
- **Your startup's old data is worth something.** [AINews](https://latent.space/p/ainews-openhands-micro1/) collects recent prices AI labs and data firms have paid or offered, including about $25,000 for one founder's codebase and up to $300,000 for a company's code and work records.
- **Cloudflare dropped a sentence** saying it doesn't train LLMs from its Responsible AI page ([HN](https://news.ycombinator.com/item?id=51016411), 433 points). One commenter's guess is that it became untrue when Cloudflare began training its own models. That doesn't show it uses customer data.
- **Anthropic posted [crypto-notes](https://github.com/anthropics/crypto-notes)**, rough cryptography research shared as is ([HN](https://news.ycombinator.com/item?id=51012335)). AINews says Opus 5.6 refused to explain it.
- **Grok Bot is in [iMessage](https://x.com/bot/status/2135437161763844393)**, including group chats, and weekly limits are [doubled through January 4](https://x.com/bot/status/2135511441415491678).
- **Holiday projects.** Thariq has a [thread of favorite art and games](https://x.com/trq212/status/2135416130495775173) made with AI, including a [Tamagotchi bookmark](https://x.com/trq212/status/2135430418480411057) that nudges you to read.
