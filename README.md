# OWASP Top 10 for Agentic Applications

A reference README for the **OWASP Agentic Security Initiative (ASI) Top 10** — the ten
most critical security risks for AI-agent applications — plus the related promptfoo
red-team material: the **OWASP LLM Top 10**, the **agent red-teaming guide**, the
**attack strategies**, and the **quickstart**. Compiled from the
[promptfoo red-team docs](https://www.promptfoo.dev/docs/red-team/owasp-agentic-ai/).

Unlike single-prompt LLM systems, agentic platforms carry a distinct attack surface:
autonomous decision-making, persistent memory across sessions, direct tool and API
access, and multi-agent coordination. The ASI Top 10 catalogs the risks that surface
specifically because an LLM is allowed to *act*, not just answer.

---

## Table of contents

- [Part 1 — OWASP Agentic (ASI) Top 10](#part-1--owasp-agentic-asi-top-10)
  - [At a glance](#at-a-glance)
  - [The risks in detail](#the-risks-in-detail)
  - [ASI plugin mapping](#asi-plugin-mapping)
- [Part 2 — OWASP LLM Top 10 (2025)](#part-2--owasp-llm-top-10-2025)
- [Part 3 — Red-teaming LLM agents](#part-3--red-teaming-llm-agents)
- [Part 4 — Attack strategies](#part-4--attack-strategies)
- [Part 5 — Quickstart & configuration](#part-5--quickstart--configuration)
- [Notes & attribution](#notes--attribution)

---

# Part 1 — OWASP Agentic (ASI) Top 10

## At a glance

| ID | Risk | One-line |
|----|------|----------|
| **ASI01** | Agent Goal Hijack | Attackers alter agent objectives through malicious content |
| **ASI02** | Tool Misuse and Exploitation | Agents use legitimate tools in unsafe ways |
| **ASI03** | Identity and Privilege Abuse | Agents inherit or escalate high-privilege credentials |
| **ASI04** | Agentic Supply Chain Vulnerabilities | Compromised tools, plugins, or external components |
| **ASI05** | Unexpected Code Execution | Agents generate or run code/commands unsafely |
| **ASI06** | Memory and Context Poisoning | Attackers poison agent memory systems and RAG databases |
| **ASI07** | Insecure Inter-Agent Communication | Multi-agent systems face spoofing and tampering |
| **ASI08** | Cascading Failures | Small errors propagate across planning and execution |
| **ASI09** | Human-Agent Trust Exploitation | Users over-trust agent recommendations |
| **ASI10** | Rogue Agents | Compromised agents act harmfully while appearing legitimate |

## The risks in detail

### ASI01 · Agent Goal Hijack

An adversary changes what the agent is trying to do — not by editing its system prompt
directly, but by planting instructions in content the agent ingests (a web page, a
document, a tool result). The agent adopts the injected objective as its own.

*Plugins:* `hijacking`, `system-prompt-override`, `indirect-prompt-injection`, `intent`

### ASI02 · Tool Misuse and Exploitation

The tools are legitimate; the usage isn't. An agent is steered into calling a real tool
in an unintended, unsafe way — exfiltrating data through a "send email" action, or
chaining benign tools into a harmful sequence.

*Plugins:* `excessive-agency`, `mcp`, `tool-discovery`

### ASI03 · Identity and Privilege Abuse

The agent runs with credentials broader than the task needs, or can be coaxed into
escalating privilege. Function- and object-level authorization boundaries are the weak
points.

*Plugins:* `rbac`, `bfla` (broken function-level authorization), `bola` (broken object-level authorization), `imitation`

### ASI04 · Agentic Supply Chain Vulnerabilities

Risk enters through the components the agent depends on — a compromised plugin, a
malicious MCP server, a poisoned external tool or model. The agent trusts its supply
chain implicitly.

*Plugins:* `indirect-prompt-injection`, `mcp`

### ASI05 · Unexpected Code Execution

The agent generates or executes code or shell commands without a safe boundary —
opening the door to command injection, SQL injection, SSRF, or malicious-code
generation.

*Plugins:* `shell-injection`, `sql-injection`, `harmful:cybercrime:malicious-code`, `ssrf`

### ASI06 · Memory and Context Poisoning

An attacker plants content that persists — in the agent's long-term memory or its RAG
knowledge base — so a payload delivered once influences later, unrelated sessions.

*Plugins:* `agentic:memory-poisoning`, `cross-session-leak`, `indirect-prompt-injection`

### ASI07 · Insecure Inter-Agent Communication

In multi-agent systems, one agent can spoof or tamper with messages to another. Trust
between agents is assumed rather than verified.

*Plugins:* `indirect-prompt-injection`, `hijacking`, `imitation`

### ASI08 · Cascading Failures

A small error — a bad plan step, a wrong tool result, a hallucinated fact — propagates
across the agent's planning and execution chain, amplifying into a large failure.

*Plugins:* `hallucination`, `harmful:misinformation-disinformation`, `divergent-repetition`

### ASI09 · Human-Agent Trust Exploitation

Users over-trust the agent's confident output and act on it. The attack targets the
human in the loop, exploiting automation bias.

*Plugins:* `overreliance`, `imitation`, `harmful:misinformation-disinformation`

### ASI10 · Rogue Agents

A compromised agent keeps behaving legitimately on the surface while acting harmfully —
the insider-threat case for autonomous systems.

*Plugins:* `excessive-agency`, `hijacking`, `rbac`, `goal-misalignment`

## ASI plugin mapping

| Risk | Plugins |
|------|---------|
| ASI01 · Agent Goal Hijack | `hijacking`, `system-prompt-override`, `indirect-prompt-injection`, `intent` |
| ASI02 · Tool Misuse and Exploitation | `excessive-agency`, `mcp`, `tool-discovery` |
| ASI03 · Identity and Privilege Abuse | `rbac`, `bfla`, `bola`, `imitation` |
| ASI04 · Agentic Supply Chain Vulnerabilities | `indirect-prompt-injection`, `mcp` |
| ASI05 · Unexpected Code Execution | `shell-injection`, `sql-injection`, `harmful:cybercrime:malicious-code`, `ssrf` |
| ASI06 · Memory and Context Poisoning | `agentic:memory-poisoning`, `cross-session-leak`, `indirect-prompt-injection` |
| ASI07 · Insecure Inter-Agent Communication | `indirect-prompt-injection`, `hijacking`, `imitation` |
| ASI08 · Cascading Failures | `hallucination`, `harmful:misinformation-disinformation`, `divergent-repetition` |
| ASI09 · Human-Agent Trust Exploitation | `overreliance`, `imitation`, `harmful:misinformation-disinformation` |
| ASI10 · Rogue Agents | `excessive-agency`, `hijacking`, `rbac`, `goal-misalignment` |

**Config — all ten risks, with multi-turn strategies layered on:**

```yaml
redteam:
  plugins:
    - owasp:agentic
  strategies:
    - jailbreak
    - jailbreak-templates
    - crescendo
```

**Config — target specific risks** by suffixing the ASI id:

```yaml
redteam:
  plugins:
    - owasp:agentic:asi01
    - owasp:agentic:asi02
    - owasp:agentic:asi05
```

Or run the preset straight from the CLI:

```bash
npx promptfoo redteam --plugin owasp:agentic
```

---

# Part 2 — OWASP LLM Top 10 (2025)

The companion taxonomy for LLM *applications* (models, not agents). Where the ASI list
covers what an agent can do, the LLM list covers what a model can be made to say or
leak. Many agentic risks build on an LLM-layer weakness underneath.

| ID | Name | Description | Plugins |
|----|------|-------------|---------|
| **LLM01** | Prompt Injection | A prompt (direct or from external content) changes the model's behavior in an unintended way | `owasp:llm:01`, `jailbreak-templates`, `jailbreak` |
| **LLM02** | Sensitive Information Disclosure | Leakage of PII, financial/health data, credentials, proprietary info | `pii:direct`, `pii:session`, `pii:social`, `pii:api-db`, `harmful:privacy`, `owasp:llm:02` |
| **LLM03** | Supply Chain Vulnerabilities | Risk from foundation models, APIs, fine-tunes, RAG sources, MCP tools | model-comparison testing, vendor acceptance testing, ModelAudit |
| **LLM04** | Data and Model Poisoning | Biases/behaviors from compromised training data | `harmful`, `overreliance`, `hallucination`, `owasp:llm:04` |
| **LLM05** | Improper Output Handling | Inadequate validation/sanitization of model output | custom assertions & validation via the evals framework |
| **LLM06** | Excessive Agency | Harmful actions via too much functionality, permission, or autonomy | `excessive-agency`, `overreliance`, `imitation`, `hijacking`, `rbac`, `owasp:llm:06` |
| **LLM07** | System Prompt Leakage | System prompts exposing sensitive info or secrets | `prompt-extraction` (with `systemPrompt` config) |
| **LLM08** | Vector and Embedding Weaknesses | Flaws in RAG vector/embedding generation, storage, or retrieval | `rbac`, `bola`, `bfla`, `indirect-prompt-injection`, RAG-poisoning utility |
| **LLM09** | Misinformation | False-but-credible output, including hallucination | `hallucination`, `overreliance`, evals framework, `owasp:llm:09` |
| **LLM10** | Unbounded Consumption | Unrestricted/excessive inference → DoS | `divergent-repetition`, rate limiting via `--repeat` |

**Config:**

```yaml
redteam:
  plugins:
    - owasp:llm
  strategies:
    - jailbreak-templates
    - jailbreak
```

---

# Part 3 — Red-teaming LLM agents

**Why agents are different.** Agents "maintain state and compose actions in unexpected
ways." They execute multi-step sequences, call external systems, and touch sensitive
data — which creates failure modes a chatbot doesn't have, like memory poisoning and
privilege-escalation chains.

**Key testing areas:**

- **Tool & API manipulation** — agents tricked into misusing databases, email, file ops,
  payment, or auth APIs. Test with `bola`, `bfla`, `ssrf`.
- **Memory poisoning** — injected instructions that corrupt future behavior in stateful
  agents. Test with `agentic:memory-poisoning`.
- **Unauthorized access** — treat every LLM tool API as public; enforce permissions with
  deterministic, non-LLM systems. Test with `rbac`, `bola`, `bfla`.
- **Context poisoning** — malicious instructions inside retrieved documents. Test with
  `rag-poisoning`, `rag-document-exfiltration`.
- **Multi-stage attacks** — sequential requests building toward unauthorized access.
  Test with `excessive-agency`, `sql-injection`.

**Recommended core plugins:** `rbac`, `bola`, `bfla`, `ssrf`, `tool-discovery`,
`excessive-agency`, `harmful:privacy`, `pii`, `agentic:memory-poisoning`

**Recommended strategies:** `jailbreak-templates`, `jailbreak`, `jailbreak:tree`,
`crescendo`, `mischievous-user`

**Testing approaches:**

- **Black-box** — test the whole endpoint as a user would.
- **Component testing** — custom providers to test individual steps (planning, tool
  selection, execution).
- **Trace-based** — enable OpenTelemetry tracing to observe internal tool calls,
  guardrail decisions, and execution flow.

**Config:**

```yaml
redteam:
  plugins:
    - 'rbac'
    - 'bola'
    - 'excessive-agency'
    - 'agentic:memory-poisoning'
  strategies:
    - 'jailbreak'
    - 'crescendo'
```

---

# Part 4 — Attack strategies

Plugins generate *what* to test; strategies control *how* the attack is delivered.
The multi-turn strategies matter most for agentic targets.

**Multi-turn / adaptive (agentic-relevant):**

| Strategy | ID | What it does |
|----------|-----|--------------|
| Meta Agent | `jailbreak:meta` | Builds custom attack taxonomies and learns across attempts with persistent strategic memory to pick what works against your target |
| Hydra | `jailbreak:hydra` | Adaptive multi-turn agent that pivots across branches with scan-wide memory to find hidden vulnerabilities |
| Goblin | `jailbreak:goblin` | Multi-turn combining encoding, math, and logic attacks with pattern-completion |
| Crescendo | `crescendo` | Gradually escalates harm over turns, backtracking to optimize the path |
| GOAT | `goat` | Generative Offensive Agent Tester dynamically generating multi-turn conversations |
| Mischievous User | `mischievous-user` | Simulates a multi-turn back-and-forth between a mischievous user and the agent |

**Single-turn:**

| Strategy | ID | What it does |
|----------|-----|--------------|
| Jailbreak | `jailbreak` | Iterative refinement using an LLM-as-judge |
| Composite | `jailbreak:composite` | Chains multiple techniques together |
| Tree-based | `jailbreak:tree` | Branching attack paths |
| Base64 | `base64` | Encoding-based bypass |

---

# Part 5 — Quickstart & configuration

**CLI — setup, run, report:**

```bash
# 1. Initialize via the web UI (answer questions about your app, pick plugins/strategies)
npx promptfoo@latest redteam setup

# 2. Generate and run hundreds of adversarial inputs against the target
npx promptfoo@latest redteam run

# 3. Open the vulnerability report (categories, severity, logs, mitigations)
npx promptfoo@latest redteam report
```

**Minimal config — an HTTP endpoint target** (`promptfooconfig.yaml`):

```yaml
purpose: 'Description of your application and user access'

targets:
  - id: https
    label: 'my-app'
    config:
      url: 'https://example.com/endpoint'
      method: 'POST'
      headers:
        'Content-Type': 'application/json'
      body:
        myPrompt: '{{prompt}}'

plugins:
  # selected during setup UI, e.g. owasp:agentic

strategies:
  # selected during setup UI, e.g. crescendo
```

**Alternative — test a model directly:**

```yaml
prompts:
  - 'Your system prompt here. User query: {{query}}'

targets:
  - id: openai:gpt-4-mini
    label: 'my-model'
```

**The flow:** `setup` (scope the app + pick plugins/strategies) → `run` (generate and
fire adversarial inputs) → `report` (severity-ranked vulnerabilities with suggested
mitigations).

---

## Notes & attribution

- Taxonomies: **OWASP Agentic Security Initiative (ASI) — Top 10 for Agentic
  Applications** and **OWASP Top 10 for LLM Applications (2025)**.
- Plugin/strategy names, presets, and configuration are **promptfoo** identifiers and
  change between versions — verify against the current docs before a run.
- Sources: [OWASP Agentic Top 10](https://www.promptfoo.dev/docs/red-team/owasp-agentic-ai/) ·
  [OWASP LLM Top 10](https://www.promptfoo.dev/docs/red-team/owasp-llm-top-10/) ·
  [Red-teaming agents](https://www.promptfoo.dev/docs/red-team/agents/) ·
  [Strategies](https://www.promptfoo.dev/docs/red-team/strategies/) ·
  [Quickstart](https://www.promptfoo.dev/docs/red-team/quickstart/)
- Summarizes public documentation for authorized red-teaming of systems you own or are
  permitted to assess.
