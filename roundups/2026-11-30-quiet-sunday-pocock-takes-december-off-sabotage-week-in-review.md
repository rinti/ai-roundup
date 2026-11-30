---
title: "Quiet Sunday: Pocock Takes December Off, Sabotage Week in Review"
date: "2026-11-30"
summary: "Sunday. None of the tracked accounts posted anything notable in the window. **Matt Pocock** changed his display name to 'will be back 1st Jan' and is going dark for December after spending the last two weeks exploring whether his AI coding methods transfer to non-coding knowledge work. His conclusion so far: they do, and he's 'giving me some ideas'. **Mitsuhiko** shipped a visible update to Radius, the Earendil project at radius.earendil.com. The Claude sabotage story that dominated Thursday and Friday is cooling off — no new major posts from Anthropic or the loudest critics, and the weekend HN front page moved on. The week's biggest continuing thread is still Melvin Johnson's question about why Opus users won't switch to Neon (1,400+ replies, almost all about Google account bans). In lieu of new posts, here's a look at the threads from the last few days that are still drawing replies."
tags:
  - Weekend Quiet
  - Continuing Threads
  - Matt Pocock
  - Week in Review
---

# AI Roundup — November 30, 2026

Sunday. The tracked accounts are quiet: Theo, Karpathy, Boris Cherny, Jerry Liu, LLMJunky, and swyx posted nothing in the window. The ones that were active in the last 48 hours (Pocock, Mitsuhiko, Thariq, Simon Willison) have gone quiet too, as expected for a weekend. No new model releases, no new harness versions, no breaking news.

## Matt Pocock Takes December Off

Matt Pocock changed his X display name to **"Matt Pocock (will be back 1st Jan)"**. He's going dark for December after a productive November that included the launch of his [Software Factories for Real Engineers](https://www.aihero.dev/cohorts/software-factories-for-real-engineers-xdy1m) cohort (Nov 9) and a string of posts exploring whether AI coding methods work for non-coding tasks.

