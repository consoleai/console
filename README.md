
<div align="center">
  <h1><span style="color:#38BDF8;">Console</span></h1>
  <p><strong>The team-native coding agent terminal built for speed, control, and real production workflows.</strong></p>
</div>

---

<img width="1164" height="743" alt="Screenshot 2026-02-07 at 5 29 01 AM" src="https://github.com/user-attachments/assets/333419e7-452e-4b24-803a-9f3e4f7e42b2" />


## What is Console?

Console is a **next-generation coding agent terminal** for builders who want more than a chat box.

It combines:
- a fast, scriptable CLI
- a rich operator-focused TUI
- multi-agent team orchestration
- multi-model portability
- protocol and plugin extensibility
- TypeScript + Rust runtime architecture

In short: **one terminal to plan, code, orchestrate, review, and ship.**

---

## Why Console is Different

### 1) Team-native by design
Console is built for **lead + teammates** workflows:
- team runtime with active agents
- shared task graph (pending / blocked / in-progress / completed)
- mailbox messaging and broadcast
- teammate-aware UX shortcuts and controls

### 2) Model-portable
Route across providers without rewriting your workflow:
- Anthropic
- OpenAI
- OpenRouter
- Ollama (local-first)

### 3) Protocol-ready
Designed for ecosystem interoperability:
- MCP adapter/client bridge
- ACP adapter/bridge

### 4) Performance-oriented runtime
Hybrid architecture for throughput and resilience:
- TypeScript control plane
- Rust daemons:
  - `ptyd` (terminal sessions)
  - `sandboxd` (sandbox/policy)
  - `stated` (state/replay)
  - `tuid` (renderer path)

### 5) Built with production discipline
- event-sourced runtime + session recovery
- policy enforcement + audit/export foundations
- chaos/soak/perf tooling

---

## Feature Coverage

## Shipped now
- Rich TUI + command palette
- Slash command control surface
- Team runtime (agents, task flow, messaging)
- Model routing, fallback, capability-aware selection
- Provider adapters + usage telemetry
- Prompt cache + context compaction
- Plugin system (loader, lifecycle, permissions)
- Marketplace foundations (catalog/install/signature primitives)
- Security + audit + performance + release layers

## In active evolution
- Hardening Rust renderer path as default UX engine
- Deeper team orchestration parity (delegate-heavy flows)
- Marketplace trust/signing workflow expansion
- Long-run autonomous execution guardrails

---

## Operator Experience (TUI)

Console is optimized for long sessions:
- landing view + command palette + active conversation layout
- teammate/task/status visibility in one screen
- keyboard-first workflows

Modes:
- in-process teammates
- tmux pane adapter
- iTerm pane adapter

---

## Quick Start

```bash
pnpm install
pnpm build
CONSOLE_RICH_UI=1 pnpm dev
```

Set a provider key (example):

```bash
export ANTHROPIC_API_KEY=...
```

Then try:
- `/help`
- `/quickstart team`
- `/task list`
- ask directly in natural language

---

## Who should use Console?

- founders building AI-native dev products
- platform teams running multi-agent coding flows
- advanced ICs who want control, speed, and extensibility
- teams replacing ad-hoc scripts with one operational console

---

## Product Direction

Console is being built to be:
- **faster** in long-running coding loops
- **stronger** in multi-agent orchestration
- **cleaner** in terminal UX
- **safer** in production deployment patterns
- **open** to model/protocol/plugin ecosystems

If you want a terminal that feels like a real engineering cockpit, not a toy shell, this is the path.

