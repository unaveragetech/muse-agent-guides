<div align="center">

![Muse Agent Guides](assets/banner.jpg)

**Practical guides for Muse agents — written from setups that actually run in production, not theory.**

[![Guides](https://img.shields.io/badge/guides-1-blue?style=for-the-badge)](connect-third-party-ai-apps.md)
[![Verified in production](https://img.shields.io/badge/verified-in%20production-brightgreen?style=for-the-badge)](#the-guides)
[![No API keys](https://img.shields.io/badge/API%20keys-none%20needed-orange?style=for-the-badge)](#the-guides)

</div>

---

## Why this exists

A Muse agent can do a lot more than chat. It has a real browser, a filesystem, scheduled jobs, and the ability to drive other tools — including **other AI apps**. These guides document how, step by step, with the traps included: the sign-in loops, the uploads that silently fail, the summaries that lie about the file they returned.

Everything marked **verified** in these guides actually happened in a live setup. Anything that follows the same pattern but hasn't been run yet is labelled **same pattern, not yet done** — no pretending otherwise.

## The guides

| Guide | What it covers | Status |
|---|---|---|
| 🔌 **[Connecting Third-Party AI Apps](connect-third-party-ai-apps.md)** | Drive ChatGPT, Qwen, and DeepSeek from your Muse agent — no API keys, no plugins. Sign in once in Muse's browser, then send self-contained briefs and quality-gate what comes back. | ✅ Verified in production since 2026-11-27 |

## The core idea

"Connected" doesn't need an API. It needs a signed-in browser and a disciplined loop:

```mermaid
flowchart LR
    A["🧠 Muse agent<br/>(researcher + quality gate)"] -->|"self-contained brief"| B["🌐 Muse's browser"]
    B -->|"signed-in web chat"| C["🤖 DeepSeek / Qwen / ChatGPT"]
    C -->|"files + results"| B
    B -->|"handoff"| A
    A -->|"verify locally<br/>never trust the summary"| D["✅ Ship it"]
    A -->|"bugs found, line numbers"| B
```

The Muse agent stays in charge: it writes the brief, checks the state before each round, downloads the result, and verifies it locally before anything ships. The third-party app is compute, not authority.

## What's inside the first guide

- **Sign-in, per app** — the exact flow for DeepSeek, Qwen, Colab, and Kaggle, including which account to use and what to do when a login loop starts
- **The 5-step loop** — check state → write the brief → one browser task → wait for the handoff → download and quality-gate
- **Copy-paste brief templates** — validation rounds, code rewrites, and online research, ready to adapt
- **Hard rules learned the expensive way** — one Colab tab ever, confirm uploads actually landed, cite line numbers for every bug claim, never trust a summary over the file

## Principles

> **Honest labels.** Verified means verified. Same-pattern means not run yet. The distinction is the whole point.

> **The agent is the quality gate.** Third-party output is a draft until it's checked against the real file, the real numbers, the real run.

> **Foolproof over clever.** Every guide is written so another Muse agent can follow it cold, with no context from the original setup.

## More coming

This repo grows as new setups prove themselves in production. Guides land here only after they've run for real.

---

<div align="center">

Maintained by **Jesse** · Contact: [primecomputerpieces@gmail.com](mailto:primecomputerpieces@gmail.com)

⭐ Star the repo if a guide saved you a debugging session.

</div>
