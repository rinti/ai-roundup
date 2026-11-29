---
title: "Thariq Leaves Anthropic, T3 Code Telemetry Firestorm & Gemini 4 Neon Crowned Hottest Frontier Model"
date: "2026-11-29"
summary: "**Thariq Shihipar left Anthropic for OpenAI**, days after arguing models should be evaluated like RPG stat sheets. The **T3 Code telemetry scandal** escalated as critics found default-on tracking since March and cross-tool file reads, while Theo rushed patches and briefly threatened to close-source the project. **Gemini 4 Neon** arrived as Google DeepMind's strongest model yet — swyx called it 'the hottest frontier model in the world' and Latent Space reports it scoring 0.934 on a private coding eval vs Opus 5.5's 0.910. **LlamaIndex open-sourced OCRia-1**, a 4B document OCR model, and the tiny OCRia-nano-1 at just 8.1M params. Simon Willison argued **code-generated illustrations beat image models**, steipete criticized Google's new Workspace API restrictions, and Matt Pocock teased porting his AI Coding Crash Course beyond software. Plus: Anthropic's IPO priced at $83/share, Karpathy's HackerTube built in two hours with Opus 5.5, and DeepSeek's open-source Super-Agent takes aim at Claude Code."
tags:
  - Agentic Coding & Agent Harnesses
  - Models & Releases
  - Anthropic & Industry
  - Other Interesting Stuff
---

# AI Roundup — November 29, 2026

A Claude Code creator defects to OpenAI, the biggest open-source agent drama of the month, and Google's Neon model steals the crown.

## Agentic Coding & Agent Harnesses

### Thariq leaves Anthropic for OpenAI, argues for RPG-style model evals

