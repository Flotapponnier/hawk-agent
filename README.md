# Hawk Agent 🦅

**Crypto Intelligence Agent powered by Mobula APIs via OpenClaw + Claude Code**

Hawk Agent is a Telegram/Discord bot that provides real-time crypto data through natural language. Built on top of OpenClaw and Claude Code, it leverages Mobula's APIs for wallet analytics, market data, and token information.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

## Features

- 💼 **Wallet Analytics**: Get portfolio data, transaction history, PnL tracking via Mobula
- 📊 **Market Data**: Real-time prices, top gainers/losers, trending tokens
- 🪙 **Token Info**: Detailed token metrics, holders, liquidity
- 🔄 **Multi-chain**: Support for Ethereum, BSC, Polygon, Arbitrum, and more
- 💬 **Natural Language**: Ask questions in plain English on Telegram/Discord
- 🤖 **Autonomous**: Claude Code handles complex multi-step queries
- 📈 **Real-time**: Streaming responses via OpenClaw

## Architecture

```
User (Telegram/Discord)
    ↓
OpenClaw (multi-channel messaging gateway)
    ↓
Hawk Skill (this repo - crypto intelligence)
    ↓
Claude Code Backend API (:18795)
    ↓
Claude Code CLI (autonomous agent with tools)
    ↓
Mobula APIs (wallet, market, token data)
```

Built on [openclaw-claude-code-skill](https://github.com/Enderfga/openclaw-claude-code-skill) - a robust wrapper that turns Claude Code into a programmable API for AI agents.

## Quick Start

### Prerequisites

- Node.js 18+
- OpenClaw installed ([openclaw.ai](https://openclaw.ai))
- Claude Code CLI ([code.claude.com](https://code.claude.com))
- Mobula API Key ([mobula.io](https://mobula.io))
- Anthropic API Key

---

### Installation

```bash
# 1. Clone the repo
git clone https://github.com/Flotapponnier/hawk-agent.git
cd hawk-agent

# 2. Install backend dependencies
cd backend
npm install
npm run build

# 3. Set environment variables
export ANTHROPIC_API_KEY="your-claude-api-key"
export MOBULA_API_KEY="your-mobula-api-key"

# 4. Start the backend server (daemon mode)
./start.sh --daemon

# 5. Install frontend CLI
cd ..
npm install
npm run build
npm link  # Makes claude-code-skill globally available

# 6. Link to OpenClaw skills directory
ln -s $(pwd) ~/.openclaw/skills/hawk
```

### Usage via Telegram/Discord

Once installed and OpenClaw is configured with Telegram/Discord, interact naturally:

```
User: "Get portfolio for vitalik.eth"

Hawk: "Vitalik's portfolio: $1.2M

       Top holdings:
       - ETH: 60% ($720K)
       - USDC: 20% ($240K)
       - DAI: 15% ($180K)"

User: "What's the price of ETH?"

Hawk: "ETH: $3,245.67
       24h: +2.3% ($75.23)
       Volume: $15.2B"

User: "Show me top gainers"

Hawk: "Top gainers (24h):
       1. TOKEN1: +45.2%
       2. TOKEN2: +32.8%
       3. TOKEN3: +28.5%"
```

---

## 📚 Advanced Workflows

### Effort & Plan Mode
Save tokens and time by using the right effort level and asking Claude to plan first.

```bash
# Low effort for quick linting/formatting
claude-code-skill session-send myproject "Fix lint errors" --effort low

# Create a plan before executing (great for complex features)
claude-code-skill session-send myproject "Add Redis rate limiting" --plan
```

### Multi-Model Support 🌐
Want to run the Claude Code tool-loop with a different model? You can override the model and base URL:

```bash
# Use Gemini 2.0 Flash via an OpenAI-compatible proxy
claude-code-skill session-start gemini-task -d ~/project \
  --model gemini-2.0-flash \
  --base-url http://127.0.0.1:8082
```

### Branching & Model Switching
Fork an active session to try an experimental approach, or switch to a cheaper model once the hard architecture work is done.

```bash
# Fork 'main' into 'experiment' and switch to a cheaper model
claude-code-skill session-branch main experiment --model sonnet --effort low
```

### Webhooks (Event Hooks)
Perfect for CI/CD or agent orchestrators. Register URLs to be hit when events happen.

```bash
claude-code-skill session-hooks myproject \
  --on-tool-error http://localhost:8080/webhook \
  --on-stop http://localhost:8080/webhook
```

### NDJSON for Automation
If your agent needs to parse Claude Code's output programmatically, use `--ndjson`.

```bash
claude-code-skill session-send myproject "Run tests" --stream --ndjson

# {"type":"tool_use","tool":"Bash","input":"npm test"}
# {"type":"tool_result"}
# {"type":"done","text":"All tests pass.","stop_reason":"end_turn"}
```

---

## 🛣️ Roadmap

### ✅ Completed (v1.2 & v1.3)
- [x] Dedicated Express backend to bypass OS `ARG_MAX` limits via `stream-json`.
- [x] Graceful Shutdowns (SIGTERM handling to prevent zombie processes).
- [x] Effort control (`low`/`medium`/`high`/`max`/`auto`) & Ultrathink.
- [x] Session cost tracking with token/price breakdown (`session-cost`).
- [x] Session branching (`session-branch`) — fork + model/effort change in one step.
- [x] Hook system (`session-hooks`) — webhook callbacks for automation.
- [x] Model alias resolution & custom model overrides (`--model-overrides`).
- [x] Auto-resume stopped sessions (`--auto-resume`).
- [x] NDJSON streaming output.

### 🔜 Future
- [ ] MCP elicitation support (needs human-in-the-loop, currently not useful for headless agents).
- [ ] Direct Docker container isolation per session.

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! If you're building agentic workflows on top of this, let us know.

## 📄 License
MIT
