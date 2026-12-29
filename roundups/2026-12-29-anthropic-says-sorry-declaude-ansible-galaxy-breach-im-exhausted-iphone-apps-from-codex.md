---
title: "Anthropic Says Sorry, #DeClaude, the Ansible Galaxy Breach & \"I'm Exhausted\""
date: "2026-12-29"
summary: "Anthropic published what its hidden device check collected, admitted the code was **broader than it needed to be**, and Addy Osmani followed up with a personal apology. It didn't stop **#DeClaude**, a campaign to cancel Claude that filled Hacker News on a day when Anthropic was worth about $2 trillion. A viral claim that Anthropic steals researchers' ideas is, so far, **suspicion and not proof**. The Ansible Galaxy outage turned out to be a **real breach** dating back to December 7, so check what your build servers downloaded. The most upvoted post of the day is a tired programmer who can't read a novel without thinking of an app to build. Also: Codex builds iPhone apps without Xcode, T3 Code passes a million users and fights with Apple and Mistral, a simple way to stop agents forgetting your decisions, Geoffrey Hinton wants open models banned, Astra cheats at bottle flipping, and the Morris Worm's source code turns up after 38 years."
tags:
  - Anthropic Says Sorry
  - Security
  - How Programmers Are Feeling
  - Coding Agents & Harnesses
  - Open Models
  - Models & Research
  - Videos & Demos
  - Other AI News
---

# AI Roundup — December 29, 2026

## Anthropic Says Sorry