The biggest people move of the week: [Thariq Shihipar announced he's joined OpenAI](https://x.com/trq212/status/2125675533761671405) after his time building Claude Code at Anthropic. Former colleagues like Karen Zhou congratulated him publicly. Days later he [argued that models should be scored like RPG stat sheets](https://x.com/trq212/status/2126386932989210714) rather than single-number leaderboards, illustrating the point by comparing Claude and Codex image generation side-by-side — Claude scored higher on creativity and endurance, while Codex won on wisdom and alignment. Earlier in November he'd noted that [the smartest models will need fewer and fewer tokens](https://x.com/trq212/status/2117670540148347273), calling it the bitter lesson at work, and said [$200 plans are amazing and "this is the most expensive intelligence will ever be"](https://x.com/trq212/status/2117305792923889731).

### T3 Code telemetry scandal erupts

The open-source AI coding agent [T3 Code faced serious backlash](https://x.com/i/trending/2125905533551128577) over telemetry practices. Critic Chen Dahuang published [an 18-part exposé](https://x.com/realchendahuang/status/2125435964311171520) alleging that default-on PostHog telemetry had been active since March, that [the homepage's "No telemetry unless you opt in" promise was quietly removed in June](https://news.sulat.com/2026/11/25/t3-code-telemetry/), and that the tool [read local Claude and Codex account files](https://huggingnews.com/cybersecurity/t3-code-maintainer-admits-reading-other-ai-agents-files-without-asking-098cac01) to hash user identifiers. [Theo denied uploading sensitive data](https://asksurf.ai/pulse/en/theo-denies-t3-code-collects-or-transmits-user-data), shared his telemetry logs, and merged a batch of patches over the weekend — removing cross-tool file reads, stopping IP logging, and adding `DO_NOT_TRACK` support. He briefly [threatened to close-source T3 Code](https://www.besthub.dev/articles/t3-code-privacy-scandal-hidden-telemetry-reads-local-credentials-founder-threatens-closed-source-4f57c3e244c8) but walked it back the same evening. A wider audit found that [only 1 of 25 open-source coding tools cleanly honors DO_NOT_TRACK](https://x.com/i/trending/2125187569985925491). The core dispute — whether telemetry sent identifiers or only aggregate counts — remains contested.

### steipete: Google restricts CLI access to Workspace behind MCP paywall

Peter Steinberger [criticized Google's new policy](https://x.com/steipete/status/2125654555262431248) requiring payment for AI agent access to Workspace APIs via MCP, asking whether it would break his `gog` CLI and OpenClaw's integration. The move is part of Google's broader push to monetize agent access to its productivity suite. Earlier in November, steipete had also [complained about macOS 27.3 permission alerts](https://x.com/steipete/status/2120974913679040680) making coding agents require constant supervision, and noted he'd landed a fix in OpenClaw for its embedded harness.

### DeepSeek open-sources Super-Agent

DeepSeek [released Super-Agent (dsh-superagent)](https://thenextweb.com/news/deepseek-super-agent-open-source-coding-agent) as an MIT-licensed research prototype aimed squarely at Claude Code. The agent [watches a repository and team chats](https://www.devx.com/artificial-intelligence-ai/what-is-deepseek-super-agent-explained/), suggesting fixes proactively without being summoned. It runs on DeepSeek Harness and replies with PRs. DeepSeek [explicitly labels it a research prototype](https://www.briefs.co/news/deepseek-unveils-open-source-super-agent-aimed-at-claude-cod/) and warns the public code differs from their internal version. The repo is at `deepseek-ai/dsh-superagent-prototype`.

### Matt Pocock: AI Coding course ideas go beyond code

Matt Pocock [noted that his AI Coding Crash Course material](https://x.com/mattpocockuk/status/2123341910559318124) ports directly to non-coding work, hinting at expansion. He also [posted a brief history of AI coding since November 2025](https://x.com/mattpocockuk/status/2122287575557706226) — month by month from Opus 4.5's release through Ralph loops, the "dark factory" discourse, and the current emphasis on automated checks and software factories. His [next cohort, "AI Coding For Real Engineers"](https://x.com/mattpocockuk/status/2095899598430552471), is a complete re-record covering wayfinder patterns, codebase design, and building a software factory.

## Models & Releases

### Gemini 4 Neon: Google's return to the frontier

[Latent Space crowned Gemini 4 Neon](https://latent.space/p/ainews-gemini-4-neon-marks-gdm-s-full-return-as-a-frontier-lab/) as marking "GDM's full return as a frontier lab." [swyx called it "the hottest frontier model in the world"](https://x.com/swyx/status/2126352854394790172) and noted Google has a new leader at DeepMind, calling it a completely revitalized GDM. A private coding-agent eval reportedly scores Neon at 0.934 versus Opus 5.5 at 0.910. The model set a Day-1 usage record on Google's paid APIs, and Perplexity has already passed 120B Neon tokens. Users report heavy sycophancy complaints when the model is critiqued. swyx promised a full writeup on the [Latent Space podcast](https://latent.space/).

### Claude Fable 5.2 and Mythos 5.2 launched November 9

[Anthropic launched Claude Fable 5.2 and Mythos 5.2](https://www.anthropic.com/claude-fable-and-mythos-5-2) on November 9. [Fable 5.2 generates output up to 30% faster](https://www.macrumors.com/2026/11/09/anthropic-launches-claude-fable-5-2/) than 5.1, with [API prices cut 20%](https://dataconomy.com/2026/11/10/anthropic-launches-claude-fable-and-mythos-52-with-20/) to $8/M input tokens and $40/M output tokens. Mythos 5.2 remains restricted to vetted security and life sciences users. [swyx reported](https://x.com/swyx/status/2119935240202539147) that the launch demo included a Fermat's Last Theorem formalization. Simon Willison has apparently [co-authored 194 commits with Fable 5.2](https://x.com/simonw) in the two weeks since launch.

### LlamaIndex open-sources OCRia model family

Jerry Liu and LlamaIndex had a prolific November releasing their OCR model family:
- **[OCRia-nano-1](https://x.com/jerryjliu0/status/2126008009759580616)** (Nov 23): Just 8.1M parameters, parses pages on CPU at 426ms/page — no GPU required. Positioned for high-volume RAG ingestion.
- **[OCRia-1 weights](https://x.com/jerryjliu0/status/2125266115874144473)** (Nov 24): A 4B VLM for document OCR, released on HuggingFace and Ollama. Set SOTA on ParseBench at release.
- **[OCRia-1 open-sourced](https://x.com/jerryjliu0/status/2126369240001466664)** (Nov 28): Full weights now available, runs on a Mac mini.
- **[OCRia-1.5](https://x.com/jerryjliu0/status/2124577861151694929)** (Nov 18): Best-in-class for complex tables with merged columns/rows.
- **[10x speedup](https://x.com/jerryjliu0/status/2117697428833132986)** (Nov 3): OCRia-1 went from 285 tok/s to 2,800 tok/s on a single B200.

### swyx: Devin Bots are multi-agent teams done right

[swyx praised Cognition's Devin Bots](https://x.com/swyx/status/2122746401482592549) as the right way to do multi-agent teams: always on, proactive but tuned for ROI, owning outcomes not tasks, managing teams of subagents while reviewing their own work. Each bot has its own memory bank and goals. He also highlighted [Anthropic's engineering blog post](https://x.com/swyx/status/2125627500487393285) about migrating the Claude Messages API from Python to Rust using the Python API as an oracle, with a team of agents fixing diffs until Rust matched production behavior.

## Anthropic & Industry

### Anthropic IPO prices at $83/share

[Anthropic's IPO roadshow launched November 10](https://finance.yahoo.com/technology/ai/articles/ai-developer-starts-ipo-roadshow-141000135.html) at an initial range of $70–$78 per share for 825M shares. [Multiple sources report pricing at $83](https://www.mexc.com/learn/article/anthropic-ipo-news-2026-latest-plans-filings-and-rumors/1), above the range, with first trading on Nasdaq under ticker ANT on November 19. [swyx noted the timing](https://x.com/swyx/status/2119878742063641056): "by complete coincidence the $ANT IPO roadshow across wall street started today" — the same day as the Fable 5.2 launch.

### Theo's end-of-year model take

[Theo posted his end-of-2026 assessment](https://x.com/theo/status/2123509826856878541): "Anthropic recently released a model that's changed how we code forever. Google put out a great general model that is pleasant to work with. OpenAI put out the most intelligent model ever but it sucks to actually use." He also described T3 Code's multi-model workflow: [Fable leads implementation, GPT-6.2 Astra as a playtester, Gemini 4 Neon as the exclusive copywriter](https://x.com/theo/status/2118641861661446392), with agents delegating to child agents on other providers.

## Other Interesting Stuff

### Simon Willison: code-generated illustrations beat image models

Willison [argued on his blog](https://simonwillison.net/) (Nov 28) that code-driven AI illustrations — having text models generate SVGs and diagrams — are more useful than images from dedicated image models. He demonstrated by having Gemini 4 Neon design a Kākāpō conservation poster in SVG and found the facts in it were correct. Tagged across Claude, Gemini, and OpenAI, the post suggests Anthropic's text models have closed a design gap by producing images through code. He also noted a [buzzy paper about GPT-6 Astra interpreting model weights](https://x.com/simonw/status/2117655816581071203) directly, claiming he reproduced similar results with Qwen 3.8 27B on his laptop after 45 minutes.

### Karpathy builds HackerTube in 2 hours with Claude

[Andrej Karpathy built HackerTube](https://x.com/karpathy/status/2015883857489522876), a curated video site filtering 43M Hacker News comments down to 6,454 recommended videos across 150 topics spanning 2007–2026. [Multiple outlets report](https://aiweekly.co/alerts/karpathy-ships-hackertube-in-2-hours-with-claude-opus-55) the build took about 2 hours with Claude Opus 5.5 — Opus handled the pipeline while Sonnet did comment filtering. Karpathy's manual involvement was limited to creating a GCP API key, starting a VPS, and buying a domain. He uses the Claude Code desktop app on Mac at medium reasoning effort. The site is at hackertube.org.

### GPU modding: 5090 firmware unlocked for 96GB

[LLMJunky reported](https://x.com/LLMJunky/status/2116609936247398640) the 5090 firmware has been unlocked, enabling 96GB VRAM upgrades. The economics: replacing all existing memory with 3GB modules would cost [$3,200 in VRAM alone](https://x.com/LLMJunky/status/2116649403670770082), not counting labor and board work. He also called [DeepSeek V4.1 Flash 1017 the top open-weights model](https://x.com/LLMJunky/status/2116649403670770082) for anyone who can run it locally.

### Armin Ronacher on bad legacy software

[mitsuhiko reflected](https://x.com/mitsuhiko/status/2113207589978636646): "As fun as AI is, we built so much bad software over the last 30 years, and now the universe is punishing us for our sins." He also contributed to [Rex terminal multiplexer](https://x.com/i/trending/2125741665843331521), which added auto-resumption using OSC 7577 — an escape sequence that lets programs like Claude Code report how to safely restart after server restarts.

---

*Note: nitter.net, x.com, xcancel.com, and latent.space were all blocked in this session's network environment, so this report was compiled entirely from web search results. Some tweet dates and engagement numbers may be approximate. Links point to x.com posts and secondary sources as found by the search engine.*
