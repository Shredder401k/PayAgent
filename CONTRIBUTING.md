# Contributing to PayAgent 🤖

Thank you for your interest in contributing to `PayAgent`! This project is actively participating in the **Drips Wave Program** — a structured, sprint-based open-source initiative where every merged contribution earns you real on-chain rewards.

This guide covers everything you need to contribute across PayAgent's multi-language stack — whether you work in TypeScript (core SDK and Express middleware), Python (LangChain/LangGraph integrations), or general API and network protocol tooling.

---

## 📖 Table of Contents

- [Code of Conduct](#-code-of-conduct)
- [How the Drips Wave Program Works](#-how-the-drips-wave-program-works)
- [Prerequisites](#-prerequisites)
- [Local Development Setup](#-local-development-setup)
- [Repository Structure](#-repository-structure)
- [Contribution Workflow](#-contribution-workflow)
- [Contribution Areas](#-contribution-areas)
- [Package Guidelines](#-package-guidelines)
- [Code Standards](#-code-standards)
- [Testing](#-testing)
- [Submitting a Pull Request](#-submitting-a-pull-request)
- [Review Process](#-review-process)

---

## 🤝 Code of Conduct

All contributors are expected to engage respectfully and constructively. We are committed to maintaining a welcoming environment for developers across TypeScript, Python, and Stellar ecosystem backgrounds. Harassment, discrimination, or bad-faith behavior of any kind will not be tolerated.

---

## 🌊 How the Drips Wave Program Works

`PayAgent` uses the Drips Wave Program to reward open-source contributors. Here's how it works:

1. Issues are created and tagged with a difficulty label and an explicit point value:
   - `Wave: Easy` — typically `50–150 Points`
   - `Wave: Medium` — typically `150–350 Points`
   - `Wave: Advanced` — typically `350–700 Points`

2. You claim an issue, implement the spec, and open a PR.
3. Once your PR is reviewed, approved, and merged by a maintainer, your point allocation is pushed to your Drips account automatically.

> **Important:** Please hold only **one active issue claim at a time**. This ensures fair distribution across all contributors.

---

## 🛠 Prerequisites

PayAgent is a multi-language project. Install only what's relevant to the area you're contributing to.

**For TypeScript contributions (`payagent-core`, `payagent-express`):**

- **Node.js** `18+` and `npm`
- Familiarity with TypeScript, async/await, and HTTP middleware patterns
- Basic knowledge of the Stellar network and `@stellar/stellar-sdk`

**For Python contributions (`payagent-python`):**

- **Python** `3.10+` and `pip`
- Familiarity with `httpx` or `requests` and async Python
- Basic familiarity with LangChain or LangGraph (for agent tool contributions)

**For all contributors:**

- **Git**
- A funded Stellar **testnet** keypair for running integration tests — generate one at [Stellar Laboratory](https://laboratory.stellar.org/) and fund it via [Friendbot](https://friendbot.stellar.org)

---

## 💻 Local Development Setup

### Full Workspace Setup

```bash
# 1. Fork the repository on GitHub, then clone your fork
git clone https://github.com/YOUR_USERNAME/pay-agent.git
cd pay-agent

# 2. Install all Node.js workspace dependencies
npm install

# 3. Build all packages
npm run build

# 4. Run the full test suite
npm test
```

### TypeScript Packages Only

```bash
# Build and test a specific package
npm run build --workspace=packages/payagent-core
npm test --workspace=packages/payagent-core
```

### Python SDK Only

```bash
cd packages/payagent-python

# Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# Install dependencies including dev extras
pip install -e ".[dev]"

# Run tests
pytest

# Run linting
ruff check .
mypy payagent/
```

### Running the Example 402 Server

The example server simulates a paywall API endpoint and is essential for local end-to-end testing:

```bash
cd examples/server-402
npm install
npm start
# Server runs at http://localhost:3402
```

With the server running, test the core interceptor against it:

```bash
cd examples/node-agent
npm install
npm start
```

---

## 📁 Repository Structure

```text
pay-agent/
├── packages/
│   ├── payagent-core/              # Core SDK — transaction builders, interceptor, budget, session
│   │   └── src/
│   │       ├── client.ts           # PayAgentClient class and request lifecycle
│   │       ├── interceptor.ts      # 402 detection and payment header parsing
│   │       ├── router.ts           # Stellar path payment construction and submission
│   │       ├── budget.ts           # Spend cap enforcement and velocity tracking
│   │       ├── session.ts          # Deterministic channel account management
│   │       └── auditor.ts          # Invoice validation against on-chain records
│   ├── payagent-express/           # Express middleware wrapping payagent-core
│   └── payagent-python/            # Python SDK for LangChain and LangGraph integrations
│       └── payagent/
│           ├── client.py           # PayAgentClient Python implementation
│           ├── interceptor.py      # HTTPX/requests middleware for 402 handling
│           └── langchain_tool.py   # LangChain Tool wrapper for drop-in agent use
├── examples/
│   ├── node-agent/                 # Node.js agent making paid API calls end-to-end
│   ├── langchain-agent/            # LangChain agent with PayAgent tool attached
│   └── server-402/                 # Mock Express server issuing 402 payment challenges
└── CONTRIBUTING.md
```

Each package is independently contributable. You do not need to understand the full stack to make a meaningful contribution.

---

## 🔄 Contribution Workflow

### 1. Find and Claim an Issue

Browse the [Issue Tracker](https://github.com/your-username/pay-agent/issues) and filter by `Wave: Easy`, `Wave: Medium`, or `Wave: Advanced`. Read the full issue description carefully — each includes a technical specification you must follow.

Comment on the issue:

```
I'd like to work on this. Claiming it now.
```

Wait for a maintainer to assign it to you before starting work.

### 2. Create a Feature Branch

```bash
git checkout -b feat/your-feature-name
# or for fixes:
git checkout -b fix/issue-description
```

### 3. Implement and Test

Follow the spec in the issue. Refer to the [Package Guidelines](#-package-guidelines) and [Code Standards](#-code-standards) sections below before writing any code.

### 4. Verify All Checks Pass

**TypeScript:**
```bash
npm test --workspace=packages/<your-package>
npm run lint
npm run format -- --check
```

**Python:**
```bash
pytest
ruff check .
mypy payagent/
```

All checks must pass cleanly before you open a PR.

### 5. Commit and Push

Use the conventional commits format:

```bash
git add .
git commit -m "feat(core): add X-Payment-Required header format parser"
git push origin feat/your-feature-name
```

### 6. Open a Pull Request

Open a PR from your fork to `main`. Fill out the PR template and include `Closes #<issue-number>` in the description.

---

## 🔧 Contribution Areas

| Area | Package | Language | Difficulty |
|---|---|---|---|
| New 402 payment header format parsers | `payagent-core/interceptor.ts` | TypeScript | Easy |
| Mock test server endpoints for new header formats | `examples/server-402/` | TypeScript | Easy |
| Additional budget policy enforcement modes | `payagent-core/budget.ts` | TypeScript | Easy–Medium |
| FastAPI server-side middleware | `payagent-python/` | Python | Medium |
| LangGraph agent integration and tool wrapper | `payagent-python/` | Python | Medium |
| Invoice auditing edge cases | `payagent-core/auditor.ts` | TypeScript | Medium |
| Session bundling optimizations | `payagent-core/session.ts` | TypeScript | Advanced |
| Multi-asset path payment routing | `payagent-core/router.ts` | TypeScript | Advanced |
| Example agent scripts | `examples/` | TypeScript / Python | Easy |

---

## 📦 Package Guidelines

### Mock Test Endpoints Are Mandatory for New Protocol Variants

Any new payment header format or 402 response variant added to `payagent-core/interceptor.ts` **must** ship with a corresponding mock endpoint in `examples/server-402/`. This is how the interceptor is tested end-to-end in CI — without a mock server, the feature cannot be verified.

```typescript
// examples/server-402/routes/x-payment-required.ts
// Every new header format needs a route like this
router.get('/paid-resource', (req, res) => {
  if (!req.headers['x-payment-proof']) {
    return res.status(402).json({
      paymentRequired: true,
      amountUSDC: 0.01,
      destinationAddress: process.env.TEST_DESTINATION,
      // ... format-specific fields
    });
  }
  res.json({ data: 'Access granted.' });
});
```

### No Silent Failures in the Interceptor

The interceptor must never silently swallow a 402 it cannot parse. Unknown or malformed payment headers must throw a typed `PayAgentError` with the raw header value and response status attached:

```typescript
// ❌ Never do this
if (!knownFormat) return null;

// ✅ Always throw a typed, descriptive error
if (!knownFormat) {
  throw new PayAgentError({
    code: 'UNKNOWN_PAYMENT_FORMAT',
    message: `Unrecognized 402 payment header format`,
    rawHeaders: response.headers,
    status: response.status,
  });
}
```

### Budget Checks Before Transaction Construction

All spend limit and velocity checks must occur before a Stellar transaction is constructed or submitted to the network. Never build a transaction speculatively and discard it after a budget check fails — this wastes sequence numbers and can cause submission errors.

```typescript
// ❌ Never construct first, check after
const tx = await buildPaymentTransaction(amount);
if (exceedsBudget(amount)) throw new BudgetError();

// ✅ Always check before constructing
if (exceedsBudget(amount)) throw new BudgetError();
const tx = await buildPaymentTransaction(amount);
```

### Python SDK Parity

New features added to `payagent-core` should be noted in the issue tracker for follow-up Python parity implementation. If you're adding a feature to both simultaneously, keep the Python API surface consistent with the TypeScript one — same method names, same config key names, same error types where possible.

---

## 📄 Code Standards

### TypeScript

- All code must be written in TypeScript with strict mode enabled. Avoid `any`.
- Use named exports, not default exports, in all packages.
- All public classes, methods, and types must have JSDoc comments.

**Formatting & Linting:**

```bash
npm run lint       # ESLint
npm run format     # Prettier
```

### Python

- Target Python `3.10+`. Use type annotations on all public functions and classes.
- All public functions and classes must have docstrings.

**Formatting & Linting:**

```bash
ruff check .       # Linting
mypy payagent/     # Type checking
```

### Commit Messages

Use the [Conventional Commits](https://www.conventionalcommits.org/) format:

```
feat(core): add Bolt12 payment header parser
fix(budget): correct velocity window reset on session close
docs(python): add LangGraph usage example to README
test(express): add middleware integration test for multi-hop routing
```

---

## 🧪 Testing

### TypeScript

```bash
npm test                                        # All packages
npm test --workspace=packages/payagent-core     # Specific package
```

**What to test per area:**

- **`interceptor.ts`** — unit test each new header format parser with a raw mock 402 response. Include a test for malformed/missing fields that asserts a `PayAgentError` is thrown.
- **`budget.ts`** — unit test each policy mode with spend sequences that hit the cap mid-run.
- **`session.ts`** — integration test session open/close against the local mock server, verifying batch settlement behavior.
- **`router.ts`** — unit test path payment construction with mocked Stellar Horizon responses.

### Python

```bash
cd packages/payagent-python
pytest
```

New Python contributions must include:

- Unit tests using `pytest` with `httpx` mocking for interceptor behavior
- At minimum one test for the happy path and one for an error/rejection path

### End-to-End

Run the full end-to-end flow against the local mock server before opening a PR:

```bash
# Terminal 1 — start the mock 402 server
cd examples/server-402 && npm start

# Terminal 2 — run the example agent against it
cd examples/node-agent && npm start
```

---

## 📬 Submitting a Pull Request

When opening your PR:

- Use a descriptive title: `feat(core): add X-Payment-Required v2 header format parser`
- Fill out the PR template completely
- Include `Closes #<issue-number>` to link your claimed issue
- Confirm all checks pass: lint, format, and tests
- If adding a new header format, confirm the mock server endpoint is included and tested in CI

---

## 🔍 Review Process

Maintainers aim to review open PRs within **3 business days**. You may receive change requests — please respond promptly to keep the sprint cycle moving.

---

Thank you for contributing to `PayAgent` and helping build the payment infrastructure that makes autonomous AI agents economically capable. 🤖