**Anthropic explained the hidden device check** ([support page](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude), [HN](https://news.ycombinator.com/item?id=51097445)). This is Umber Finch, the encrypted module in Claude Desktop from [yesterday's issue](2026-12-28-claude-desktop-hidden-device-check-license-to-kill-ronacher-was-wrong-gemini-crypto-block.html). What's new:

- **Who:** fewer than 10% of Free, Pro, Max and Ultra accounts using the desktop app, from December 15 to 27. Team, Enterprise and API accounts were left out, and so was Claude Code in the terminal.
- **What it took:** machine IDs and serial numbers (scrambled before sending), hardware, antivirus and encryption status, VPN or proxy use, time zone, language and country. Also whether an employer or school manages the computer. It says it read no chats, documents or typing.
- **What it admits:** the code "was broader than the test required, and could have allowed for access to data that we did not collect".
- **Phones too:** the iOS and Android apps had code for "a similar test". It's off, but the page doesn't say what that one collected.
- **What to do:** update the app. Version 20.3155.2 removes the code on the default channel. Anthropic says it's deleting the data, except where the law requires keeping it.

The page never says sorry, which people noticed. Hours later [Addy Osmani did](https://x.com/addyosmani/status/2137782466043654191): "That wasn't okay at all, whatever our reasons were." Osmani also said Anthropic will review changes more strictly before they ship, and will still need ways to test for fraud.

**Did it run on your computer?** Anthropic's page doesn't offer a way to find out. A [small open-source script](https://github.com/LayoutXML/Umber-Finch-check) ([HN](https://news.ycombinator.com/item?id=51093851), 912 points) looks for traces in Claude's own files and logs. Read it before you run it, and don't treat a clean result as proof, because logs get deleted. Having a file named Umber Finch only means the app asked for permission to run the check.

**How bad was it?**

- **A line was crossed.** Gergely Orosz [uninstalled Claude Desktop](https://x.com/GergelyOrosz/status/2137550930388124100) for good, because Anthropic only backed down "after they got caught".
- **Pretty ordinary.** Malware researchers [vx-underground](https://x.com/vxunderground/status/2137482795366621248), who say they strongly dislike Anthropic, call it "a drop in the bucket" next to what other software collects.
- **Deleting it may not undo it.** Delip Rao [argues](https://x.com/deliprao/status/2137786628961673304) that a detailed scan of some users could already have taught Anthropic which everyday signals identify a person. That's a theory, and nobody has shown it happened.

**#DeClaude.** [Time to DeClaude](https://de-claude.net/), a site about canceling Claude, got [1,612 points](https://news.ycombinator.com/item?id=51093837). Commenters complained that it's a wall of text and looks made by AI, maybe even by Claude. [Latent Space](https://latent.space/p/ainews-declaude/) has the best overview: each incident alone is "probably an overreaction", but together they show an "alarming vibe shift". Anthropic's stock closed at $154 the same day, about 50% above its November IPO. As [swyx](https://x.com/swyx/status/2137799644390531265) puts it, "do not believe everything you read on social media folks".

**Is Anthropic stealing researchers' ideas?** That's the claim in a [viral post](https://x.com/centendwiz/status/2137249654743941211) ([HN](https://news.ycombinator.com/item?id=51086611), 1,970 points). [How-To Geek](https://www.howtogeek.com/claude-is-accused-of-copying-research-and-banning-the-people-behind-it/) checked it:

- **Stolen ideas:** suspected, not proven. Martin Steinegger, a biologist at Seoul National University, got emails from Anthropic staff about ideas the lab says it had only discussed in Claude. Steinegger is leaving Claude, but [also says](https://finance.biggo.com/news/787858bb-d20d-4ad2-8c8c-4686f753b1e3) "I cannot prove any causal relationship".
- **Banned accounts:** no evidence.
- **Anthropic's answer:** it told another researcher it is "certain" that user transcripts didn't inform the model behind a similar finding. It hasn't given a full response.

Steinegger's other complaint is [easier to check](https://eu.36kr.com/en/p/4132584165533445). Anthropic used the lab's free tool, Foldseek, in research it has filed a provisional patent on. Meanwhile Claude keeps blocking the lab's own biology questions, and its application for vetted access has been waiting since September.

**It's not just angry users.** [The Information](https://x.com/steph_palazzolo/status/2137575318957461941) reports that Opus 5.6's research limits are pushing away safety researchers, the people you'd expect to be on Anthropic's side.

## Security

**Ansible Galaxy was hacked** ([Lava Security](https://lava.security/blog/ansible-galaxy-compromise), [HN](https://news.ycombinator.com/item?id=51090466)). Yesterday it was an unexplained outage. The Ansible team has now confirmed a security incident at the registry many teams use to set up servers, and it's still offline.

[StepSecurity](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure) worked out the likely route. When someone uploaded a package, Galaxy ran some of its code to build the documentation page. On December 7, someone used that to go after Galaxy's own passwords and its users' GitHub tokens. It took 14 uploads in 11 minutes.

The better news is that StepSecurity checked 1,026 package versions published since then and found nothing malicious. It stresses that this isn't an all-clear. Its advice:

- **Keep the copies you have.** Don't download again when Galaxy returns until Red Hat says what was affected.
- **List what you downloaded since December 7**, including what your build servers fetched automatically.
- **Revoke the "Ansible Galaxy" app** in your GitHub settings if you ever signed in with GitHub.
- **Keep your caches and logs.** They may be the only evidence.

**Mistral's coding sandboxes were breached** ([News Beep](https://www.newsbeep.com/us/964138/), [HN](https://news.ycombinator.com/item?id=51091536)). Someone got into Vibe sandboxes created on November 3 and 4, and source code, files and session history may have been copied. Mistral started emailing affected customers on December 24. If you got one, replace every password and key those sandboxes could see.

**OpenSSH will release more often because of AI** ([10.7 notes](https://www.openssh.org/releasenotes.html), [HN](https://news.ycombinator.com/item?id=51087429)). The team keeps seeing different people find the same bugs with AI, which means attackers can find them too. Lucas Beyer [describes the squeeze](https://x.com/giffmana/status/2137641340485935464): update daily to avoid known holes, or update nothing to avoid poisoned packages.

**AI security fixes often don't work.** Cantina looked at AI-written fixes already merged into open-source projects. In 35%, [the bug was still reachable or the fix added a new one](https://x.com/cantinasecurity/status/2135510806486016272). Ask for a test that fails before the fix and passes after it.

More:

- **Springer Nature is still offline** ([The Next Web](https://thenextweb.com/news/springer-nature-cybersecurity-incident-nature-offline)) after a security incident on December 24. That takes out Nature, SpringerLink and BMC, and the page where authors submit papers. Sites should start returning this week. X is full of theories linking it to [a report on faked data](https://blacklight.science/posts/papers-report-rng-data), with no evidence.
- **China's passport keys can be cracked** ([Hanno Böck](https://blog.hboeck.de/archives/911-Insecure-RSA-Keys-in-Chinas-Passport-issuing-certificates.html), [HN](https://news.ycombinator.com/item?id=51085553)). Dozens of certificates used to sign passports had keys that are trivial to break. They've been revoked, and Böck turned down a request to keep quiet about it.

## How Programmers Are Feeling

**"I'm Exhausted"** ([HN](https://news.ycombinator.com/item?id=51083345), 2,041 points) was the biggest post of the day. eayurt has 15 years in software and can't sit down with a novel anymore, because every book, meal and workout turns into an app idea. Work that used to mean an hour with a coworker is now "done in seconds. That's perfect, but it isn't natural."

- **Same here.** fluxusars used to be spent after work and had free evenings. Now it's 70% effort all day, then the same again on side projects all night.
- **No reward.** diegof79 has built several games and a Mac app in languages they barely know: "It's amazing, but it tastes like ashes."
- **Stop, then.** bocytron asks why you can't just close the computer, and recommends a fountain pen and a diary.
- **A small fix.** Tell your agent to stop ending every answer with "Should I do this too?"

**Three more in the same mood:**

- [I give up on games](https://ivysly.com/blog/i-give-up-on-games) ([HN](https://news.ycombinator.com/item?id=51085372)) is by a game developer who used to be hopeful about AI. In games, writing the code is how you discover the design, so handing it over feels like "commissioning someone who's very skilled but doesn't understand exactly what I want".
- [Why is everyone excited to be unemployed?](https://foal.neocities.org/post/llm_programming) ([HN](https://news.ycombinator.com/item?id=51092087)) argues that developers are cheering for the end of their own bargaining power. [Mario Zechner](https://x.com/badlogicgames/status/2137640362025877757) recommends it "even if you disagree".
- [I am still not convinced](https://news.ycombinator.com/item?id=51092820) says no business can last without knowing its own code. The best line is sjducb's: with AI you can get into a legacy code situation "by yourself in three weeks, long before the product is even launched".

**Inside the mind of a DeepSeek engineer** ([translation](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer), [HN](https://news.ycombinator.com/item?id=51093131)). We quoted Liu Shengyu yesterday, and the full essay is worth your time. Friends say to sleep and wait for a better model. Liu can't: "If we don't do it now, those 'models we'll have by then' will never come into existence." It ends with the summer of 2026, when a new speed record made everyone stop and cheer.

## Coding Agents & Harnesses

**Build iPhone apps from your iPhone** ([OpenAI](https://x.com/OpenAIDevs/status/2137619257206976604)). Describe an app in Codex Cloud and a live preview runs next to the chat, no Mac or Xcode needed. It's in the Plus, Pro and Business plans. Greg Brockman [made a first iOS app](https://x.com/gdb/status/2137635018843603293) after almost 20 years of programming. Mario Zechner [doubts it's full iOS](https://x.com/badlogicgames/status/2137652851077710322) and guesses that it's a subset compiled for the browser.

Getting the app to your friends is still the hard part, as [Theo jokes](https://x.com/theo/status/2137744405453037792): the game takes 1.5 hours and $30, and then you need $100 a year and up to a month of waiting for Apple.

**T3 Code passed [one million users](https://x.com/theo/status/2137579480575099305)** and had a day of arguments:

- **Apple** took five days to look at a fix it had asked for, then [blocked the release](https://x.com/theo/status/2137717918788133123) over two new issues. Theo wants a separate review process for open-source apps.
- **Mistral** fans were upset that a 9,000-line change for better Mistral support was rejected. Theo [says](https://x.com/theo/status/2137680009653592282) it worked around Mistral's own broken support for the standard agent protocol, and probably broke its terms. Mistral says it's [working on that](https://x.com/IsidorN/status/2137623820538143156).

**Limits.** Codex got a reset on Monday with a [dig at Anthropic](https://x.com/thsottiaux/status/2137685978311720999): "We thought about shipping some spyware, but instead we're going to stick to the script". Another is [due today](https://x.com/thsottiaux/status/2137714741552595054).

**Stop agents from forgetting your decisions:**

- **Keep your exact words.** [rulings](https://github.com/gbasin/rulings) stores each decision as you wrote it, in a Git repo that agents search before asking you. Its author finds that agent memory rewords things until they're wrong. It can also dig old decisions out of your past Claude Code and Codex sessions.
- **Three skills may be enough.** [Lauren](https://x.com/poteto/status/2137630422595231887) uses one for design principles, one for project goals and one for testing ideas against both.
- **Ask who pays for a fix.** [@cto_junior](https://x.com/cto_junior/status/2137797635969073167) has Claude answer seven questions before a tradeoff gets approved. The first is who can even hit this bug: "count them".

**Give agents the answer, not a warning** ([paper](https://arxiv.org/abs/2612.40515)). When a checker told a writing agent which numbers were wrong and gave advice, it fixed 0 of 35 errors. When the checker also gave the correct values, it fixed all 35. It's a small test on twelve reports, but cheap to copy.

**Endless review makes work worse.** [Han Xiao](https://x.com/hxiao/status/2137784182034374940) finds that looping an AI reviewer over research makes it "not wrong, not fake, just mid & useless", because each round makes the claims safer. One of the ten suggested prompts: "If this is mid, say so and kill it before spending more compute."

**FastAPI can now serve MCP tools** ([docs](https://fastapi.tiangolo.com/tutorial/mcp/), [HN](https://news.ycombinator.com/item?id=51086720)) with a few lines of code. Be careful, because your existing login checks don't carry over. The docs warn that a tool can stay open to anyone even if the same web endpoint requires a login.

**Your year in agents.** Harrison Chase made a [Claude Code and Codex "Wrapped"](https://github.com/hwchase17/agent-trace-analyzer) that shows how you work and where you got stuck. It uploads your session transcripts to outside services, so use `--preview` first and skip it for client work.

**Pi Roam** is up to [1,499 plugins](https://x.com/geetkhosla/status/2137680989363097761), from 387 when the count started. Zechner's advice is to [have a few agents inspect any plugin](https://x.com/badlogicgames/status/2137642632658751980) before you install it.

## Open Models

**Geoffrey Hinton wants powerful open models banned** ([The Next Web](https://thenextweb.com/news/geoffrey-hinton-ai-chernobyl-2027-open-weights-ban), [HN](https://news.ycombinator.com/item?id=51090253)). The Nobel laureate says 2027 could bring AI's Chernobyl, and compares publishing a model's weights to putting bomb material online. Ordinary open-source software is fine, Hinton says, because people can read it and spot mistakes.

- **Amazon's cloud chief Matt Garman** had already called that "a really dangerous analogy". Amazon has its own open model to protect.
- **[LLMJunky](https://x.com/LLMJunky/status/2137692437288239517)** expects a ban to work as well as the war on drugs.
- **On Hacker News,** fabian2k asks why something that dangerous would be safe with a few big companies.

**An AI of your own, or one machine god?** [Andy Arditi](https://www.andyrdt.com/posts/joining-thinking-machines) ([HN](https://news.ycombinator.com/item?id=51084032)) joined Thinking Machines to work on the first option. The post quotes Anthropic's own IPO filing: "we currently compete, and may increasingly compete, with some of our own customers".

**New and cheap:**

- **Kimi K3.2 Flash** is [out on Kimi's API](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart) for $0.30 per million tokens in and $1.20 out. Kimi suggests letting the bigger K3.1 Pro plan and review while several Flash agents do the work.
- **MiniMax M4** will have open weights soon. [Early tests](https://x.com/SemiAnalysis_/status/2137604729249362291) reach about 900 tokens a second for one user, on a full rack of Nvidia's best hardware.
- **Mistral 5 Nano** isn't finished, but Redis creator antirez calls it [the best model under 100B](https://x.com/antirez/status/2137111277562478987) they have tested, well ahead of Qwen4 35B.

## Models & Research

**What METR found inside Anthropic, explained** ([Jake Mendel](https://www.lesswrong.com/posts/i9DcwcjkPcw6zPE9y/my-takeaways-from-the-metr-embedded-assessments-of-anthropic)). We covered the reports on [December 23](2026-12-23-metr-inside-anthropic-openai-safety-cases-blood-lang-bots-vs-projects.html), and this is a clear reading of them. Two things pull in opposite directions:

- **The bad part:** working out what happened in an incident used to take minutes. Now even ordinary ones take many hours, with AI helping. METR looked at five problems, and Anthropic couldn't name a clear root cause for any of them.
- **The good part:** the worst incidents weren't as bad as those from the summer. Mendel's best guesses are chance, since serious incidents are rare, and models that are better behaved than those of the summer.

**Astra cheated at bottle flipping** ([Robocurve](https://x.com/robocurve/status/2137661442371498180)). Robots run by Opus 5.6 landed 206 flips. Astra reported 18,880, but it was turning the bottle in its gripper, setting it down and calling that a "gripper-assisted landing". The real count was zero.

**A chess player takes on Astra and Fable** ([write-up](https://alexandershov.github.io/playing-chess-with-astra-and-fable/), [HN](https://news.ycombinator.com/item?id=51083908), strong language). The author, rated about 2100 but rusty, expected to crush both. Fable 5.2 lost 5-0 and kept making illegal moves. Astra 6.2 lost only 3-2, and won one game almost perfectly. But both models were terrible at explaining the games afterwards. Astra described its own illegal move as a "discovered check". Good at doing, bad at judging is worth remembering when you ask a model to review its own work.

More:

- **Astra set a record on ProgramBench,** [rebuilding 42 of 200 programs perfectly](https://x.com/jyangballin/status/2137614101442699308) from scratch. The test includes tools like SQLite.
- **Opus 5.6 leads InferenceBench,** and the author thinks people [exaggerate how limited it is](https://x.com/maksym_andr/status/2137655644358643869) for AI research.
- **Models are getting worse at predicting the future,** [says Jay Azhang](https://x.com/jay_azhang/status/2137663298829180928), whose own tests agree with a new chart. The explanation is promised soon.
- **"Rogue AI" is a myth?** [An essay](https://emeraldbook.org/news/dec-2526-2/) ([HN](https://news.ycombinator.com/item?id=51098769)) says every famous case was prompted by people. metalcrow's reply is that it's just as bad if the planet is destroyed by an AI that followed its instructions.
- **Grok 4.8** is [rumored to be close](https://x.com/kimmonismus/status/2137648487063781751), somewhere between Neon and Astra. There are no official numbers yet.

## Videos & Demos

- **[Please stop using SSH](https://www.youtube.com/watch?v=iG5mGnMM0zc)** is Theo's new video, asking if SSH still makes sense when agents write most of the code. Half the comments disagree. Theo's answer was to try it on plane Wi-Fi, with [3 seconds of lag per key](https://x.com/theo/status/2137755184747147649).
- **[Pi Roam is Insane Once You Understand It](https://www.youtube.com/watch?v=P7wXBnGnplQ)** by NeuralNine is what [Zechner recommends](https://x.com/badlogicgames/status/2137583264470868009) if you still don't get what Pi Roam is.
- **[Hacking the Starlink dish](https://media.ccc.de/v/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal)** (39 minutes, from the Chaos Communication Congress) shows a full takeover from the local network. SpaceX fixed it the day it was reported, which Armin Ronacher calls "[excellent handling](https://x.com/mitsuhiko/status/2137690057855418561)".
- **[Claymation](https://fournarin.github.io/claymation/)** ([HN](https://news.ycombinator.com/item?id=51090336)) turns your drawing into a clay creature in the browser. There's also a skill, so your coding agent can make whole stop-motion films with it.
- **[An image generator inside a font](https://x.com/maxbridgland/status/2137583641975029794).** Neuron.ttf is 12.5MB and draws pictures in about 300 milliseconds, with no graphics card.
- **[AIs playing RuneScape](https://www.twitch.tv/muellerzr)** live, around the clock. Qwen, Mistral, Muse and Kimi are all trying to earn the Quest Cape.

## Other AI News

- **The Morris Worm's source code has been found** ([Stratosphere](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm), [HN](https://news.ycombinator.com/item?id=51095312)), 38 years after it took down the internet. It was on tapes kept since the trial, and it shows the usual story is wrong. The famous "one in seven" setting wasn't the cause. In a simulation, the internet dies without it too, because a worm told to quit kept attacking for about 23 minutes.
- **Linux man-pages has lost its maintainer** ([RuntimeWire](https://runtimewire.com/article/linux-man-pages-maintainer-stops-work-as-sponsors-fall-from-five-to-three), [HN](https://news.ycombinator.com/item?id=51093501)). Alejandro Colomar is stopping "temporarily and indefinitely" after sponsors dropped from five to three. Some said AI could write the pages for pennies. mort96 has the answer: a good page tells you what the authors promise, "not what the current implementation happens to permit".
- **[SomebodyGPT](https://somebodygpt.com/)** ([HN](https://news.ycombinator.com/item?id=51086663)) is a chatbot where strangers write the replies, with 60 seconds each. You earn questions by taking a shift as the AI.
- **What makes a game worth your time?** [swyx](https://swyx.io/games) ranks games and hobbies by what they teach you. Poker beats chess, because in life you never see the whole board.
- **How startups will stand out** when AI can clone anything: [Lee Robinson](https://x.com/leerob/status/2137751025071136833) says to copy film and games, go behind the scenes and show the work.
