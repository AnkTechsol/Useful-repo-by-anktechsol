# Trending for AI agents and tools: 2026-12-08

Auto-generated from [github.com/trending](https://github.com/trending) (daily and weekly), filtered for AI, agents, skills, MCP and automation. Open-source repos are listed first. Repos marked ⚠️ have no OSI-style licence or an unusual star spike, so check before using them. Quick-start snippets are auto-extracted from each README: read the README before running anything.

## [stablyai/orca](https://github.com/stablyai/orca)
✅ open source · TypeScript · ★ 165,634 · +15894 stars this week

**What it is:** Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

**How to start:** open the repo and follow its README.

## [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)
✅ open source · n/a · ★ 137,259 · +6680 stars this week

**What it is:** A collection of DESIGN.md files analysis by popular brand design systems. Drop one into your project and let coding agents generate a matching UI.

**How to start:** open the repo and follow its README.

## [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)
✅ open source · HTML · ★ 80,682 · +4403 stars this week

**What it is:** Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 54 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop.

**Full guide (use cases + how to):** [guides/cathrynlavery--diagram-design.md](guides/cathrynlavery--diagram-design.md)

**Quick start (from its README):**
```
npx skills add cathrynlavery/diagram-design
```

## [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
✅ open source · Python · ★ 82,227 · +3959 stars this week

**What it is:** The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.

**How to start:** open the repo and follow its README.

## [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)
✅ open source · Python · ★ 23,249 · +3834 stars this week

**What it is:** AutoClip｜The open-source OpusClip alternative — local-first AI clipping & MCP server, zero subscriptions. 一个链接，一键出片。开源 AI 视频剪辑桌面工具，将播客、访谈、课程等长视频自动剪成短视频，生成字幕、封面和发布文案，适配抖音、小红书、TikTok、Reels 与 YouTube Shorts。

**How to start:** open the repo and follow its README.

## [RinDig/icm-architect](https://github.com/RinDig/icm-architect)
✅ open source · Python · ★ 9,689 · +1704 stars today

**What it is:** Agent skill: design any process, idea, or problem into an ICM workspace (folder structure as agent architecture), or restructure an existing folder into one

**How to start:** open the repo and follow its README.

## [thesysdev/openui](https://github.com/thesysdev/openui)
✅ open source · TypeScript · ★ 21,233 · +1182 stars today

**What it is:** OpenUI is a full-stack, framework-agnostic Generative UI framework built around a compact, streaming-first language. A framework-agnostic core powers first-party runtimes for React, Vue, Svelte, Angular, SwiftUI, and Jetpack Compose, and @openuidev/channels renders the same output as native, interac...

**Quick start (from its README):**
```
npx @openuidev/cli@latest create --name genui-chat-app
```

## [jundot/omlx](https://github.com/jundot/omlx)
✅ open source · Python · ★ 25,115 · +867 stars this week

**What it is:** LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar

**Quick start (from its README):**
```
Requires macOS 15.0+ (Sequoia), Python 3.11–3.13, and Apple Silicon (M1/M2/M3/M4/M5).

> **Note on native custom kernels:** GLM-5.2, MiniMax M3, and Qwen3.5 need them.
> Without them those families silently fall back to much slower generic paths --
> for GLM-5.2 the fused DSA prefill is roughly 30x faster with the kernels
> (measured 845 vs ~29 tok/s on an M3 Ultra), and the fallback also uses more
> memory (#2137). `make install` builds them and checks that each one loads. That
> needs full Xcode with the Metal toolchain (`xcodebuild -downloadComponent
> MetalToolchain`); Command Line Tools alone do not provide it (`xcrun: error:
> unable to find utility "metal"`). Without Xcode, use the official DMG, which
```

## [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
✅ open source · Python · ★ 8,962 · +713 stars today

**What it is:** "Another AI hacker? Let us guess — it runs nmap and writes a report."

**Quick start (from its README):**
```
curl -fsSL https://decepticon.red/install | bash
decepticon onboard   # Interactive setup wizard (provider, API key, model profile)
decepticon           # Start the core stack and drop into the terminal CLI
```

## [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI)
✅ open source · JavaScript · ★ 32,587 · +576 stars today

**What it is:** Make Any Website your CLI & automate your logged-in Chrome for AI agents (Claude Code, Cursor, MCP). 170+ built-in site adapters + general browser primitives.

**Quick start (from its README):**
```
node --version
npm install -g @jackwener/opencli
```

## [unslothai/unsloth](https://github.com/unslothai/unsloth)
✅ open source · Python · ★ 82,386 · +464 stars today

**What it is:** Local UI to run and train LLMs and diffusion models. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, MiniMax-H3, Gemma 4, FLUX and more.

**Quick start (from its README):**
```
git clone https://github.com/unslothai/unsloth
cd unsloth
./install.sh --local
unsloth studio -p 8888
```

## [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)
✅ open source · TypeScript · ★ 62,048 · +400 stars today

**What it is:** Chrome DevTools for agents (chrome-devtools-mcp) lets your coding agent (such as Antigravity, Claude, Cursor or Copilot) control and inspect a live Chrome browser. It is available as a Model-Context-Protocol (MCP) server and as a [CLI][cli]. Both give your AI coding assistant access to the full powe...

**Quick start (from its README):**
```
"args": ["-y", "chrome-devtools-mcp@latest", "--no-usage-statistics"]
```

## [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch)
✅ open source · Python · ★ 82,200 · +219 stars today

**What it is:** Learn AI Engineering! Learn it. Build it. Ship it for others.

**How to start:** open the repo and follow its README.

## [ruvnet/ruflo](https://github.com/ruvnet/ruflo)
✅ open source · TypeScript · ★ 83,229 · +135 stars today

**What it is:** 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate autonomous workflows, and build conversational AI systems. Features adaptive memory, self-learning intelligence, federation, vector RAG integration, and native Claude Code / Codex / Hermes and many more Integrated

**Quick start (from its README):**
```
**All platforms (including native Windows PowerShell / cmd):**
```

## [kunkundi/crossdesk](https://github.com/kunkundi/crossdesk)
⚠️ licence: NOASSERTION · C++ · ★ 12,673 · +2738 stars this week

**What it is:** A lightweight, cross-platform remote desktop software with support for Web Client access | 一款支持 Web 客户端访问的轻量级跨平台远程桌面软件。

**Quick start (from its README):**
```
npm install -g @chunkdash/crossdesk-cli@latest
crossdesk-cli doctor --json
crossdesk-cli 123456789
```

## [Infisical/infisical](https://github.com/Infisical/infisical)
⚠️ licence: NOASSERTION · TypeScript · ★ 33,306 · +1977 stars this week

**What it is:** Infisical is the open-source platform for securing secrets, certificates, access, and AI Agents.

**How to start:** open the repo and follow its README.

## [cursor/plugins](https://github.com/cursor/plugins)
⚠️ licence: NONE · TypeScript · ★ 22,485 · +1750 stars this week

**What it is:** Cursor plugin specification and official plugins

**How to start:** open the repo and follow its README.

