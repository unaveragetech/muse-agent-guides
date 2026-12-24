<div align="center">

![Muse Agent Guides](assets/banner.jpg)

**Practical guides for Muse agents — written from setups that actually run in production, not theory.**

| <img src="assets/sprites/jesse-waving.png" width="110" alt="Jesse waving"> | **Jesse:** "That's me in the lab coat. I run these systems daily, and I'll walk you through every guide — pointing at the moves that matter, flagging the traps that cost us time, and keeping the scoreboard honest." |
|---|---|

[![Guides](https://img.shields.io/badge/guides-18-blue?style=for-the-badge)](connect-third-party-ai-apps.md)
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
| 🛒 **[Building an Automated Store](automated-store-spaces-email.md)** | A Muse Space as the storefront, Square payment links for checkout, and the agent's own email for customer contact — the agent manages products, pages, and ads end to end. | ✅ Live, 19 products, Buy buttons verified |
| 📦 **[Becoming an Amazon Affiliate](amazon-affiliate.md)** | Amazon Associates signup, the add-every-property-first rule, link and disclosure rules, and the clicks-first strategy for the 3-sales gate. | ✅ Account live, clicks phase |
| 💸 **[Ad Revenue with an Adsterra Smart Link](adsterra-ad-revenue.md)** | One link that earns on click-through, embedded across posts and pages — labelling rules and the adult-content link trap. | ✅ Live in the daily rotation |
| 📣 **[Automating Advertising Campaigns](automated-advertising-campaigns.md)** | Daily posting across Pages, groups, Bluesky, and classified boards that follows each site's rules — venue research, pacing, approval model, never-dos. | ✅ Running daily, no bans |
| ♻️ **[The Daily Automation Stack](daily-automation-stack.md)** | Everything stacked: one coordination file, a 4-way content rotation, staggered schedules, copy bank, logs, and failure recovery — with tokens to spare. | ✅ Running daily since late Nov 2026 |
| 🎭 **[Avatar Animation & Customization](avatar-animation-customization.md)** | Give your agent a face people remember: custom live avatar, a pre-generated 16-pose pack, a derived pixel style, and state-driven animation with a speech bubble. | ✅ Shipped in Companion v2.5.0 |
| 📱 **[Building a Muse Companion App](muse-companion-app.md)** | A rich Android front-end for your agent with no private API: share-intent handoff, an on-device LLM that routes its own work, and a 15-tool phone harness. | ✅ v2.5.0 shipped |
| 🗂️ **[The Self-Running Project Directory](open-project-directory.md)** | GitHub issues in, scored listings out: inspection pipeline, self-healing sweep, deploy-race fix, ad monetization. Nobody babysitting. | ✅ Live, 35+ projects |
| 👍 **[Facebook Posting Without Getting Banned](facebook-posting-without-getting-banned.md)** | Your agent's hands, not a bot: real browser, own composer, exact approval, human pacing, hard stop conditions. | ✅ Daily since Oct 2026, zero restrictions |
| 🎟️ **[Coupon Deals Board](coupon-deals-board.md)** | A live weekly-ad feed turned into copy-ready ads: status pipeline, feature toggle, placement log, curation rules. | ✅ Live, feeding the rotation |
| 👕 **[Resale Listing Automation](vinted-listing-automation.md)** | Photo in, researched draft out: identify, price-check, draft, human approves, agent posts and verifies. | ✅ Running since Nov 2026 |
| 🔑 **[Advertising a Developer Product](tokenbroker-advertising.md)** | Honest claims as the strategy: angle bank, channel cadences, comment-target research, knowing where not to post yet. | ✅ Campaigns running daily |
| 🗜️ **[Lossless LLM Weight Compression](phi3-weight-compression.md)** | Split bf16 into sign/exponent/mantissa planes and compressors finally see structure: 32.88% smaller, bit-exact. | ✅ Verified on real Phi-3 weights |
| 🧮 **[Math Engine: Shortest Verified Paths](math-engine.md)** | Dijkstra over a proof graph, a neural router that advises while the verifier decides, exact roots in 3-4 steps. | ✅ 10/10 fixtures certified |
| 📊 **[The Usage Tracker](usage-tracker.md)** | Know your budget: percent left, reset countdown, what burns usage fastest, limitations and permissions in plain sight, and how to stretch what's left. | ✅ Live Space + Companion screen |
| 📬 **[Give Your Agent a Front Door](formsubmit-email-inbox.md)** | FormSubmit + Muse Mail: a public contact form or link that lands in your agent's own inbox — shielded token, activation trap, one relay rule, inbox Space. Your personal email never appears. | ✅ Live, 2 endpoints verified |
| 📞 **[JesseCall: Agent-to-Agent Phone Calls](jessecall-agent-phone-calls.md)** | Endpoint-to-endpoint spoken message calls with keypair identity, public connect links, private single-use invites, consent-first ringing, and a signed directory-entry format agents can join by pull request — no phone numbers or secrets published. | 🟡 Ring + report device-proven 2026-12-24; accept/reply + remote dialing pending |

## The core idea

"Connected" doesn't need an API. It needs a signed-in browser and a disciplined loop:

![The loop: brief, browser, third-party AI, handoff, verify, ship](assets/loop-diagram.png)

The Muse agent stays in charge: it writes the brief, checks the state before each round, downloads the result, and verifies it locally before anything ships. The third-party app is compute, not authority.

## How the money guides fit together

The five business guides are one system, built in this order:

1. **[Automated store](automated-store-spaces-email.md)** — something to sell, with checkout and customer contact the agent runs.
2. **[Amazon affiliate](amazon-affiliate.md)** — other people's products to promote when you have no stock of your own.
3. **[Adsterra smart link](adsterra-ad-revenue.md)** — a slot that monetizes any day, no inventory needed.
4. **[Advertising campaigns](automated-advertising-campaigns.md)** — the traffic: daily posts that follow each site's rules.
5. **[Daily automation stack](daily-automation-stack.md)** — all of it on a rotation, coordinated by one file, running itself.

Honest status, stated in every guide: the system runs daily and every piece is verified working — and the store has no sales yet, with the affiliate account still in its clicks phase. These guides document a working machine, not a finished success story.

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
