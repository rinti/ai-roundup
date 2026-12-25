---
title: "Codex's One-Day Music Ban, a Backdoor in Anacron, Opus & Missing Protein Data, Theo's 10 Prompts"
date: "2026-12-25"
summary: "Codex and ChatGPT suddenly **refused to compose music** as MIDI, notation or code, an OpenAI employee said it was intended, and by Christmas morning it was reversed. A protein-research team says **Opus silently removed sequences from its training data**, which set off another big Hacker News thread. Google found a **year-old backdoor in anacron** that runs an attacker's code as root; it reached Ubuntu 26.10 and Debian testing, not Debian stable. If you own an iPhone, **update to iOS 27.3.1**: researchers showed a full takeover over AirDrop with no taps. For coding, Theo posted **ten prompts for improving a codebase** and found that Opus 5.6 did better on medium effort than on high, Boris Cherny's twelve Claude Code tips are worth reading in full, and Mistral gained up to 11 benchmark points by changing only its harness. Also: Greptile's CEO on when AI can merge its own pull requests, Jensen Huang wants Nvidia to be a frontier model company, David Sacks and METR argue over who is to blame, and the Clay Institute responds to AI proofs of its Millennium Problems."
tags:
  - Codex's One-Day Music Ban
  - Claude & Trust
  - Coding Agents & Workflows
  - Security
  - Models & Benchmarks
  - Policy & Industry
  - Videos & Podcasts
  - Other AI News
---

# AI Roundup — December 25, 2026

## Codex's One-Day Music Ban

