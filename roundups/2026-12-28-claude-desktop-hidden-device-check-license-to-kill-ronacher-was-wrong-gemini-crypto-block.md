---
title: "Claude Desktop's Hidden Device Check, a License to Kill, Ronacher Was Wrong & Gemini Blocks Code-Breaking"
date: "2026-12-28"
summary: "A banned customer took Claude Desktop apart and found **Umber Finch**, an encrypted module that Anthropic could switch on remotely to inspect your PC. Anthropic says it was a test to catch account resellers, that it didn't read chats, and that it's now off. In the same 24 hours, an Anthropic engineer's deleted post saying Claude \"should be allowed to kill in some circumstances\" went mainstream, and colleagues pushed back. **Armin Ronacher** admits to being very wrong about AI this year and asks friends who opted out to come back. Google is following Anthropic and OpenAI in **blocking code-breaking work** in Gemini. Also: why you should still hire engineers, how to switch off Claude Code's telemetry, the same model costing 1.4 times more in a different harness, OpenAI's claimed proof of the full Birch and Swinnerton-Dyer conjecture, hospitals and game sites hit by off-the-shelf AI hacking tools, and neural networks running inside Super Mario Bros."
tags:
  - Claude Desktop's Hidden Device Check
  - Anthropic's Other Bad Weekend
  - Where Programming Goes Next
  - Locked-Down Models
  - Coding Agents & Harnesses
  - Models & Research
  - Security
  - Videos & Demos
  - Other AI News
---

# AI Roundup — December 28, 2026

## Claude Desktop's Hidden Device Check

