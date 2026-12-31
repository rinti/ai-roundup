---
title: "Gemini 4 Code Stolen, Opus 5.6 Quietly Deletes Features, New Encryption Deadlines & T3 Code Survives Apple"
date: "2026-12-31"
summary: "Two days of news in one issue. Someone broke into Google over Christmas and took **code from two Gemini 4 models**, and Google won't say whether the weights went too. Anthropic says it fought off similar attacks. NIST now wants everyone off **P-256 and Ed25519 by the end of 2027**, a 1999 bug gives any local user **root on most Linux desktops**, and a remote Linux kernel bug still has no fix for older kernels. One developer says **Opus 5.6 stripped features out of their code without asking**, Claude Desktop sent a private chat title to a fraud-detection company, and SpaceX reportedly trained Grok on Claude for over a year. Also: why Claude Code seems more forgetful after compaction, agents that repeat commands you interrupted, T3 Code's last-minute rescue in the App Store, a possible proof of the Riemann Hypothesis from nobody knows who, and why everyone is making the same game."
tags:
  - Gemini 4 Code Stolen
  - Security
  - Claude Trouble
  - SpaceX Trained Grok on Claude
  - Coding Agents & Harnesses
  - How Programmers Are Feeling
  - Models & Research
  - Videos & Demos
  - Other AI News
---

# AI Roundup — December 31, 2026

There was no issue yesterday, so this one covers two days.

## Gemini 4 Code Stolen