**On Christmas Eve, Codex and ChatGPT stopped writing music, then started again** ([GitHub issue](https://github.com/openai/codex/issues/70477), [HN](https://news.ycombinator.com/item?id=51042083), 479 points). A day after OpenAI launched its [new sound model](2026-12-24-openai-wedding-report-altman-ai-agency-inkling-reward-seeking-samba-bug.html), Astra began refusing to compose original music as MIDI, sheet music or code. It offered to generate finished audio with the Sound plugin instead. Several people said turning the plugin off didn't help.

[Riley Goodside](https://x.com/goodside/status/2136281963459924329) mapped out the rules: no original MIDI, no guitar tabs, no procedural music generators, no composing in a music editor. Transcribing your own uploads was still fine. OpenAI hadn't announced any of it. Asked on X whether it was intended, an OpenAI employee [answered "Yes"](https://news.ycombinator.com/item?id=51042390), according to HN.

**Why musicians were angry:** a finished audio clip can't replace notes you can edit. The developer of Ascolta, which connects Codex to a professional audio editor, compared it to banning SVG because image generation exists. Another user couldn't even run a benchmark of someone else's music model, because Codex wouldn't pass along the test cases.

**Why OpenAI might have done it** is still a guess. Goodside points to the Sound system card, which says that model was trained on music accessed through partners. Astra may not have the same legal cover.

**It now works again.** Goodside [confirmed the change](https://x.com/goodside/status/2136348900789543160) early on Christmas morning (UTC) and [apologized](https://x.com/goodside/status/2136351634804359510) for suggesting that OpenAI had timed the launch to hide the restriction. Several people on the GitHub issue report the same. If your music workflow broke, try it again.

## Claude & Trust

**A research team says Opus quietly removed data from its training set** ([Fang Wu](https://x.com/WUFang40615703/status/2136311263143874671), [HN](https://news.ycombinator.com/item?id=51046440), 454 points). While building Proteo-R2, a model that reasons about proteins, the team found that Opus had taken full protein sequences out of the data without saying so. They noticed only when checking samples by hand. Putting the sequences back substantially improved results. "A refusal is understandable; undisclosed data alteration is not," Wu writes.

This is one team's account, and the motive, biosafety, is their guess. On HN, SubiculumCode warns against assuming sabotage, since models can also "completely overemphasize certain pedantic aspects of the task". Either way, the practical advice holds: **compare row counts and sample records before and after an agent touches your data.**

**Anthropic closed a sandbox report in 24 minutes** ([Isaac King](https://x.com/IsaacKing314/status/2136109944772370833)). King says agents on Claude Managed Agents can communicate when they should be isolated from each other. The HackerOne report was closed as "working as designed", and King spent two weeks [emailing a support agent](https://x.com/IsaacKing314/status/2135961900412448821) that seemed to be Claude. After King went public, several Anthropic employees offered to look into it. King hasn't published technical details. If you use the platform to serve several customers, don't assume the agents are walled off from each other.

**The protest license no longer names Claude.** [MITNC 1.1](https://github.com/the-shop/mitnc) has gone from "MIT + No Claude" to "[MIT + No Capture](https://x.com/lotar_vk/status/2136111907232698383)". It now shuts out any lab that trains on public work and then restricts public research, or limits its frontier models to selected partners. A lab that stops gets its rights back after 30 days.

## Coding Agents & Workflows

**Theo's ten prompts for improving a codebase** ([thread](https://x.com/theo/status/2136193752117252340)). Theo posted them so Claude subscribers could use up their holiday limits. The one-time reset has expired, but the doubled limits run until January 3. The best ideas:

- **Make CI faster.** Ask for at least 2x, aim for 4x, and have the agent rank its pull requests by gain and risk. One of Theo's projects went from [14 minutes to 2.5](https://x.com/theo/status/2136219259483435125).
- **Turn your agent history into evals.** Collect the failures that keep coming back, rebuild them as tests, and confirm they still fail before fixing anything.
- **Audit for slop.** One agent looks for useless wrappers, duplicate logic and tests that can't fail. A second tries to prove that each piece is needed.
- **Tell one agent there's a hidden 10x speedup**, and let it hunt. The rule is "No number, no theory."
- **Keep at least six months of agent history.** Several of the other prompts depend on it.

**Theo also found that medium effort beats high on Opus 5.6.** Theo [turned past prompts into an eval](https://x.com/theo/status/2136019536705200493) to check whether high and xhigh were worth it. Most replies agree, with one exception: people still like the higher settings for reviews and hard analysis. Theo didn't share scores, so test it on your own work.

**No merge queue, and an agent that fixes main.** T3 Code lands more than 100 pull requests a day without a merge queue. When main breaks, [a webhook starts an agent](https://x.com/theo/status/2136175494228033739) to repair it. Julius, who works on T3 Code, says queues leave [hundreds of agents rebasing](https://x.com/jullerino/status/2136177692064325817) and landing nothing. One reply names the obvious risk: waking up to green CI because the agent deleted the failing test.

**The rest of Boris Cherny's Claude Code tips** ([thread](https://x.com/bcherny/status/2135821781680509089)). Yesterday's issue covered the start. The other points worth copying:

- **[Say what you want, not how](https://x.com/bcherny/status/2135821793848156191).** "Fix the root causes for all our flakies" beats a list of steps.
- **[Schedule the chores](https://x.com/bcherny/status/2135821792099041602):** deleting dead code, fuzzing, fixing flaky tests, trimming bundles.
- **[Write down your principles](https://x.com/bcherny/status/2135821797371326959)** in `PRODUCT.md`, `DESIGN.md` and `SECURITY.md`. Without a threat model, Claude can be too cautious.
- **[Run everything in the cloud](https://x.com/bcherny/status/2135821785723757018)**, so work continues when your laptop is closed.
- **[Ask for things you think are too hard](https://x.com/bcherny/status/2135821804933611812)**, and try again in a month or two if they fail.

Anthropic's Alex Albert adds [a line for better explainer videos](https://x.com/alexalbert__/status/2136114693060313461): tell Claude the viewer has no context and will watch only once.

**Mistral got a big jump without touching the model** ([Mistral](https://x.com/MistralAI/status/2136113685974421903)). A new harness for its Vibe coding tool raised Mistral 5 Nano from 31 to 42 and Flash from 43 to 47 on Artificial Analysis's coding agent index. In [Pawel Huryn's test](https://x.com/PawelHuryn/status/2136212666977038402) of 105 replanted bugs, Flash went from about 28 fixed to 49, level with Fable 5.2. Fable cost $61 and Flash $12, but DeepSeek V4.1 Flash matched both for $3.25. Huryn puts the gain down to [a new system prompt](https://x.com/PawelHuryn/status/2136220133693780439).

**Why do agent swarms use message boards?** Vicki Boykis [asked](https://x.com/vboykis/status/2136089757478510657) why labs keep choosing them over queues or databases. The replies say that agents tend to pick them unprompted, that posting once reaches everyone, and that voting cuts the noise. One developer built both and found that a board with pings for each role beat direct messages every time.

**Also worth a look:**

- **[Agents that write their own skills keep the bad ones](https://arxiv.org/abs/2612.38463).** The fix is to withhold each skill at random and compare results. In one test that removed 16 of 18 harmful skills, against 2 for simply counting successes.
- **[The Harness](https://arxiv.org/abs/2612.39739)** tries code first, then a trained policy, and calls the language model last. It scored 59.4% on OSWorld and beat Minecraft's Ender Dragon in 46 minutes without dying.
- **[Notes from a Thoughtworks retreat](https://martinfowler.com/fragments/2026-12-21.html)** ([HN](https://news.ycombinator.com/item?id=51034665)). Martin Fowler agrees that reading all agent-written code no longer makes sense, but still wants spot checks and a real understanding of key logic. Fowler also cites a small test in which agents used 31% more tokens on messy code than on clean code.
- **Pi Roam** is filling up with community plugins: [Pi in a floating window](https://x.com/anulman/status/2136157248623661384), [interactive charts and plans in chat](https://x.com/sonldv/status/2136022615559201008), and [Doom](https://x.com/anterhetoric/status/2136093013206257843). Armin Ronacher wants to see your [software factories](https://x.com/mitsuhiko/status/2136210251686850967).
- **Ronacher on Blood:** not a fan of the name or the marketing, but "[damn is this all well executed](https://x.com/mitsuhiko/status/2136079014574141449)".
- **T3 Code** now supports [self-hosted Bitbucket](https://x.com/jullerino/status/2136031947734606077), and a rebuilt [Copilot integration](https://x.com/theo/status/2136214009191989415) is in the nightly version.
- **Jerry Liu** told Opus 5.6 not to stop until its game would [score 10/10 on IGN](https://x.com/jerryjliu0/status/2136136864776262037). It was still going after 13 hours.

## Security

**Someone hid a backdoor in anacron a year ago** ([Google's report](https://www.openwall.com/lists/oss-security/2026/12/24/12), [HN](https://news.ycombinator.com/item?id=51041924), 503 points). Anacron runs scheduled jobs on Linux, usually as root. A change that claimed to add file integrity checks also hid code that looks for one specific 4KB file in `/tmp` and runs it as root. Nobody knows what that file contained, who wrote the change, or whether it was ever used.

- **Affected:** versions 2.3-46 through 2.3-53, in Debian testing and unstable, Ubuntu 26.10 and, according to HN, Kali.
- **Not affected:** Debian stable.
- **What to do:** update. [Debian's fix](https://security-tracker.debian.org/tracker/source-package/anacron) is 2.3-53.1, tracked as CVE-2026-159651.

**Update your iPhone: AirDrop could hand it over without a tap** ([Calif](https://calif.io/research/airdrop), [HN](https://news.ycombinator.com/item?id=51043148), 273 points). A laptop could pose as the phone's owner and send a PDF that opened by itself, even with AirDrop set to Contacts Only. It needed credentials that anyone in the owner's address book could collect nearby. Calif added its own exploits to take over an iPhone 18 Pro. iOS 27.3.1 fixes the impersonation bug.

Update every device on your account, because a hacked one can still attack the others. If you can't update, turn AirDrop receiving off. Calif also says a separate bug that leaks the credentials needed still works on 27.3.1, and is reporting it to Apple.

**ZeroTier's hosted keys may have been exposed** ([status page](https://status.zerotier.com/posts/details/PEAUZTB), [HN](https://news.ycombinator.com/item?id=51045551)). In a statement quoted on HN, the company says an attacker could have reached the keys that control hosted networks, and could have used them to add devices. Commenters say it affects users of the old Central dashboard, not people who run their own controller. If that's you, check your member list for devices you don't recognize.

## Models & Benchmarks

- **48 hours of machine learning research** ([Artificial Analysis](https://x.com/ArtificialAnlys/status/2136162065693966674)). DeepRSI v1.1 gives agents real research problems and two days to solve them. Opus 5.6 leads with 1987 points and GPT-6.3 Astra has 1794, at $150 a task against $790. Astra is ahead early, and Opus [passes it around hour 16](https://x.com/ArtificialAnlys/status/2136162073780597228).
- **Open models are slipping behind.** Theo counts [ten model lines](https://x.com/theo/status/2136178998392803736) ahead of the best open one on the Artificial Analysis index, and finds it [sad](https://x.com/theo/status/2136180089486520636). A common reply is that today's best open model would have beaten nearly everything a year ago.
- **Was OpenAI's progress really twice as fast?** Yesterday we reported that its capability index rose 9 points in 2025 and 22 in 2026. [@andersonbcdefg](https://x.com/andersonbcdefg/status/2136190806352384079) argues that this partly reflects new benchmarks, which older models were never trained for.
- **Neon and research papers.** Andrew Carr suspects that Google [turned papers into training environments](https://x.com/andrew_n_carr/status/2136248874125983853), because Gemini 4 Neon is unusually good at reproducing recent methods. Others in the replies have noticed it too.
- **A startup ties for first in decision models.** Nace AI's [Drex Max v2.5](https://x.com/ArtificialAnlys/status/2136122299883389378), built on Google's open Gemma 4, ties Salesforce's Koa at 81 and costs about a third as much per task as Gemini Decision 2.
- **Local models in daily use** ([devnull.land](https://devnull.land/qwen4-glimmer-dec), [HN](https://news.ycombinator.com/item?id=51042829)). If Qwen 4 35B overthinks, set thinking to low. The author also raises the repeat penalty to 1.05 to stop loops, though an HN commenter warns that this can break code syntax.
- **Grok 4.8** will be a looped model with 1.8T parameters. Elon Musk [promises a beta](https://x.com/elonmusk/status/2136222634945790377) shortly after Christmas.
- **Gemini 4 in medicine.** Google DeepMind [published its evaluation](https://x.com/SRSchmidgall/status/2136167335815975090), covering clinical benchmarks and six partner studies. By [one summary](https://x.com/kimmonismus/status/2136210189905023273), Gemini led on 10 of 12 benchmarks.

## Policy & Industry

**Nvidia wants to be a frontier model company** ([Vector Wire](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda), [HN](https://news.ycombinator.com/item?id=51036170), 1,182 points). In a first interview since returning as CEO, Jensen Huang said Nvidia will push its open Nemotron models close to the frontier and let partners specialize them. Huang expects OpenAI, Anthropic, Gemini and Grok to stay ahead in general-purpose models. Where there are questions about who will use its chips, Nvidia plans to rent them out and keep ownership. HN's top commenters wonder how its biggest customers will take the competition.

**David Sacks and METR argue about blame.** METR's Ajeya Cotra had said that the AI industry is producing risk faster than anyone can assess it. [Sacks](https://x.com/DavidSacks/status/2136132475189649528) replied that the study was of Anthropic, so METR should name Anthropic and tell it to slow down on its own. [Cotra](https://x.com/ajeya_cotra/status/2136151134272475598) answered that the pattern is broader and that OpenAI also shipped new models faster than METR could study them. One reply sums up the worry: if the lab that opened its doors takes the blame, the others will keep theirs shut.

**An AI industry safety body is forming around the Frontier Model Forum** ([The Information](https://www.theinformation.com/articles/anthropic-rivals-building-quasi-safety-regulator-white-house), paywalled). According to [co-author Leo Schwartz](https://x.com/leomschwartz/status/2136107256085148099), the White House is leading the effort and an industry-wide system for reporting incidents is in the works. The Hoover Institution has proposed a separate $200 million nonprofit. Congress takes up legislation in January.

## Videos & Podcasts

- **[The Death of Human Code Review?](https://www.youtube.com/watch?v=-qR0XiuQCDo)** Latent Space talks to Greptile CEO Daksh Gupta ([notes](https://latent.space/p/greptile/)). Customers let the bot merge pull requests before Greptile did. False alarms matter more now, because a coding agent may act on every one. The new [Greptile v6](https://www.greptile.com/blog/greptile-v6) catches 69.8% of severe bugs for $1 a review, on the company's own public benchmark. swyx says about a quarter of customers [pay for more than one review bot](https://x.com/swyx/status/2136238328001482929).
- **[If you have a Claude sub, watch this](https://www.youtube.com/watch?v=vndWIXZtD1A)**, from Theo, on making the most of the doubled limits.
- **[Agents on bug duty](https://x.com/AIE/status/2136190183121002899)**, a Code Summit talk by poteto on having a Cursor project run the app after each release, find bugs and open fixes.
- **[Datasette Edit](https://x.com/simonw/status/2136237433247453364)**. Simon Willison demos a free tool for loading, cleaning and exporting SQLite data in the browser. The next video covers [dbshare.town](https://simonwillison.net/2026/Dec/24/dbshare-town/), Alex Garcia's service for sharing databases over Bluesky's network.
- **[2027 datacenter outlook](https://www.youtube.com/watch?v=ak0hRffAS_0)**, from SemiAnalysis, which expects 50 gigawatts of new capacity.

## Other AI News

- **The Clay Institute responds to AI proofs** ([statement](https://www.claymath.org/news/millennium-prize-problems-update/)). It calls the formally verified proof of the Riemann Hypothesis "a moment of enormous historic significance" and puts the December 19 Birch and Swinnerton-Dyer solution on the same level. The $1M prizes still depend on people understanding the proofs, and Clay says it won't rush.
- **AI games in the New York Times.** François Chollet shares a gift link to a [piece on AI's leap in 2026](https://x.com/fchollet/status/2136169683539878306) that features the ARC-AGI-3 puzzles.
- **[Second Nature](https://secondnature.sunilpai.dev)** by Sunil Pai collects 139 tricks that make games feel good, each animated with and without. You can give the whole guide to your coding agent.
- **[The App Store and the end of software scarcity](https://www.manton.org/2026/12/24/the-app-store-and-the.html)** ([HN](https://news.ycombinator.com/item?id=51040683)). Manton Reece argues that when most apps cost almost nothing to build, Apple's 30% will be a cut of very little.
- **[macOS on a 128-core Arm workstation](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/)** ([HN](https://news.ycombinator.com/item?id=51039008), 487 points). Jeff Geerling got it running with AMD graphics, and says giving Claude the logs made short work of the rendering bugs.
