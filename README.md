![header](https://capsule-render.vercel.app/api?type=waving&color=7C3AED&height=180&section=header&text=Tejas%20Lamba&fontColor=ffffff&fontSize=36&fontAlignY=38&desc=backend%20%2B%20ai%20%2B%20web%20developer&descAlignY=58&descSize=16)

<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=22&duration=2500&pause=800&color=7C3AED&center=true&vCenter=true&width=520&lines=Backend%2C+AI+and+web+developer;Forward+Deployed+Engineer+%40+CallKaro;Reverse-engineering+AI+agent+runtimes;I+ship+things+that+work)](https://git.io/typing-svg)

[![Profile views](https://komarev.com/ghpvc/?username=TejasLamba2006&color=7c3aed&style=flat-square&label=profile+views)](https://github.com/TejasLamba2006)

</div>

I build web apps, backend systems, edge AI pipelines, and developer tooling. Currently a Forward Deployed Engineer intern at CallKaro AI, where I build and debug multilingual voice agents handling live calls in 20+ languages (awarded the CEO Spot Award in Nov 2026). Before that, I wrote embedded AI firmware on STM32U5 microcontrollers and real-time NPU computer vision pipelines on the STM32MP257 at STMicroelectronics, and shipped fintech backend APIs at Rudescore. Finishing a B.Tech in CSE (AI/ML specialization, class of 2027).

I care more about knowing things deeply than having a long list of logos on my profile. That said, here are the logos.

## What I work with

<div align="center">

[![TypeScript](https://skillicons.dev/icons?i=ts)](https://www.typescriptlang.org)
[![Python](https://skillicons.dev/icons?i=py)](https://python.org)
[![C++](https://skillicons.dev/icons?i=cpp)](https://isocpp.org)
[![C](https://skillicons.dev/icons?i=c)](https://en.cppreference.com/w/c)
[![Java](https://skillicons.dev/icons?i=java)](https://www.java.com)
[![Rust](https://skillicons.dev/icons?i=rust)](https://www.rust-lang.org)
[![FastAPI](https://skillicons.dev/icons?i=fastapi)](https://fastapi.tiangolo.com)
[![NodeJS](https://skillicons.dev/icons?i=nodejs)](https://nodejs.org)
[![React](https://skillicons.dev/icons?i=react)](https://react.dev)
[![Next.js](https://skillicons.dev/icons?i=nextjs)](https://nextjs.org)
[![PyTorch](https://skillicons.dev/icons?i=pytorch)](https://pytorch.org)
[![TensorFlow](https://skillicons.dev/icons?i=tensorflow)](https://www.tensorflow.org)
[![OpenCV](https://skillicons.dev/icons?i=opencv)](https://opencv.org)
[![PostgreSQL](https://skillicons.dev/icons?i=postgres)](https://www.postgresql.org)
[![Redis](https://skillicons.dev/icons?i=redis)](https://redis.io)
[![Prisma](https://skillicons.dev/icons?i=prisma)](https://www.prisma.io)
[![Docker](https://skillicons.dev/icons?i=docker)](https://www.docker.com)
[![Linux](https://skillicons.dev/icons?i=linux)](https://www.linux.org)
[![Git](https://skillicons.dev/icons?i=git)](https://git-scm.com)

</div>

## Stuff I've built

**[swarm-page-builder](https://github.com/TejasLamba2006/swarm-page-builder)** is a Claude Code skill and zero-dependency Shadow DOM engine that snapshots a live page and deploys multiplayer LLM cursors to redraw every box, border, text node, and image from a blank screen.

**[Clementine](https://github.com/TejasLamba2006/clementine)** is a zero-click radial file converter and 29-tool offline AI/media suite written in pure Rust and Win32 (`~7.5 MB` RAM, no Electron or WebView2). Runs 275 format conversions, pure-Rust `tract-onnx` background removal, and offline WinRT OCR/redaction. Won the WeMakeDevs x Wispr Flow Challenge.

**[cc-context-diet](https://github.com/TejasLamba2006/cc-context-diet)** is a Bun PE binary patcher for Claude Code (`claude.exe`) that cuts Turn-1 prompt context bloat by 89% (from 211,672 down to 22,433 tokens) across 14 MCP servers and 454 skills without deleting a single plugin. Unpacks the embedded `.bun` modules and wires in client-side `ToolSearch` and `SkillSearch`.
[![npm](https://img.shields.io/npm/dt/cc-context-diet?style=flat-square&color=7c3aed)](https://www.npmjs.com/package/cc-context-diet)

**[cc-subagent-models](https://github.com/TejasLamba2006/cc-subagent-models)** patches Claude Code's `Agent` tool to unlock arbitrary gateway model IDs (OpenCode, DeepSeek, Qwen, GLM, Gemini) and per-call context window tags (`oc/exo-free[1m]`, `deepseek-reasoner[500k]`) so non-Claude subagents stop thrashing at the 200k autocompact fallback.
[![npm](https://img.shields.io/npm/dt/cc-subagent-models?style=flat-square&color=7c3aed)](https://www.npmjs.com/package/cc-subagent-models)

**[STM32 Edge NPU Vision & MLOps](https://github.com/TejasLamba2006/tic-tac-toe-yolo)** runs real-time YOLOv8n board perception on an STM32MP257F-DK 1.35 TOPS NPU (40.4 ms INT8 latency, 0.995 mAP@0.5, 100% cell accuracy across 449 test cells), paired with a resumable 11-stage MLOps dashboard for calibration, ST Edge AI Cloud compilation, and SSH board deployment.

**[DiabetesGuard AI](https://github.com/TejasLamba2006/DiabetesGuard-AI)** is a clinical decision support system achieving 97.78% ROC-AUC with an XGBoost classifier, SHAP explainability, and a DeepSeek V3 + FAISS RAG pipeline over clinical literature.

**[Lok Sabha Tracker](https://github.com/TejasLamba2006/lok-sabha-tracker)** is a daily LLM-verified accountability docket for all 543 Indian MPs, tracking attendance, questions asked, debates, and legislative activity.

**[depdoctor](https://github.com/TejasLamba2006/depdoctor)** checks which dependencies you can safely update. Handles npm, yarn, pnpm, and bun. Semantic versioning, major version warnings, the works. I got tired of doing this by hand so I wrote a tool for it.
[![npm](https://img.shields.io/npm/dt/depdoctor?style=flat-square&color=7c3aed)](https://www.npmjs.com/package/depdoctor)

**[discord-lavalink](https://github.com/TejasLamba2006/discord-lavalink)** is a type-safe library connecting Discord.js to Lavalink audio servers. Wrote it in 2 hours because every existing option was either untyped or overengineered.

**[PokeClassifier](https://github.com/TejasLamba2006/PokeClassfier)** analyzes your face and matches you with a Pokemon. Google Cloud Vision for expression detection, Gemini for personality inference. Has Stripe integration because someone asked for premium.

**[musicxmatch-api](https://github.com/TejasLamba2006/musicxmatch-api)** is an npm wrapper for the MusixMatch API. Someone had to do it.
[![npm](https://img.shields.io/npm/dt/musicxmatch-api?style=flat-square&color=7c3aed)](https://www.npmjs.com/package/musicxmatch-api)

## Open source

194 pull requests merged across 66 public repos since November 2026, 109 of them in December (257 in total across 82 repos outside my account). [GitHub merge list](https://github.com/pulls?q=is%3Apr+is%3Apublic+author%3ATejasLamba2006+is%3Amerged).

**RAG, research, and agent runtimes (merged)**
- [LearningCircuit/local-deep-research](https://github.com/LearningCircuit/local-deep-research) (9.9k stars): 85 merged PRs across downloader egress policy, log redaction, SQLCipher, and RAG indexing. 24 open, 1 with maintainer approval.
- [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) (9.7k stars): 10 merged PRs cutting 12,279 false loop-guard errors across 964 session traces, plus Hermes gateway/cron CWD isolation, JSONL tail-read filtering, `absent_tool` learning, and Windows launcher fixes.
- [vllm-project/semantic-router](https://github.com/vllm-project/semantic-router) (7.0k stars): [PR #10303](https://github.com/vllm-project/semantic-router/pull/10303) sends `developer` messages to Mistral as `system`, so Responses requests with `instructions` no longer fail with 422.
- [microsoft/TypeChat](https://github.com/microsoft/TypeChat) (8.8k stars): [PR #542](https://github.com/microsoft/TypeChat/pull/542) kept literal `__proto__` fields in validated JSON and stripped nulls inside nested arrays.
- [deepset-ai/haystack](https://github.com/deepset-ai/haystack) (27.3k stars): Added danda (`U+0964`, `U+0965`) sentence boundary support so Hindi, Marathi, and Bengali documents split into chunks.
- [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) (62.3k stars): Fixed stale FAQ anchor links after the Enterprise-to-AMP rename.

**SDKs, CLIs, and MCP servers (merged)**
- [strands-agents/harness-sdk](https://github.com/strands-agents/harness-sdk) (9.6k stars): Bedrock throttling and connection errors now map to the SDK's own error types, `redactedContent` bytes are base64-encoded in stream event JSON, storage views reject empty keys in Python and TypeScript, and `streamAggregated` resets per-block state after malformed tool input.
- [dlt-hub/dlt](https://github.com/dlt-hub/dlt) (6.3k stars): [PR #4680](https://github.com/dlt-hub/dlt/pull/4680) preserved columns introduced in later files when opening local Arrow datasets.
- [Flagsmith/flagsmith](https://github.com/Flagsmith/flagsmith) (10.6k stars): [PR #8917](https://github.com/Flagsmith/flagsmith/pull/8917) blocked variant changes during live experiments without blocking unrelated metadata edits.
- [henrygd/beszel](https://github.com/henrygd/beszel) (28.5k stars): [PR #3001](https://github.com/henrygd/beszel/pull/3001) made the agent accept ICMP echo replies padded past the sent payload.
- [radix-ui/primitives](https://github.com/radix-ui/primitives) (19.9k stars): [PR #4332](https://github.com/radix-ui/primitives/pull/4332) kept the Popper virtual anchor after a React Activity hide and show.
- [unionai-oss/pandera](https://github.com/unionai-oss/pandera) (4.6k stars): `drop_invalid_rows` now handles multiple and combined nested columns in the Polars and Narwhals backends.
- [threlte/threlte](https://github.com/threlte/threlte) (3.4k stars): `TransformControls` drags correctly when given the `object` prop.
- [stefanzweifel/git-auto-commit-action](https://github.com/stefanzweifel/git-auto-commit-action) (2.6k stars): An uncommitted merge is kept when the job is already on the target branch.
- [django-commons/django-constance](https://github.com/django-commons/django-constance) (1.9k stars): Fixed a `MemoryBackend` deadlock when a `config_updated` receiver reads config.
- [python-social-auth/social-core](https://github.com/python-social-auth/social-core): The generated username survives when a partial pipeline resumes.
- [marimo-team/marimo](https://github.com/marimo-team/marimo) (24.1k stars): Rejected out-of-range `--port` values up front.
- [huggingface/huggingface_hub](https://github.com/huggingface/huggingface_hub) (4.2k stars): Added `diff_url` to `DiscussionWithDetails` and updated `hf discussions diff` to fetch it when inline diffs are omitted.
- [sooperset/mcp-atlassian](https://github.com/sooperset/mcp-atlassian) (6.2k stars): 3 merged PRs, including keeping Confluence macro parameters out of exported Markdown.
- [taylorwilsdon/google_workspace_mcp](https://github.com/taylorwilsdon/google_workspace_mcp) (3.7k stars): 2 merged PRs. Shared Drive files now copy into the My Drive root, and `get_gmail_thread_content` can list a thread's messages without downloading their bodies.
- [haziqahmedqasmi/PeakCut](https://github.com/haziqahmedqasmi/PeakCut) (2.4k stars): 6 merged PRs covering model discovery, download timeouts, live ingest cleanup, client IP handling, certifi CA loading, and which Gemini errors are worth a retry.
- [lestercorderomurillo/macos-tahoe-liquid-kde](https://github.com/lestercorderomurillo/macos-tahoe-liquid-kde) (421 stars): 5 merged PRs. The theme watcher's memory went from 69 MB to 28 MB, launcher search results can be dragged onto the Dock, and Docks on other screens stay still when an app opens.
- [miniflux/v2](https://github.com/miniflux/v2) (10.1k stars): The Matrix integration now logs out after each push, so the bot account stops collecting one new device per notification.
- [inducer/pudb](https://github.com/inducer/pudb) (3.3k stars): `pudb.pm()` falls back to the last unhandled exception, so it opens the debugger from `sys.excepthook` and the REPL.
- [quantizor/markdown-to-jsx](https://github.com/quantizor/markdown-to-jsx) (2.4k stars): [PR #929](https://github.com/quantizor/markdown-to-jsx/pull/929) kept text after a closing HTML tag when the next line starts another HTML block.
- [nicfit/eyeD3](https://github.com/nicfit/eyeD3) (644 stars): [PR #719](https://github.com/nicfit/eyeD3/pull/719) made the classic plugin print the copyright (`TCOP`) and encoded-by (`TENC`) frames.
- [callowayproject/bump-my-version](https://github.com/callowayproject/bump-my-version) (640 stars): [PR #480](https://github.com/callowayproject/bump-my-version/pull/480) stopped `project.version` being skipped when the serialize format changes between runs.
- [Teekeks/pyTwitchAPI](https://github.com/Teekeks/pyTwitchAPI): `SharedChatOnlyCurrent` stopped blocking every chat command outside shared chat.
- [heymrun/heym](https://github.com/heymrun/heym) (1.5k stars), [BistaDinesh03/critique](https://github.com/BistaDinesh03/critique) (20 merged PRs), [pgalko/BambooAI](https://github.com/pgalko/BambooAI).

**Apps, engines, and libraries (merged)**
- [amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness) (19.9k stars): [PR #1688](https://github.com/amosblomqvist/learnharness/pull/1688) keeps the desktop server running until a quit can no longer be cancelled, so an unsaved note can still be saved.
- [amir20/dozzle](https://github.com/amir20/dozzle) (15.2k stars): [PR #5840](https://github.com/amir20/dozzle/pull/5840) fixed relative times that rounded up too early, so 14 hours ago no longer shows as "yesterday".
- [tmuxinator/tmuxinator](https://github.com/tmuxinator/tmuxinator) (13.7k stars): [PR #1060](https://github.com/tmuxinator/tmuxinator/pull/1060) lets `stop` work on a project with an invalid window command.
- [esphome/esphome](https://github.com/esphome/esphome) (12.4k stars): [PR #24000](https://github.com/esphome/esphome/pull/24000) stopped an empty external directory from hiding a core component and breaking the build.
- [aome510/spotify-player](https://github.com/aome510/spotify-player) (7.4k stars): [PR #1134](https://github.com/aome510/spotify-player/pull/1134) reports the real volume to MPRIS. `playerctl volume` always read 1.0 before.
- [javaparser/javaparser](https://github.com/javaparser/javaparser) (6.2k stars): [PR #5305](https://github.com/javaparser/javaparser/pull/5305) keeps methods in declaration order, so the same call no longer resolves in one JVM run and fails in the next.
- [freeplane/freeplane](https://github.com/freeplane/freeplane) (4.6k stars): [PR #3105](https://github.com/freeplane/freeplane/pull/3105) removed the stray map format version from plain text exports.
- [surge-synthesizer/surge](https://github.com/surge-synthesizer/surge) (4.3k stars): [PR #8699](https://github.com/surge-synthesizer/surge/pull/8699) fixed a leak when the oscillator type changes while a note is held.
- [MakieOrg/Makie.jl](https://github.com/MakieOrg/Makie.jl) (2.8k stars): [PR #5961](https://github.com/MakieOrg/Makie.jl/pull/5961) treats `Axis` and `PolarAxis` scenes as data space instead of clip space.
- [runtypes/runtypes](https://github.com/runtypes/runtypes) (2.7k stars): [PR #515](https://github.com/runtypes/runtypes/pull/515) fixed `withConstraint` turning into `never` when written inline.
- [jmaupetit/Watson](https://github.com/jmaupetit/Watson) (2.6k stars): [PR #553](https://github.com/jmaupetit/Watson/pull/553) rejects dates like "yesterday 10:15" that were silently read as today.
- [excaliburjs/Excalibur](https://github.com/excaliburjs/Excalibur) (2.4k stars): [PR #3963](https://github.com/excaliburjs/Excalibur/pull/3963) stopped ray casts from hitting circles behind the ray.
- [prometheus/client_java](https://github.com/prometheus/client_java) (2.3k stars): [PR #2752](https://github.com/prometheus/client_java/pull/2752) made `clear()` safe while another thread calls `inc()`. Counts could vanish until the next `clear()`.
- [mxsm/rocketmq-rust](https://github.com/mxsm/rocketmq-rust) (1.6k stars), [tomasz-tomczyk/crit](https://github.com/tomasz-tomczyk/crit) (1.5k stars), [mpc-qt/mpc-qt](https://github.com/mpc-qt/mpc-qt) (1.2k stars), [openng-org/optimus-ui](https://github.com/openng-org/optimus-ui), [shish/shimmie2](https://github.com/shish/shimmie2), [ollama4j/ollama4j](https://github.com/ollama4j/ollama4j), [rasonyang/freesbc](https://github.com/rasonyang/freesbc), [contao/contao](https://github.com/contao/contao), [mondoohq/mql](https://github.com/mondoohq/mql), [collectiveaccess/providence](https://github.com/collectiveaccess/providence), [pleaseai/shunt](https://github.com/pleaseai/shunt), [desplega-ai/agent-swarm](https://github.com/desplega-ai/agent-swarm) (1.3k stars), [EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive), [manasseh-fikadu/bield](https://github.com/manasseh-fikadu/bield), [neuronsimulator/nrn](https://github.com/neuronsimulator/nrn), [3liz/lizmap-web-client](https://github.com/3liz/lizmap-web-client), [MarkUsProject/Markus](https://github.com/MarkUsProject/Markus), [ondreu/Hearth](https://github.com/ondreu/Hearth), [davidteren/mutineer](https://github.com/davidteren/mutineer), [dtcenter/METplus](https://github.com/dtcenter/METplus), and [krystianokris/aura-domu](https://github.com/krystianokris/aura-domu): one fix each.

**Open PRs**
- 184 open PRs in 142 public upstream repos as of December 31, including [Local Deep Research](https://github.com/LearningCircuit/local-deep-research) (24), [Payload](https://github.com/payloadcms/payload) (5), [LLM OpenRouter](https://github.com/simonw/llm-openrouter) (3), [Flagsmith](https://github.com/Flagsmith/flagsmith) (3), [Switch](https://github.com/sandbox-quantum/switch) (3), and [Strands Agents](https://github.com/strands-agents/harness-sdk) (2).
- Bug fixes awaiting review in [Chatbox](https://github.com/chatboxai/chatbox), [Zellij](https://github.com/zellij-org/zellij), [WezTerm](https://github.com/wezterm/wezterm), [espanso](https://github.com/espanso/espanso), [beets](https://github.com/beetbox/beets), [pendulum](https://github.com/python-pendulum/pendulum), [zarr-python](https://github.com/zarr-developers/zarr-python), and [direnv](https://github.com/direnv/direnv).
- Also open: [vLLM](https://github.com/vllm-project/vllm), [Cline](https://github.com/cline/cline), [Aider](https://github.com/Aider-AI/aider), [DSPy](https://github.com/stanfordnlp/dspy), [Backstage](https://github.com/backstage/backstage), [Serena](https://github.com/oraios/serena), and [LLM](https://github.com/simonw/llm).

**Earlier**
- [Wurst7](https://github.com/Wurst-Imperium/Wurst7) (1.4k stars): 4 merged feature and bugfix PRs.

## Minecraft stuff

I run a decent chunk of my life on Minecraft servers. These are actually running in production:

- **[StopESP](https://github.com/TejasLamba2006/StopESP)**: Server-side anti-xray and anti-ESP for Paper, Folia, and Bukkit. Hidden blocks and players never leave your server.
- **[AdminWatchdog](https://github.com/TejasLamba2006/AdminWatchdog)**: Staff monitoring. Logs admin commands, gamemode changes, creative item pulls, sends alerts to Discord.
- **[AuthMeUI](https://github.com/TejasLamba2006/AuthMeUI)**: Modern popup dialogs for AuthMe authentication. No more typing passwords in chat.
- **[ChatColor3](https://github.com/TejasLamba2006/ChatColor3)**: Hex, rainbow, gradients, custom colours for Paper 26+. Fork of ChatColor2.
- **[vanilla-core](https://github.com/TejasLamba2006/vanilla-core)**: SMP plugin for PvP balance, custom mechanics, server management. Paper/Spigot 1.21.1+.
- **[InfuseSMPReloaded](https://github.com/TejasLamba2006/InfuseSMPReloaded)**: Custom SMP core.

## Awards

- [Flip the Switch](https://lnkd.in/p/gvHtRnvP), WeMakeDevs x Switch AI (Nov 2026). Top 20 winner, Open Source Track 03.
- CallKaro AI CEO Spot Award ("Hacking Things Up", Nov 2026) for rapid voice-agent deployments and internal security engineering.
- WeMakeDevs x Wispr Flow Challenge (Oct 2026). Winner ($100 daily prize) for Clementine.
- Fintechstico V7.0, NSUT Delhi (Consilium'26). 1st place out of 3,093 registrations (Two Strands: unified payment scam and loan default risk engine).
- CodeSlayer 2k25, NIT Delhi. 1st place out of 10,562+ teams (Due Diligence Copilot on Pathway AI + FAISS).
- Smart India Hackathon. 2nd place.
- Hack For Green Bharat. Grand finale at Microsoft.

## Certifications

<details>
<summary>Click to expand</summary>

- Cybersecurity: Threat Landscape, Foundations, Security Copilot (LinkedIn Learning)
- HackerRank: JavaScript, Node.js
- IBM: Project-based learning courses

</details>

## Stats

<div align="center">

[![GitHub Stats](https://github-stats-extended.vercel.app/api?username=TejasLamba2006&show_icons=true&theme=dark&hide_border=true&title_color=7C3AED&text_color=c9d1d9&icon_color=7C3AED&count_private=true)](https://github.com/stats-organization/github-stats-extended)

[![GitHub Streak](https://streak-stats.demolab.com?user=TejasLamba2006&theme=dark&hide_border=true&ring=7C3AED&fire=7C3AED&currStreakLabel=7C3AED)](https://git.io/streak-stats)

[![Top Langs](https://github-stats-extended.vercel.app/api/top-langs/?username=TejasLamba2006&layout=compact&theme=dark&hide_border=true&title_color=7C3AED&text_color=c9d1d9&langs_count=8)](https://github.com/stats-organization/github-stats-extended)

[![Trophies](https://github-profile-trophy.vercel.app/?username=TejasLamba2006&theme=darkhub&no-bg=true&column=4&row=2)](https://github.com/ryo-ma/github-profile-trophy)

</div>

## Activity

<div align="center">

[![Activity Graph](https://github-readme-activity-graph.vercel.app/graph?username=TejasLamba2006&theme=react-dark&color=7C3AED&line=7C3AED&point=ffffff&area=true&hide_border=true)](https://github.com/ashutosh00710/github-readme-activity-graph)

</div>

## What I'm into

Open source maintenance, hackathon culture, reverse-engineering runtimes, and building tools I actually use. Lately I have been reading through AI agent runtimes and LLM tooling codebases, finding real bugs, and shipping fixes upstream. Currently exploring Rust for backend because the compiler is harsh but honest, and digging deeper into system design and database internals.

## Get in touch

<div align="center">

[![Portfolio](https://img.shields.io/badge/portfolio-tejas.is--a.dev-7c3aed?style=flat-square&logo=vercel&logoColor=white)](https://tejas.is-a.dev)
[![Email](https://img.shields.io/badge/email-tejas22feb@gmail.com-7c3aed?style=flat-square&logo=gmail&logoColor=white)](mailto:tejas22feb@gmail.com)
[![LinkedIn](https://img.shields.io/badge/linkedin-tejaslamba-7c3aed?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/tejaslamba)

</div>

---

```
$ whoami
tejas, backend + ai + web developer

$ currently
FDE intern @ CallKaro AI, building & shipping

$ status
open to backend, AI and web roles, plus freelance work
```

<div align="center">

![snake](https://raw.githubusercontent.com/TejasLamba2006/TejasLamba2006/output/github-snake-dark.svg#gh-dark-mode-only)
![snake](https://raw.githubusercontent.com/TejasLamba2006/TejasLamba2006/output/github-snake-light.svg#gh-light-mode-only)

</div>

![footer](https://capsule-render.vercel.app/api?type=waving&color=7C3AED&height=120&section=footer)