**Anthropic shipped an encrypted module in Claude Desktop that could inspect your computer** ([HN](https://news.ycombinator.com/item?id=51080837), 1,103 points). It's called Umber Finch. The file sits on your machine locked, and about 30 seconds after you sign in, Anthropic's server can send the key that runs it. The report it sends back is encrypted too, so you can't see what was said about you.

**What it can look at**, according to the [teardown](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md) of the Windows version:

- **Your machine:** hardware, firmware, unique Windows and security-chip IDs, and your username.
- **Its state:** antivirus, disk encryption, whether Windows is activated, open network ports and proxy settings.
- **You:** how long you've been idle, and how many keys and clicks the Claude window got in five seconds. It counts them without recording which keys.
- **Anyone looking back:** debuggers, virtual machines and tools used to inspect apps.

**What Anthropic says.** Addy Osmani [confirmed it](https://x.com/addyosmani/status/2137276318526148657): "This was a test on some Claude Desktop accounts to help us catch account farms and people who resell access to Claude, which is against our policy." It didn't read chats and has been turned off. More details will come "if we decide to make this part of our abuse prevention". That "if" [annoyed people too](https://x.com/kaepora/status/2137400333500301398).

**Is it spyware?** Hacker News is split:

- **Not normal for work software.** tekacs points out that it arrived in an automatic update, on computers that companies have to answer for in audits.
- **Fairly standard.** Eridrus, no fan of Anthropic, calls it "kind of standard anti-cheat/fraud/abuse stuff". varenc wouldn't call it a trojan, just "sketchy device fingerprinting and telemetry without user consent".

**Read the findings with care:**

- The author has a grudge. Their account was banned, and they make a [plugin loader for Claude Desktop](https://github.com/LiteLoaderCC/LiteloaderCC) whose main plugin deals with these very checks.
- The well-known numbers, 153 queries and a 136-field report, come from running the module offline in a test program. The write-up says so itself: they show what it can ask, not what it sent from real users. Only one of the file's four locked parts was opened.
- It only ran for people signed in with a Claude account, with a remote switch on. Organizations with compliance settings were excluded. There was no off switch for individuals.

**What you can do.** The module isn't in Claude Code, but the same write-up is useful there. Setting `DISABLE_TELEMETRY` stops usage events. `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` stops more, including auto-updates. Pointing Claude Code at your own gateway doesn't stop telemetry on its own, and neither setting removes the device ID and working folder sent with each model request.

## Anthropic's Other Bad Weekend

**"Claude should be allowed to kill in some circumstances."** That's from a now-deleted post by Anthropic engineer Michael Graczyk ([Kotaku](https://kotaku.com/anthropic-employee-says-that-claude-should-be-allowed-to-kill-in-some-circumstances-2001013934), [HN](https://news.ycombinator.com/item?id=51079241)), who also set off yesterday's open-model row. The full sentence compares it to arming the military and police, and adds that it should be "democratic to some extent, like how we require congressional declarations of war".

It was a reply to a serious question. Mathematician Daniel Litt had noticed that Claude's constitution forbids killing "a large fraction of humanity", and worried that this implies smaller exceptions. Another post says "[the elite who are in control do not need to be human](https://x.com/mgrczyk/status/2136614860826067238)".

- **Colleagues disagree in public.** Sar Haribhakti: "[Humans should remain in control](https://x.com/sarthakgh/status/2137296491249304020)", adding that this is the company's view and that they wouldn't work there otherwise. Sholto Douglas [agreed](https://x.com/_sholtodouglas/status/2137305067136946647).
- **One person isn't the company.** [@woke8yearold](https://x.com/woke8yearold/status/2137164078829166747) finds it strange that a random AI lab employee's post is treated as policy when nobody would do that with Google.
- **The better question.** Clare Birch asks [which humans, and how](https://x.com/clarejtbirch/status/2137343815715594550). A few people running everyone else's lives through obedient AI would technically count as "human control".

Several Hacker News threads on this were flagged off the front page. One poster accused Anthropic of doing it, [without evidence](https://news.ycombinator.com/item?id=51080871), and other users replied that they had flagged them themselves.

**The essay of the day is about being locked out.** [Josh Strange](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ([HN](https://news.ycombinator.com/item?id=51074546), 1,390 points) says the big labs used open knowledge to build their models and are now "pulling up the ladder" by blocking work that could compete with them. Strange sees open models as the only way out. The most practical reply is from skybrian: aim for independence, not equality. Make your AI provider a dropdown, and actually switch now and then.

## Where Programming Goes Next

**Armin Ronacher was wrong, and wants old friends back** ([Endings and Beginnings](https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings/)). In January, the Flask creator thought models had peaked. Now:

- **People aren't the bottleneck anymore.** Slow tools are. Checking a change takes minutes when it should take milliseconds.
- **Languages are leaving humans behind.** New ones ship with compiler output and docs written for agents. Some projects are already "impenetrable to people who do not use those tools".
- **Making things no longer impresses.** Ronacher built operating systems, languages and games this year, and says the work that mattered was Pi and Roam, because those had users.

The point of the post is a request. Many experienced open-source people have opted out on principle, and Ronacher thinks their voices are "exactly the voices that are missing the most". Lobsters moderators [deleted the discussion](https://x.com/mitsuhiko/status/2137231904504156254). Mario Zechner, a colleague on Pi, [isn't optimistic](https://x.com/badlogicgames/status/2137155144525500912) but is glad that optimists like Ronacher exist.

**Why you should still hire engineers** ([Sean Goedecke](https://www.seangoedecke.com/managers-heres-why-you-should-still-hire-human-engineers/), [HN](https://news.ycombinator.com/item?id=51073219)). This one is written for managers. Models do much better work when an expert steers them, nobody knows if they can keep software healthy for years, and the AI labs themselves are still hiring engineers. A quick test: ask a strong model what your product should build next. You'll get "a mix of obvious ideas and bad ideas".

**A funeral for coding.** Terence Eden [describes a ceremony](https://shkspr.mobi/blog/2026/12/goodbye-world-a-funeral-for-coding/) for the craft ([HN](https://news.ycombinator.com/item?id=51073170)). The saddest reply is from alecst, about the demo scene: showing off your work used to start friendships, and now people ask "Did Claude actually do that?"

**Taste keeps moving.** [LLMJunky](https://x.com/LLMJunky/status/2137261761376223464) argues that AI visuals which stopped people scrolling a month ago now look like slop, even though the models got better. What changed was the audience, and a model can't see that coming.

## Locked-Down Models

**Gemini will refuse to help break encryption** ([Google DeepMind](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/), [HN](https://news.ycombinator.com/item?id=51074534)). The blocks are rolling out on Gemini Carbon and Neon after talks with the US government. They cover attacks on widely used encryption and some of the math underneath. Moving your code to post-quantum encryption, security reviews and studying cryptography should still work, though Google admits there will be some wrong refusals.

- **Against:** cryptography relies on people openly trying to break it. If someone's AI can break a scheme, 13415 argues, someone else's will too.
- **For:** emtel compares it to keeping a security hole quiet until it's patched. bradleyjg's answer is that such disclosures come with a deadline, and this has none.
- **Who decided?** Researcher [@BlackHC](https://x.com/BlackHC/status/2137213628453458142) objects that every major lab now blocks this work without Congress passing any law.

**Trump won't sign the chip export bill, but won't stop it** ([CNBC](https://www.cnbc.com/2026/12/27/trump-chip-export-control-bill.html)). The Export Controls Modernization Act becomes law by itself 10 days after reaching the president. It bans selling Nvidia's Blackwell chips to China and requires exported chips to carry location checks. Trump calls it "bad and dangerous for our Country". The House [passed it 331 to 0](https://www.aljazeera.com/news/2026/12/28/trump-refuses-to-sign-us-congresss-effort-to-restrict-chip-sales-to-china).

## Coding Agents & Harnesses

**The harness changes the bill, not just the model** ([Artificial Analysis](https://x.com/ArtificialAnlys/status/2137444847242117145)). GPT-6 Luna scored about the same in Codex (26) and Grok Build (25) on 322 tasks, but cost $0.19 per task in Codex and $0.28 in Grok Build. Grok Build took 195 turns per task against 89. The comparison comes with a new open-source tool, [Tokedex](https://github.com/ArtificialAnalysis/Tokedex), which records what each of your agent sessions costs and stops them at a budget you set.

**A coder's little software factory** ([write-up](https://obryant.dev/p/little-software-factory/), [HN](https://news.ycombinator.com/item?id=51080911)). A good pattern to copy for side projects: agents live in a container with read-only access to your repos. They can propose changes but not merge them, and merging is what deploys. The whole thing runs on a home server and is driven from a tablet with T3 Code.

**Check Opus 5.6 with a different model:**

- [@teortaxesTex](https://x.com/teortaxesTex/status/2137231731484725736) has DeepSeek's small V4.1 Flash hunt for bugs in Opus's code. Opus agreed with about two thirds of what it found.
- [Corey Ganim](https://x.com/coreyganim/status/2137199726139212027) lets Opus run the work and Astra review it before each pull request, and "couldn't imagine going back" to a single model.
- Drew Breunig says Opus's guesswork is [causing trouble well beyond AI research](https://x.com/dbreunig/status/2137266022080282746): "It's just badly tuned."

**Limits:**

- **Codex** was due a second reset at 4pm Pacific on Sunday, and Tibo says "[something was pressed](https://x.com/thsottiaux/status/2137338978378641753)".
- **Claude** usage counts half on paid plans [until January 3](https://support.claude.com/en/articles/19096155-holiday-2026-usage-promotion) at 4pm Pacific. That includes Claude Code, but not the API.
- **Perplexity** is giving paying subscribers [free DeepSeek V4.1 Flash and Amazon Ergo](https://x.com/perplexity_ai/status/2137306673471742213) for coding through January 31.

**T3 Code** had an outage in its Connect service on Sunday. It's fixed, and there's now a [status page](https://x.com/theo/status/2137385439040610399). One fan uses T3 Code to run the [back office of a manufacturing startup](https://x.com/luke_pighetti/status/2137169390609092994), from shipping emails to ordering materials.

**Pi Roam** has three new plugins from Mario Zechner: [voice, computer use and a shared browser](https://x.com/badlogicgames/status/2137314298531660021). Zechner calls them "hillclimbed slop" and plans official versions in the new year. To install one, you ask Roam to do it.

**Where do all the prompting tips go?** [Thariq](https://x.com/trq212/status/2137326363421872508) of the Claude Code team says they expire within months because models start doing it on their own. Verification was the big tip not long ago, and now "they basically do the verification themselves".

## Models & Research

**OpenAI claims the full Birch and Swinnerton-Dyer conjecture** ([announcement](https://github.com/openai/math/blob/main/history.md), [HN](https://news.ycombinator.com/item?id=51072320)). On December 19 it published what it says is a proof of the first part of this $1M problem. The December 25 update claims the complete formula, for a much wider family of objects than the prize asks about. The proof builds a new theory across several long papers, which impressed [@cloneofsimo](https://x.com/cloneofsimo/status/2137221508863013073): "AI cant do a serious theory building" is now "officially dead". These are OpenAI's own manuscripts, so wait for mathematicians to check them.

**A giant proof makes good homework** ([Riemann-8K](https://arxiv.org/abs/2612.32252), [HN](https://news.ycombinator.com/item?id=51080492)). Researchers cut the 17-million-line Riemann hypothesis proof made with Claude into 8,058 worked examples and trained open models on them. Qwen3.8-27B went from 39% to 70% on a standard formal math test. One commenter expects labs to stop publishing such proofs as a result.

**A 510GB model on one small box** ([Runtime Notes](https://runtimenotes.com/blog/optimizing-deepseek-v4-1-flash-1214-inference-on-a-single-gb10/)). DeepSeek V4.1 Flash runs at 37 tokens a second, and about 50 on code, on a machine with 128GB of memory. The trick is that each step uses only a small part of the model, so most of it can stay on the SSD.

More:

- **Nvidia's share of chipmaking** ([Epoch AI](https://epoch.ai/data-insights/nvidia-euv-capacity-share), [HN](https://news.ycombinator.com/item?id=51073598)). Its AI chips used 6 to 9% of the world's most advanced chip-printing capacity this year, up from about 1% in 2023. Memory accounts for about 60% of the growth.
- **Three models a day.** SemiAnalysis counts [228 AI model releases](https://x.com/SemiAnalysis_/status/2137337925952024709) this quarter, up from 118 in the last one.
- **A DeepSeek engineer on being replaced** ([Zhihu Frontier](https://x.com/ZhihuFrontier/status/2137434486489166224)). Shengyu Liu began 2026 able to write any low-level GPU code and ended it teaching AI to do the job. "I'd rather not be replaced. But if someone has to replace me, I'd like that person to be me."

## Security

**Off-the-shelf AI hacking tools are now hitting ordinary targets:**

- **Orlando Health** took systems offline and says it is defending them against Artex, "[an AI-enabled hacking tool](https://www.clickorlando.com/news/local/2026/12/25/orlando-health-confirms-cyberattack-from-ai-powered-hacking-tool/)". The Florida hospital group now believes the attack is contained.
- **Game download sites.** Vimm's Lair, Ziperto and three others had downloads swapped for Windows malware. Security firm Censys [traced it](https://torrentfreak.com/popular-torrent-site-eztv-hacked-tv-shows-replaced-with-windows-malware/) to someone using an open-source AI penetration testing agent.
- **EZTV** was hit days later ([TorrentFreak](https://torrentfreak.com/popular-torrent-site-eztv-hacked-tv-shows-replaced-with-windows-malware/)). Of 500 listings checked, 498 pointed to a .zip holding a Windows program. No link to the other attacks has been shown.
- **Over 50 Chinese payment firms** were breached by hackers using AI, and one lost millions of yuan, Reuters says, [citing Caixin](https://x.com/Reuters/status/2137131390407684457).

More:

- **Ansible Galaxy has been down for over a day** ([HN](https://news.ycombinator.com/item?id=51079983)) with no public explanation. A former tech lead for the service calls the outage "very weird". If your deployments download roles from it, keep local copies.
- **The University of Arizona** has had email, Wi-Fi and most logins off since an [incident on December 24](https://it.arizona.edu/incident).
- **SHA-512 isn't broken**, despite a [scary paper title](https://eprint.iacr.org/2026/3595) ([HN](https://news.ycombinator.com/item?id=51072633)). The practical attack now reaches 38 of its 80 steps, up from 36.
- **Anubis may annoy people more than bots** ([analysis](https://hackerdude.tech/vault/Anubis/), [HN](https://news.ycombinator.com/item?id=51078422)). With default settings, the popular anti-scraper check skips any client that doesn't claim to be a browser. If you use it, change the defaults.

## Videos & Demos

- **[Neural networks inside Super Mario Bros.](https://echo.ls/smb1-ace/)** ([HN](https://news.ycombinator.com/item?id=51079811)) A newly found bug lets you rewrite the 1985 game using only the controller. Someone had Gemini Neon use it to insert a tiny network that beats World 1-1 by itself, and others have added Pong, Doom and a [music app](https://x.com/skirano/status/2137230261846982848).
- **[What North Korean IT workers see on their screens](https://media.ccc.de/v/40c3-3595-jucheware-inside-the-everyday-software-of-north-korean-it-workers)** is a 39-minute talk from the Chaos Communication Congress on the time-tracking, chat and VPN tools behind the fake remote worker scheme.
- **[Three animators on using AI](https://www.youtube.com/watch?v=vnhWhbHlJZY)** talk openly for an hour and a half. [Recommended by Mario Zechner](https://x.com/badlogicgames/status/2137345380412989720).
- **[What $10 to $500 of tokens buys](https://hand-movement.petergostev.chatgpt.site/).** Peter Gostev had Astra keep improving a 3D hand as the budget grew. The jump from $10 to $140 is big, and $500 was "perhaps unnecessary".
- **[A working mechanical watch](https://huggingface.co/spaces/lvwerra/mechanical-watch)** from Astra, with every gear and spring simulated in the browser.

## Other AI News

- **Japan has a word for being beaten by AI** ([Nippon.com](https://www.nippon.com/en/articles/-/58275), [HN](https://news.ycombinator.com/item?id=51072023)). Dictionary publisher Sanseido picked "gyurareru", a passive verb made from "singularity", as its word of 2026. One example sentence says that however much programming you learn, you'll be made obsolete. One commenter says it was the editors' pet word and has never heard it in real life.
- **25 things AI won't do in 2027** ([Arnold Kling](https://arnoldkling.substack.com/p/25-things-ai-wont-do-in-2027), [HN](https://news.ycombinator.com/item?id=51077159)). The list includes catching a fish, catering a wedding and advising a nail salon for $1,000 a month. Kling bets that at most two will be proven wrong.
- **Hacker News still runs on one machine**, says [swyx](https://x.com/swyx/status/2137315027711643712), now with 70 million visits a day from humans and agents.
- **What people built over Christmas** ([HN](https://news.ycombinator.com/item?id=51080177)): a [cops-and-cat-burglars game](https://playpawsup.com) tested by two nieces, a Dutch learning app and a Wikipedia version of Pokémon Go. aftergibson built nothing on purpose: "I don't want to add to it anymore."
