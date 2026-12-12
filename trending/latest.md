# Trending for AI agents and tools: 2026-12-12

Auto-generated from [github.com/trending](https://github.com/trending) (daily and weekly), filtered for AI, agents, skills, MCP and automation. Open-source repos are listed first. Repos marked ⚠️ have no OSI-style licence or an unusual star spike, so check before using them. Quick-start snippets are auto-extracted from each README: read the README before running anything.

## [stablyai/orca](https://github.com/stablyai/orca)
✅ open source · TypeScript · ★ 177,427 · +19578 stars this week

**What it is:** Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

**How to start:** open the repo and follow its README.

## [Niko1221/Strata](https://github.com/Niko1221/Strata)
✅ open source · C++ · ★ 61,322 · +9831 stars this week

**What it is:** Big AI models on any consumer hardware: one-click install for Windows / Linux / Mac. Strata inference engine supports all Intel, AMD, Nvidia and Apple hardware.

**How to start:** open the repo and follow its README.

## [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)
✅ open source · n/a · ★ 139,549 · +6685 stars this week

**What it is:** A collection of DESIGN.md files analysis by popular brand design systems. Drop one into your project and let coding agents generate a matching UI.

**How to start:** open the repo and follow its README.

## [thesysdev/openui](https://github.com/thesysdev/openui)
✅ open source · TypeScript · ★ 23,051 · +5928 stars this week

**What it is:** OpenUI is a full-stack, framework-agnostic Generative UI framework built around a compact, streaming-first language. A framework-agnostic core powers first-party runtimes for React, Vue, Svelte, Angular, SwiftUI, and Jetpack Compose, and @openuidev/channels renders the same output as native, interac...

**Quick start (from its README):**
```
npx @openuidev/cli@latest create --name genui-chat-app
```

## [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
✅ open source · Python · ★ 11,238 · +3748 stars this week

**What it is:** "Another AI hacker? Let us guess — it runs nmap and writes a report."

**Quick start (from its README):**
```
curl -fsSL https://decepticon.red/install | bash
decepticon onboard   # Interactive setup wizard (provider, API key, model profile)
decepticon           # Start the core stack and drop into the terminal CLI
```

## [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored)
✅ open source · TypeScript · ★ 8,149 · +3083 stars this week

**What it is:** The all-in-one local AI studio for your desktop: chat, image and video generation and a coding agent in one free, open source app. Windows and Linux. No Docker, no terminal, no cloud required.

**How to start:** open the repo and follow its README.

## [unslothai/unsloth](https://github.com/unslothai/unsloth)
✅ open source · Python · ★ 83,605 · +2539 stars this week

**What it is:** Local UI to run and train LLMs and diffusion models. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, MiniMax-H3, Gemma 4, FLUX and more.

**Quick start (from its README):**
```
git clone https://github.com/unslothai/unsloth
cd unsloth
./install.sh --local
unsloth studio -p 8888
```

## [ArnasDon/wacrm](https://github.com/ArnasDon/wacrm)
✅ open source · TypeScript · ★ 4,498 · +1497 stars this week

**What it is:** Self-hostable CRM template for WhatsApp — shared inbox, contacts, sales pipelines, broadcasts, and no-code automations. Fork it, brand it, host it.

**How to start:** open the repo and follow its README.

## [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)
✅ open source · JavaScript · ★ 86,078 · +1418 stars today

**What it is:** A coding-agent skill for multi-phase security audits with independently verified, machine-readable findings

**Quick start (from its README):**
```
git clone https://github.com/cloudflare/security-audit-skill.git ~/src/security-audit-skill
```

## [jundot/omlx](https://github.com/jundot/omlx)
✅ open source · Python · ★ 25,565 · +1236 stars this week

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

## [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)
✅ open source · JavaScript · ★ 210,281 · +1110 stars today

**What it is:** Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote.

**Quick start (from its README):**
```
/plugin marketplace add DietrichGebert/ponytail
```

## [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)
✅ open source · Go · ★ 38,857 · +1068 stars today

**What it is:** ARTEX: AI autonomous penetration testing system. Self-hosted, model-agnostic, evidence-backed findings. Community continuation of Autumn-27/ARTEX, AGPL-3.0.

**Quick start (from its README):**
```
git clone https://github.com/BaaRai/ARTEX.git
cd ARTEX
cp .env.example .env            # set POSTGRES_PASSWORD, ARTEX_RUNNER_TOKEN (and optionally an LLM key)
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose up -d            # starts PostgreSQL, the panel and the runner
```

## [langbot-app/LangBot](https://github.com/langbot-app/LangBot)
✅ open source · Python · ★ 23,750 · +926 stars today, +3346 this week

**What it is:** AI agents that work in your chats - 让 AI 在对话里干活 / Workflow、Agent、知识库编排、插件系统 / Bots for Discord / Slack / LINE / Telegram / WeChat(企业微信, 企微智能机器人, 公众号) / 飞书 / 钉钉 / QQ / WhatsApp / Matrix e.g. Integrated with ChatGPT(GPT), DeepSeek, Dify, n8n, Langflow, Coze, Claude, Gemini, GLM, Ollama, SiliconFlow, Kimi, openclaw / hermes agent, Multica

**How to start:** open the repo and follow its README.

## [koala73/worldmonitor](https://github.com/koala73/worldmonitor)
✅ open source · TypeScript · ★ 93,380 · +608 stars today, +1372 this week

**What it is:** Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.

**Quick start (from its README):**
```
curl -fsSL https://www.worldmonitor.app/install.sh | bash
```

## [weave-os/router](https://github.com/weave-os/router)
✅ open source · Go · ★ 6,214 · +293 stars today

**What it is:** Model router for agentic systems. Routes every prompt to the right model in <50ms. Cut costs 40-70% with just an endpoint change.

**How to start:** open the repo and follow its README.

## [CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot)
✅ open source · TypeScript · ★ 15,426 · +223 stars today

**What it is:** The open, self-hostable alternative to closed AI bots. Production-ready, fully customizable, and plugs into every stack: any agent, any model, any tool.

**Quick start (from its README):**
```
cp .env.example .env
   bun install
```

## [Infisical/infisical](https://github.com/Infisical/infisical)
⚠️ licence: NOASSERTION · TypeScript · ★ 33,858 · +2684 stars this week

**What it is:** Infisical is the open-source platform for securing secrets, certificates, access, and AI Agents.

**How to start:** open the repo and follow its README.

## [mksglu/context-mode](https://github.com/mksglu/context-mode)
⚠️ licence: NOASSERTION · JavaScript · ★ 37,672 · +1273 stars today, +1630 this week

**What it is:** Free, local plugin that keeps tool output out of your coding agent's context window. Sandbox and SQLite FTS5 search, 99% fewer bytes in context. Works with Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, Copilot CLI and 4 more agents. Zero telemetry.

**Quick start (from its README):**
```
claude plugin marketplace add mksglu/context-mode
claude plugin install context-mode@context-mode
```

## [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
⚠️ licence: NOASSERTION · Python · ★ 270,988 · +336 stars today

**What it is:** The self-improving AI agent built by Nous Research. It's the only agent with a built-in learning loop — it creates skills from experience, improves them during use, nudges itself to persist knowledge, searches its own past conversations, and builds a deepening model of who you are across sessions. R...

**Quick start (from its README):**
```
hermes              # Interactive CLI — start a conversation
hermes model        # Choose your LLM provider and model
hermes tools        # Configure which tools are enabled
hermes config set   # Set individual config values
hermes config get   # Print individual config values
hermes gateway      # Start the messaging gateway (Telegram, Discord, etc.)
hermes setup        # Run the full setup wizard (configures everything at once)
hermes update       # Update to the latest version
hermes doctor       # Diagnose any issues
```