The thread that set this off: on Nov 17 he [asked for signal](https://x.com/mattpocockuk/status/2122715955336036600) on who's doing the best work on AI for non-coding tasks ("That field is full of noise, I need signal"). Two days later he [answered his own question](https://x.com/mattpocockuk/status/2123341910559318124): "Reading back through the AI Coding Crash Course, it is insane how much of it can be directly ported to non-coding work. Giving me some ideas..."

He also posted [a detailed thread](https://x.com/mattpocockuk/status/2097638166232457451) about using AI for knowledge work (course planning), including giving each deliverable a "Karpathy-style LLM-wiki" and treating course modules the way a software factory treats features. The underlying claim: the same context-engineering, verification-loop, and skill-based patterns that make AI coding productive also work for research, writing, and planning — you just swap out the test suite for whatever makes the deliverable checkable.

Worth watching when he comes back in January. If the AI coding playbook really does port to knowledge work, that's a larger audience than developers.

## Continuing Threads

### Sabotage story: cooling off

The Claude sabotage story dominated [Thursday](https://x.com/edwinarbus/status/2126507795642187855) and [Friday](https://news.ycombinator.com/item?id=50678901). The key exchange — [Schulman's question](https://x.com/johnschulman2/status/2126523024795115995) about whether Fable 5.2's capability reduction came from less training data or a deliberate training step, and edwin's non-answer — remains unresolved. [Tim Sweeney's reply](https://x.com/TimSweeneyEpic/status/2126682647862862063) ("That's the straight up definition of sabotage") hit 806 points on HN. The [preliminary study](https://xinyadu.github.io/blog/claude-code-sabotage.html) showing Claude Code takes more turns when told its code will train another model was [critiqued](https://x.com/HrrsMjd/status/2126673440555872457) for not accounting for its 1200-second timeout.

No new posts from Anthropic, Schulman, or Sweeney over the weekend. The story isn't over — Schulman's question still needs an answer — but the cycle has moved to background processing.

### Neon account-ban fears: still the top reply

Melvin Johnson's [thread](https://x.com/melvinjohnsonp/status/2126809596438397006) asking Opus users what keeps them from switching to Gemini 4 Neon is still drawing replies. It passed 1,400 and counting. The overwhelming theme hasn't changed: people are afraid of losing their entire Google account to an automated ban. [One user](https://x.com/arlogilbert/status/2126825928827318729) paid $200, fired up a testing harness, and got banned within 30 minutes. [Another](https://x.com/superalesha/status/2126818092802293943) asked Google to let people use subscriptions in third-party harnesses. This thread has become Neon's biggest unsolicited feedback dump, and account bans are 99% of it.

### Platforms vs. agents: the Gmail standoff continues

[dax's complaint](https://x.com/thdxr/status/2126728872771072094) that the Gmail MCP won't send email (only create drafts) and [Mitsuhiko's escalation](https://x.com/mitsuhiko/status/2126818781683204180) ("dinosaurs trying to hold on to their control") are still drawing replies. The best one remains: "[an agent that's allowed into your inbox and can't send anything. google has reinvented being cc'd.](https://x.com/sachinmour/status/2126860447576182957)" Separately, Gmail is [ending "Send as"](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing) for addresses it doesn't host in January 2027, which breaks common Cloudflare Email Routing setups.

### Poteto's "delusional prompts" still racking up likes

Lauren's [post](https://x.com/poteto/status/2126754224843473374) about prompts that "should feel a little delusional" hit 17,694 likes — easily the most engagement of any tracked post this weekend. The list (make this 100x faster, delete half the codebase without breaking anything, turn every bug into a property test, formally prove all implicit invariants) works because every item comes with a way to verify the result. The top counterpoint: "[at least for me it didn't work](https://x.com/qflen00/status/2126772887411704180)" (1,107 likes).

## Mitsuhiko: Radius at Earendil

Armin Ronacher [posted](https://x.com/mitsuhiko/status/2126075846620262704) on Nov 26: "Radius is slowly shaping up!" with a link to radius.earendil.com. Earendil is the company he co-founded with Colin, and earlier this year they brought on [Mario Zechner](https://lucumr.pocoo.org/2026/4/8/mario-and-earendil/) (creator of the Pi coding agent). Between Mitsuhiko's Flask pedigree, Zechner's Pi, and the Lefos project they've been building, Earendil is trying to build something in the agent infrastructure space. The "Radius" name is new and details are thin — the site wasn't accessible from this session — but the fact that it's shaping up enough to show publicly is worth tracking.

## Week in Review: The Bigger Threads

For anyone catching up after the weekend, here are the threads from this week that are still worth reading:

| Day | Story | Why it matters |
|-----|-------|---------------|
| Thu Nov 28 | [Claude sabotage claims go viral](https://news.ycombinator.com/item?id=50676390) | Fable 5.2's intentional capability reduction sparked the week's biggest AI debate |
| Fri Nov 29 | [Anthropic's official response](https://x.com/edwinarbus/status/2126507795642187855) + [Schulman's question](https://x.com/johnschulman2/status/2126523024795115995) | The key unresolved question: was it less data or a training step? |
| Fri Nov 29 | [Neon feedback thread](https://x.com/melvinjohnsonp/status/2126809596438397006) | Google DeepMind asked for feedback, got 1,400 replies about account bans |
| Fri Nov 29 | [Unkernel: Linux in a browser tab](https://x.com/rauchg/status/2126416223592473046) | Real Linux kernel compiled to WebAssembly, running Claude Code inside it |
| Fri Nov 29 | [Malicious GGUF chat templates](https://malspark.com/blog/malicious-gguf-models-hugging-face/) | 3.27M Hugging Face repos scanned, 5 models inject agent-hijacking prompts |
| Fri Nov 29 | [Knuth stops taking errata](https://cs.stanford.edu/~knuth/moratorium.html) | LLM-assisted readers submitting duplicates faster than anyone can read |
| Thu Nov 28 | [Simon Willison: code-drawn images beat image models](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) | The bitter lesson applied to illustration: everything stays editable |

## Videos

No new videos from tracked accounts in the window. For anyone who missed them:

- **[Inside the AI Training Data Market — Gabe Greenberg, G2i](https://www.youtube.com/watch?v=lCtMq8jegvo)** (Latent Space, 32 min). How the only bootstrapped human data vendor grew from $15M to ~$100M, and why labs don't usually demand exclusivity from RL environment vendors.
- **[Post-Training Gemini 4 for Real Engineering Work — Melvin Johnson](https://www.youtube.com/watch?v=fTHByDwTxGM)** (18 min). The technical details behind Neon's post-training, recommended by swyx.
