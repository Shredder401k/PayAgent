# PayAgent 🤖

`PayAgent` gives autonomous AI agents the ability to pay for what they need — automatically, programmatically, and within enforced budget limits. When an agent hits a paywall, PayAgent intercepts the HTTP 402 response, calculates the required fee, routes a Stellar USDC micro-payment, and unblocks the request — all without human intervention.

---

## 📖 Table of Contents

- [The Problem](#-the-problem)
- [The Solution](#-the-solution)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Repository Architecture](#-repository-architecture)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Basic Usage](#basic-usage)
  - [Python SDK](#python-sdk-langchainlanggraph)
  - [Budget Guardrails](#budget-guardrails)
  - [Session Bundling](#session-bundling)
- [API Reference](#-api-reference)
- [Drips Wave: Contributor Guide](#-drips-wave-contributor-guide)
- [Code Standards](#-code-standards)
- [Roadmap](#-roadmap)
- [License](#-license)

---

## 🔥 The Problem

Autonomous AI agents are increasingly tasked with navigating the live web — scraping data, calling premium APIs, purchasing digital assets, and chaining tool calls across services. The moment they hit a paywall, the pipeline breaks.

Current agent frameworks have no native concept of payment:

- **HTTP 402 responses are unhandled.** Most HTTP clients throw or silently fail on 402 — there's no standard way to parse the payment demand and respond.
- **Agents can't hold or spend money safely.** Without spend caps, velocity limits, and invoice validation, an autonomous agent with a funded wallet is a liability.
- **Micro-payments are impractical on most networks.** Gas fees and settlement latency on most chains make sub-cent API payments economically unviable.
- **Session overhead compounds.** An agent making dozens of micro-payments per task needs payment channel logic or it will spend more on fees than on data.

---

## ✅ The Solution

PayAgent sits in the network layer of your agent stack as transparent middleware. It handles the entire 402 payment lifecycle — detection, validation, payment routing, and retry — without the agent needing to know anything about Stellar or payment channels.

```
Agent makes request
        ↓
  API returns 402
        ↓
PayAgent intercepts → validates invoice → checks budget
        ↓
  Routes USDC payment via Stellar
        ↓
  Retries original request with proof
        ↓
Agent receives data ✔
```

Stellar's sub-second finality and near-zero fees make it the only network where true micro-payment-per-request economics work at agent scale.

---

## 🚀 Key Features

### HTTP 402 Interception Engine
Middleware modules sit in the network request loop to detect, parse, and process payment demands from API gateways. Supports the draft [HTTP 402 Payment Required](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/402) spec as well as common vendor-specific payment header formats.

### Agent Budgeting and Guardrails
Programmable limits let developers enforce maximum per-request spend, per-session velocity caps, and lifetime USDC budgets for any agent instance. Attempts to exceed configured limits are blocked and logged before any transaction is submitted.

### Asynchronous Wallet Routing
Manages multi-hop path payments over Stellar to settle charges using whatever assets the agent holds natively — not just USDC. PayAgent handles the swap and delivery automatically.

### Deterministic Session Bundling
Groups repeated micro-payments under temporary cryptographic channel accounts, batching per-session charges into fewer on-chain transactions to keep execution latency and fee overhead minimal across high-frequency agent tasks.

### Cryptographic Invoice Auditing
Validates off-chain payment requests against on-chain transaction metadata before submitting payment. Ensures the agent never overpays, never double-pays, and never pays for a resource it didn't receive.

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Core SDK | Node.js, TypeScript, `@stellar/stellar-sdk` |
| Python SDK | Python, FastAPI, `stellar-sdk` (LangChain/LangGraph optimized) |
| Network Interface | Express middleware, Axios interceptors |
| State Management | SQLite (session history), Redis (active session nonces) |
| CI/CD | GitHub Actions |

---

## 📁 Repository Architecture

```text
pay-agent/
├── .github/
│   └── workflows/
│       ├── ci.yml                    # Lint, test, and build all packages
│       └── publish.yml               # Automated npm and PyPI publication on release
├── packages/
│   ├── payagent-core/                # Agnostic transaction builders and signature abstraction
│   │   ├── src/
│   │   │   ├── client.ts             # PayAgentClient class and request lifecycle
│   │   │   ├── interceptor.ts        # 402 detection and payment header parsing
│   │   │   ├── router.ts             # Stellar path payment construction and submission
│   │   │   ├── budget.ts             # Spend cap enforcement and velocity tracking
│   │   │   ├── session.ts            # Deterministic channel account management
│   │   │   └── auditor.ts            # Invoice validation against on-chain records
│   │   └── package.json
│   ├── payagent-express/             # Server-side middleware for Node.js API hosting
│   │   ├── src/
│   │   │   ├── middleware.ts          # Express request handler wrapping payagent-core
│   │   │   └── server-validator.ts   # Server-side invoice generation and verification
│   │   └── package.json
│   └── payagent-python/              # Python SDK for LangChain and LangGraph integrations
│       ├── payagent/
│       │   ├── client.py             # PayAgentClient Python implementation
│       │   ├── interceptor.py        # HTTPX/requests middleware for 402 handling
│       │   └── langchain_tool.py     # LangChain Tool wrapper for drop-in agent use
│       └── pyproject.toml
├── examples/
│   ├── node-agent/                   # Node.js agent making paid API calls
│   ├── langchain-agent/              # LangChain agent with PayAgent tool attached
│   └── server-402/                   # Example Express server issuing 402 challenges
├── CONTRIBUTING.md
└── package.json
```

---

## 💻 Getting Started

### Prerequisites

- **Node.js** `18+` and `npm` (for TypeScript/Node.js SDK)
- **Python** `3.10+` (for Python SDK)
- A funded Stellar wallet (testnet or mainnet) holding USDC

```bash
# Fund a testnet wallet via Friendbot
curl "https://friendbot.stellar.org?addr=YOUR_PUBLIC_KEY"
```

### Installation

**Node.js / TypeScript:**

```bash
npm install pay-agent
```

**Python:**

```bash
pip install payagent
```

### Basic Usage

Wrap any outbound request with `PayAgentClient`. It transparently handles 402 responses and retries the request after settling payment:

```typescript
import { PayAgentClient } from 'pay-agent';

const agent = new PayAgentClient({
  secretKey: process.env.AGENT_SECRET_KEY!,
  network: "public",
  maxSpendLimitUSDC: 10.00,          // Lifetime cap for this agent instance
  maxPerRequestUSDC: 0.05,           // Per-request ceiling
  velocityLimitPerMinute: 20,        // Max payments per minute
});

async function fetchPaidResource() {
  const response = await agent.request(
    "https://api.premium-data-provider.com/v1/analytics",
    { method: "GET" }
  );

  const data = await response.json();
  console.log("Data fetched via automated micro-payment:", data);
}
```

### Python SDK (LangChain/LangGraph)

Use the LangChain tool wrapper to give any agent access to paid resources as a native tool call:

```python
from payagent import PayAgentClient
from payagent.langchain_tool import PayAgentTool
from langchain.agents import AgentExecutor, create_openai_functions_agent

client = PayAgentClient(
    secret_key=os.environ["AGENT_SECRET_KEY"],
    network="public",
    max_spend_limit_usdc=5.00,
)

tools = [PayAgentTool(client=client)]
agent = create_openai_functions_agent(llm=llm, tools=tools, prompt=prompt)
executor = AgentExecutor(agent=agent, tools=tools)

result = executor.invoke({
    "input": "Fetch the latest analytics report from the premium data API."
})
```

### Budget Guardrails

Configure per-instance spend policies to keep autonomous agents from running up unexpected charges:

```typescript
const agent = new PayAgentClient({
  secretKey: process.env.AGENT_SECRET_KEY!,
  network: "public",
  budget: {
    maxLifetimeUSDC: 50.00,          // Total cap across all sessions
    maxPerSessionUSDC: 2.00,         // Cap per agent task run
    maxPerRequestUSDC: 0.10,         // Hard ceiling per single payment
    velocityLimitPerMinute: 30,      // Payments per minute before throttle
    onBudgetExceeded: "throw",       // "throw" | "log" | "pause"
  }
});
```

### Session Bundling

For high-frequency agent tasks, enable session bundling to group micro-payments into fewer on-chain transactions:

```typescript
const session = await agent.openSession({ ttlSeconds: 300 });

// All payments within this session are bundled under a channel account
const r1 = await session.request("https://api.data.com/endpoint-a");
const r2 = await session.request("https://api.data.com/endpoint-b");
const r3 = await session.request("https://api.data.com/endpoint-c");

// Settle the session: submits a single batched transaction
await session.close();
```

---

## 📋 API Reference

### `PayAgentClient`

| Method | Description |
|---|---|
| `new PayAgentClient(config)` | Initialize a client with wallet credentials and budget config |
| `agent.request(url, options)` | Make an HTTP request; automatically handles 402 interception and payment |
| `agent.openSession(options)` | Open a bundled payment session for high-frequency requests |
| `agent.getSpendSummary()` | Return lifetime, session, and per-minute spend metrics |
| `agent.validateInvoice(invoice)` | Manually validate a payment invoice against on-chain records |

### `PayAgentSession`

| Method | Description |
|---|---|
| `session.request(url, options)` | Make a request within the active bundled session |
| `session.close()` | Settle all bundled payments and close the channel account |
| `session.getSessionSpend()` | Return total USDC spent within the current session |

---

## 🌊 Drips Wave: Contributor Guide

PayAgent is built for the [Drips Wave Program](https://drips.wave). Tasks are cleanly separated between the core payment engine, framework-specific middleware packages, and example agent implementations — making it easy to pick up a scoped contribution regardless of your stack.

### How to Earn Points

1. **Browse the Issue Tracker:** Issues are tagged `Wave: Easy`, `Wave: Medium`, or `Wave: Advanced` with explicit point values (e.g., `[100 Points]`, `[350 Points]`).
2. **Claim Your Task:** Comment on the issue to request assignment. Hold only one active claim at a time.
3. **Build & Test:** Implement your contribution. Any new network protocol variant or payment header format must include a mock test endpoint. All changes must pass `npm test` across affected packages.
4. **Submit PR:** Link with `Closes #<issue-number>`. Points are dispatched via Drips on merge.

### Local Development Setup

```bash
# Clone the repository
git clone https://github.com/your-username/pay-agent.git
cd pay-agent

# Install all workspace dependencies
npm install

# Build all packages
npm run build

# Run the full test suite
npm test

# Run tests for a specific package
npm test --workspace=packages/payagent-core

# Start the example 402 server for local testing
cd examples/server-402 && npm start
```

### Contribution Areas

| Area | Package | Language | Difficulty |
|---|---|---|---|
| New 402 payment header format parsers | `payagent-core/interceptor.ts` | TypeScript | Easy |
| Additional budget policy modes | `payagent-core/budget.ts` | TypeScript | Easy–Medium |
| FastAPI server-side middleware | `payagent-python/` | Python | Medium |
| LangGraph agent integration | `payagent-python/` | Python | Medium |
| Session bundling optimizations | `payagent-core/session.ts` | TypeScript | Advanced |
| Path payment routing improvements | `payagent-core/router.ts` | TypeScript | Advanced |

---

## 📄 Code Standards

**Mock Test Endpoints** — every new network protocol variant or payment header format added to `payagent-core` must ship with a corresponding mock test server in `examples/server-402/` so it can be verified end-to-end in CI.

**No Silent Failures** — the interceptor must never silently swallow a 402 it can't parse. Unknown or malformed payment headers must throw a typed `PayAgentError` with a descriptive message and the raw header value attached.

**Budget Checks Before Submission** — all spend limit and velocity checks must occur before a transaction is constructed or submitted. Never build a transaction speculatively and discard it after a budget check fails.

**Formatting** — run `npm run lint` and `npm run format` before all PRs. Python contributions must pass `ruff check` and `mypy`.

---

## 🛣 Roadmap

| Phase | Scope | Status |
|---|---|---|
| **Phase 1** | Core interceptor engine, `PayAgentClient`, budget guardrails, basic Stellar USDC payment routing | 🔧 In Progress |
| **Phase 2** | Session bundling with channel accounts, invoice auditing, Express and FastAPI middleware | 📋 Planned |
| **Phase 3** | LangChain/LangGraph tool wrappers, Python SDK parity with Node.js core | 📋 Planned |
| **Phase 4** | Multi-asset payment routing (auto-swap any held asset to USDC at settlement) | 💡 Proposed |
| **Phase 5** | Agent identity registry — on-chain Soroban contract for agent wallet reputation and spend history | 💡 Proposed |

---

## ⚖️ License

Distributed under the MIT License. See [`LICENSE`](./LICENSE) for full terms.

---

<div align="center">

Built with ❤️ for the agentic web · Participating in the [Drips Wave Program](https://drips.wave)

</div>