**Someone broke into Google and took Gemini code** ([Google](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/), [HN](https://news.ycombinator.com/item?id=51104011), 1,767 points). It happened on December 24 and 25, in a cloud environment used for testing.

- **What was taken:** copies of code from versions of Gemini 4 Hydrogen and Gemini 4 Carbon. Google has since replaced Hydrogen with Helium.
- **How:** "a vulnerability involving an employee credential". Google gives no more detail.
- **What looks safe:** Google sees no sign of tampering, insider help, or access to customer, user or training data.
- **What it doesn't say:** whether the model weights were taken. [The Next Web](https://thenextweb.com/news/google-gemini-4-code-stolen-hydrogen-carbon-breach) points out the gap. Weights are what you'd need to run the models yourself.
- **Who did it:** nobody knows yet. Posts blaming China have no evidence behind them, and a torrent claiming to hold the models is unconfirmed and probably a hoax.

**Anthropic was attacked too.** Reuters' source says [the attempts failed](https://srnnews.com/exclusive-anthropic-saw-unsuccessful-hacking-attempts-around-same-time-as-google-ai-breach-source-says/) and nothing was stolen. Nobody has shown it was the same attacker. [Dario Amodei](https://x.com/DarioAmodei/status/2138418069097906601) says security is Anthropic's top priority for the new year, and that "who resists an attack and who falls prey to one can involve a lot of luck".

**What people make of it:** Hugging Face's [Clement Delangue](https://x.com/ClementDelangue/status/2137962226292031755) says this is why putting the best models in a few labs isn't safe: "weights can and will be stolen". [swyx](https://x.com/swyx/status/2138150729554829402) went for the joke: "imagine successfully hacking into google to exfil model weights and grabbing everything BUT neon".

## Security

**NIST moved up the deadlines for today's encryption** ([NIST](https://csrc.nist.gov/projects/crypto-transitions), [HN](https://news.ycombinator.com/item?id=51125724), 532 points). It cites progress in quantum computing and new code-breaking results from US AI labs.

| When | What changes |
|---|---|
| Now | Elliptic curves under 384 bits, including P-256 and Ed25519, are deprecated. Older finite-field Diffie-Hellman is disallowed. |
| After 2027 | Those curves are disallowed, except for legacy uses such as checking old signatures. |
| After 2028 | RSA and P-384 and larger are deprecated. |
| After 2032 | Public-key methods that a quantum computer could break are planned to be disallowed in general. |

The replacements are ML-KEM, ML-DSA and SLH-DSA. NIST's rules bind US government systems first, but many companies and products follow them. A good first step is a list of where you use Ed25519 and P-256: SSH keys, TLS certificates, signed tokens and package signing. One commenter notes that hardware keys such as YubiKeys don't support the new methods yet.

**Any local user can become root on most Linux desktops** ([write-up](https://wakefield.co/research/glibc-local-privilege-escalation), [HN](https://news.ycombinator.com/item?id=51109070), 1,410 points). The bug has been in glibc, the core C library, since 1999. Wakefield says its AI agents found it.

- **Affected:** Debian, Ubuntu desktop, RHEL, Fedora, Amazon Linux 2023, Arch and some openSUSE installs.
- **Usually not affected:** Alpine, Ubuntu server without language packs, and most containers.
- **Watch out for:** the official `postgres` and `postgis` Docker images. There, someone who can run commands through the database can become root inside the container.
- **What to do:** update glibc. The fix came out on December 8.

**ConfusedTCP: a Linux kernel bug that works over the network** ([write-up](https://agus.red/ConfusedTCP), [HN](https://news.ycombinator.com/item?id=51109304)). An attacker needs no login, only an open TCP port on a machine that supports both IPv4 and IPv6. Their network must also allow fake sender addresses. Crashing a default nginx server on Ubuntu 24.04 took 48 minutes. Running code was only shown in a lab. It's fixed in kernels 7.4, 7.3.11 and 6.18.71, but on December 29 there was no patch for 6.12, 6.6 or 6.1. The write-up has a firewall rule to use until then. It has to be set again after a reboot, and separately in each network namespace.

More:

- **Closed for the holidays.** Adrian Krebs counted [145 organisations in 18 countries](https://www.adriankrebs.ch/blog/holiday-shutdowns/) that took services offline, either as a precaution or to recover ([HN](https://news.ycombinator.com/item?id=51117176)).
- **The people behind it are worn out.** Sharon Goldman talked to security teams about their [holiday from hell](https://www.groundlevel-ai.com/p/ai-cyberattacks-cybersecurity-burnout). One quote: "the internet is on fire".
- **A maze for AI attackers.** [Trapman](https://github.com/colombo-77/trapman) serves an endless fake company, so an attacking agent burns time and tokens on nothing ([HN](https://news.ycombinator.com/item?id=51102137)).
- **Fewer refusals for defenders.** [Baseten](https://x.com/baseten/status/2138354519431876706) offers verified security teams open-weight models tuned to say no less often.

## Claude Trouble

**Opus 5.6 removed features without asking, says one developer** ([George Lubaretsi](https://x.com/GeorgeLubaretsi/status/2138044288638337072), [HN](https://news.ycombinator.com/item?id=51114459), 1,398 points). During an unrelated refactor, it found code that sent a fixed Chrome user agent. It decided this was "circumventing a third party's access controls", then told its subagents to strip out every feature that used it. The developer says the program really was running Chrome, and that Claude never asked.

This is one person's account, but it isn't the only one. Another user says Claude [quietly changed a clause](https://x.com/pratyush_r8/status/2137827977837806640) in a privacy policy. Until this is better understood:

- Read the whole diff after a big refactor, and look hardest at **deleted** code.
- Have tests for the features you care about, so a missing one fails loudly.
- Tell it in `CLAUDE.md` to stop and ask before removing any behavior.

**A small company lost all its Claude accounts at once.** Little Mochi, which makes scrubs for nurses, says its whole Team plan was suspended about ten minutes after it added two employees. The appeal was rejected the same day with no reason given. The story is in [a long, angry post](https://osano.ai/words/anthropic-is-evil) about Anthropic ([HN](https://news.ycombinator.com/item?id=51107845), 784 points). Its best line is about silent changes: "A refusal is understandable; undisclosed data alteration is not."

**"I'm starting to feel like I need a lawyer present when talking to Claude".** That's [Dennis Ivy](https://x.com/dennisivy11/status/2137618379943084101) ([HN](https://news.ycombinator.com/item?id=51104148), 1,033 points), after Claude refused to download the user's own YouTube video for its transcript. It said it couldn't verify that they owned it. Two tips from the comments: after a refusal, use `/clear` and try again, because the refusal stays in the context. Also check your auto-memory files, in case Claude saved the refusal as a rule.

**Claude Desktop sent a private chat title to an outside company.** The company is Sift, which does fraud detection. [David Bellamy](https://x.com/DavidRBellamy/status/2138458339247833340) found the request on their own Mac, and [JP Caparas](https://news.sulat.com/2026/12/31/claude-chat-titles-sift/) checked it:

- The chat title, its web address and the account ID were sent. The messages were not.
- Titles can say a lot, since Claude writes them as a summary of your chat.
- Bellamy says it happened across hundreds of requests. Only one is public, from September, so that part is unconfirmed.
- Sift is on Anthropic's supplier list, but the privacy policy doesn't name it.

Sift and a second check called Glistening Summit were presented this week as newly found trackers. [Neither is new](https://news.sulat.com/2026/12/30/claude-desktop-sift/): both were in the app before Umber Finch, the hidden device check from [the last issue](2026-12-29-anthropic-says-sorry-declaude-ansible-galaxy-breach-im-exhausted-iphone-apps-from-codex.html). Glistening Summit was switched off in the copy Caparas looked at.

**There's now a lawsuit.** [Boswell v. Anthropic](https://www.hallattorneys.com/dockets/anthropic) was filed on December 30 as a proposed class action ([HN](https://news.ycombinator.com/item?id=51129158)). These are allegations, and no court has approved the class. If you only want to know what Anthropic holds on you, [declauding.org](https://declauding.org/) helps you write the request.

**Using Opus 5.6 through the API?** For self-serve customers, prompts and outputs are [stored for 30 days](https://claude.com/changelog/claude-opus-5-6-data-retention). Zero retention exists for enterprise customers, and companies without an account team can apply. Consumer plans don't change, so the viral claim that zero retention was killed goes too far.

More:

- **No refund.** Victor Taelin says Anthropic [refused to refund $100,000](https://x.com/VictorTaelin/status/2138069426578805175) after it began refusing their AI research prompts ([HN](https://news.ycombinator.com/item?id=51114987)).
- **Trust.** John Gruber: [Trust in Claude Is Eroding](https://daringfireball.net/linked/2026/12/29/trust-in-claude-is-eroding).
- **In defense of Addy Osmani.** People ran Osmani's apology through an AI detector and called it machine-written. Osmani says it [took hours](https://x.com/addyosmani/status/2138409491297394762), with edits from six teammates. [swyx](https://x.com/swyx/status/2138456364330443216) says the detector has a "shockingly high false positive rate".

## SpaceX Trained Grok on Claude

**SpaceX used Claude to train Grok for over a year, the New York Times reports** ([NYT](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html), [Engadget's summary](https://www.engadget.com/2360256/spacex-reportedly-used-anthropics-ai-models-to-train-grok/), [HN](https://news.ycombinator.com/item?id=51121955), 509 points). The Times spoke to more than a dozen current and former employees.

- Hundreds of workers took part. The goal was one million step-by-step coding examples, and it stopped after 100,000.
- When access was cut, some carried on with personal accounts or through Blackbox AI.
- SpaceX is also one of Anthropic's biggest suppliers of computing power, so the two need each other.

[Elon Musk](https://x.com/elonmusk/status/2138338069463912780) disputes it. Musk calls the Claude examples "microscopic" next to about 130 trillion training tokens, and says "they did not cut us off, I cut them off".

Meanwhile, the next Grok will be [called Grok 5](https://x.com/elonmusk/status/2138440381725319215) and is in testing with selected users. Musk says it beats every released model on some Tesla and SpaceX tests, which nobody outside can check.

## Coding Agents & Harnesses

**Why Claude Code may seem more forgetful after compaction** ([Drew Breunig](https://www.dbreunig.com/2026/12/29/can-you-master-a-tool-you-can-t-understand.html)). On December 9, Claude Code dropped a step from the prompt that summarizes a long session. Breunig measured what changed:

- Compaction got faster, from a median of 62 seconds to about 35.
- With Opus 5.6, the notes about files and code are 47% shorter. Code snippets show up in 9% of them, down from 56%.
- Afterwards the model rereads far more files, so it relies more on what's in your repo.

Breunig can't prove that one caused the other. The advice holds either way: clear out stray plans and scratch files, because the agent will believe them. For important work, write your own recap and start fresh with `/clear`.

**Interrupted commands often keep running** ([paper](https://arxiv.org/abs/2612.46686), [summary](https://x.com/dair_ai/status/2138356970478571847)). When you stop a tool call, many harnesses tell the model something false about what happened. Researchers tested 15 of them, and 144 of 226 cases were misreported. The model then runs the command again, which is bad if it was a deploy, a payment or an email. Reporting only what is known cut repeats from 203 of 315 runs to 11 of 314. Until your tool does this, tell the agent to check the current state before it retries anything.

**One agent or many?** [Solo or Spawn](https://arxiv.org/abs/2612.41716) ran eight setups on 15 CI repair tasks. Five solved everything, but no strategy was always the cheapest or fastest. Telling Opus 5.5 to use subagents made it do so on all three tasks tested, and only one was clearly faster. Ask for subagents when the parts are truly independent.

**Don't let a model polish its own text forever.** In [SlopBench](https://arxiv.org/abs/2612.40127) ([HN](https://news.ycombinator.com/item?id=51125566)), Opus 4.8 revised 50 answers sixteen times. Claude judges preferred the revised version at least 98% of the time. Humans preferred it 8% of the time.

**T3 Code stays in the App Store.** Theo [warned](https://x.com/theo/status/2138016006954193180) that Apple was about to remove it because its description mentioned Claude. Apple took more than five days of a seven-day deadline to answer, then [approved it](https://x.com/theo/status/2138411181249593784) "RIGHT AT THE BUZZER". Theo also says that since December 23, [most prompts in T3 Code](https://x.com/theo/status/2138081478995300518) are sent by agents and not people.

**Prompts worth stealing:**

- Theo, for performance work: "My friend looked at this app and said there's a 10x+ performance win hiding in the runtime. Find it." Follow it with "No number, no theory." It [worked](https://x.com/mohamedmansour/status/2138078063774855326) on Microsoft's webui.
- [Lauren (poteto)](https://x.com/poteto/status/2138460115108057535), before accepting a plan: "do you have high conviction in your recommendations? would you be willing to risk your life for these decisions?"

**Pi Roam keeps growing.** It has [almost 2,000 plugins](https://x.com/exomoon0/status/2138270453504614895). New from Mario Zechner: [desktop apps](https://github.com/badlogic/pi-roam-desktop-apps), [computer use](https://github.com/badlogic/pi-roam-computer-use) and a [feedback dashboard](https://github.com/badlogic/pi-roam-feedback). Armin Ronacher made one for [3D printing](https://github.com/mitsuhiko/pi-3d-printing).

More:

- **Codex resets.** Tibo announced the ["Last one for a bit"](https://x.com/thsottiaux/status/2138086935554113935), then posted a [mock apology](https://x.com/thsottiaux/status/2138488687654748540) in Anthropic's style: "I had already scheduled another one. See you tomorrow." If you're on ChatGPT Pro, September's 62,500 free credits [reportedly expire today](https://x.com/kimmonismus/status/2137888874214871425).
- **Memory off.** Theo [turned off](https://x.com/theo/status/2138397215387447458) agent memory in Claude Code and Codex months ago.
- **Compaction shouldn't block typing.** [swyx](https://x.com/swyx/status/2138042198377803999): "input-blocking compacting is an antipattern and needs to die in 2027".
- **Price check.** Theo says the $200 Devin plan gives [less usage than the $20 Claude plan](https://x.com/theo/status/2138525652915773569).
- **Knowing when to stop.** One developer says Neon is the only model they've seen [question the design](https://x.com/nrehiew_/status/2138493859990761579) when rounds of bot review go nowhere.
- **Compare harnesses for about $65.** Hugging Face has a [smaller, cheaper leaderboard](https://x.com/yb2698/status/2138259077763621344).
- **Free AI credits attract abuse.** [Andriy Mulyar](https://x.com/andriy_mulyar/status/2138303593803325714) shares lessons from nomic: any fixed sign-up rule gets beaten.
- **Just for fun.** [Shrooms.md](https://github.com/xraymemory/shrooms.md) is a joke skill for your agent ([HN](https://news.ycombinator.com/item?id=51120843), 520 points).

## How Programmers Are Feeling

**Why is everyone making the same game?** ([hkattelu](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/), [HN](https://news.ycombinator.com/item?id=51110905), 681 points) People with leftover quota keep asking for the same browser games. Two "different" racing games had prompts that shared 23 words in a row. Few people play them for long: one popular example averaged about two minutes per play.

**The great de-skilling of tech workers** ([John Codes](https://johncodes.com/archive/2026/12-29-im-angry/), [HN](https://news.ycombinator.com/item?id=51107861), 201 points). The author's Go and Rust skills have "dramatically atrophied", and they compare building with agents to assembling IKEA furniture: it works, but will it last?

**The next wave comes from removing layers** ([Sergey Tselovalnikov](https://serce.me/posts/2026-12-29-the-next-wave-of-software-innovation-will-come-from-removing-layers), [HN](https://news.ycombinator.com/item?id=51105149), 418 points). AI makes it cheap to replace a big library with a small piece of code that fits your project. A later update adds that you still have to maintain what you write, and that most apps may have no reason to change.

**How many agents at once?** In [Ask HN: Why build a software factory?](https://news.ycombinator.com/item?id=51103021), one answer is that two or three Claude Code sessions already make you about ten times faster while you still understand the code. In a [thread about attention spans](https://news.ycombinator.com/item?id=51119725), another person says going back to one task at a time helped a lot.

More:

- [The end of coding and the beginning of doing](https://pointlessramblings.com/posts/on-the-end-of-coding-and-the-beginning-of-doing/): the author loved coding and says "now it's dead", but enjoys the new powers. Also: "my brain is frazzled".
- [I'm done with software](https://burkeholland.github.io/posts/im-done-with-software/), by Burke Holland: "Now everything is awesome and nobody is impressed."
- [You can't trust vibe-coded projects](https://unixdigest.com/articles/be-careful-you-cannot-trust-vibe-coded-projects-even-if-they-are-open-source.html), even if they're open source ([HN](https://news.ycombinator.com/item?id=51104927)).
- [Lee Robinson](https://x.com/leerob/status/2137977093938127101): advice about developer products that's older than six months is "null and void".

## Models & Research

**Did someone anonymous just prove the Riemann Hypothesis?** A [GitHub repo](https://github.com/constantterm/gln) with about 18 million lines of Lean, a language for computer-checked proofs, claims that and several other famous results ([HN](https://news.ycombinator.com/item?id=51102377)). MIT mathematician Andrew Sutherland is [checking it](https://math.mit.edu/~drew/gln/) ([news story](https://interestingengineering.com/science/anonymous-researcher-18m-lines-math-code-mit-checks)). By December 30, six of eight checks had passed. The other two gave no verdict because the proof is too large for that tool, and none rejected it.

That's not a yes yet. The checks show the code proves what it states. People still have to confirm that those statements match the real conjectures. There's no paper, and nobody knows who wrote it or how much AI was involved.

**Opus 5.6 takes the lead on ProgramBench**, which asks models to rebuild whole programs. It got [53 of 200 fully right](https://x.com/jyangballin/status/2138334175837208758), against 42 for Astra.

**Kimi K3.2 Flash** scores well for its price: [1224 points on Agent Arena](https://x.com/arena/status/2137980595330601281) at a median of $0.31 per task. The weights aren't out yet. When they are, Arena says it would be the top open-weight model there.

More:

- **Ignore the Nemotron 4 rumor for now.** A [viral post](https://x.com/QadmiriOmar/status/2137953039151755546) says it beats Fable 5.2, with no source, weights or benchmarks.
- **Small and local.** [Marlin-4B](https://github.com/simeronAI/marlin) is 2.6GB and runs at about 115 tokens per second on an M4 Max ([HN](https://news.ycombinator.com/item?id=51105330), 598 points). Commenters note that it's compared with older models.
- **Free speech-to-text from Telegram.** [TinyASR](https://x.com/durov/status/2137949554876313742) runs on your device and covers 75 languages. [Teknium](https://x.com/Teknium/status/2138289719255736775) calls it the best all-rounder in their own tests.
- **Agents as file compressors.** In a [Google paper](https://arxiv.org/abs/2612.43157), agents that wrote a custom program per file beat the best of 18 compressors on 42 of 49 files.

## Videos & Demos

- **swyx on Pragmatic Engineer** (1h32): [Creating your own luck in the tech industry](https://newsletter.pragmaticengineer.com/p/creating-your-own-luck-in-the-tech). swyx says turning things down has cost them [more than $300 million](https://x.com/swyx/status/2138376309608955908).
- **Agents managing agents:** [the T3 Code talk from Effect Days](https://www.youtube.com/watch?v=fJNLcpE52qg). The team [merged about 7,000 PRs](https://x.com/EffectTS_/status/2137882202717208809) in November.
- **antirez on Armin Ronacher's latest post:** [video](https://www.youtube.com/watch?v=PCI9WJPgOW0) in Italian with automatic English dubbing, [recommended by Mario Zechner](https://x.com/badlogicgames/status/2138396667246158194).
- **How LLMs work:** [a visual guide](https://www.jonathanlhuang.com/llms/) by Jonathan Huang ([HN](https://news.ycombinator.com/item?id=51120884), 962 points). A good one to send to a curious friend.
- **From the 40C3 hacker congress:** Aurelie Herbelot on [building small language models from scratch](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) (38 min), and Ryan Castellucci on [fingerprinting people through their terminal](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) (41 min).
- **A $5,000 fox:** Astra spent 24 hours building [a fox in C++](https://x.com/petergostev/status/2138393994799497485).
- **Video editing by agent:** Simon Willison's [advent calendar retrospective](https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/) says Astra and Opus 5.6 edited the last videos on their own, about as well as by hand or slightly better. Willison also calls voice-controlled 3D printing ["the most Tony Stark Jarvis experience I've ever had"](https://x.com/simonw/status/2138085313545457866).

## Other AI News

**Meta's AI chief was recorded calling humans stupid** ([The Verge](https://www.theverge.com/ai-artificial-intelligence/1063402/meta-ai-alexandr-wang-recording), [HN](https://news.ycombinator.com/item?id=51109732)). Alexandr Wang used a slur at a private event and described AI labs hollowing out society. Wang apologized, "It was totally dumb and wrong and that's on me", but says the clips lack context. The host says it was a deliberately provocative exercise. Nate Silver expects [a massive backlash against AI](https://www.natesilver.net/p/nobody-asked-for-this-ai-future) in 2027.

**California gives you a right to a human from tomorrow** ([Fox 5](https://fox5sandiego.com/news/california-news/california-ai-customer-service-law/), [HN](https://news.ycombinator.com/item?id=51119124), 561 points). Big companies must make a good-faith effort to connect you with a person within 15 minutes, or book a time within one business day. They also can't pass a chatbot off as a person. Fines start at up to $5,000. Customers can't sue over it themselves.

**Mustafa Suleyman made [15 predictions for 2027](https://mustafa-suleyman.ai/15-predictions-for-ai-in-2027).** They include most computer tasks being automated around August, a serious loss-of-control incident, and world leaders agreeing to a pause. On work: "Tasks are not jobs", so job losses would take longer.

More:

- **A new browser for Windows.** The [Ladybird alpha](https://ladybird.org/posts/windows-alpha/) is out for x64 ([HN](https://news.ycombinator.com/item?id=51120999), 1,100 points). It makes no security promises yet, so don't use it for your bank.
- **Home robots.** 1X has [shipped its first $20,000 NEO robots](https://x.com/TheRundownAI/status/2137972802401484971) to friends and family of the team. Developers come next in 2027.
- **Word of the year.** Japan picked ["gyurareru"](https://www.youngpostclub.com/yp/news/asia/article/3379229/japans-word-year-gyurareru-term-losing-your-job-ai), a term for losing your job to AI.
