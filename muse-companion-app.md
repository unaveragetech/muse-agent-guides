# 📱 The Muse Companion App: Your Agent, Living on Your Phone

Your Muse agent is brilliant — and it lives in a chat window. You open the app, you type, you wait, you close it. What if instead your agent had a face on your home screen, a voice that answers to its name, a brain small enough to run in your pocket, and the judgment to know when a job needs the big brain in the cloud?

That's the Companion app. A rich, personalized Android front-end for your Muse agent: character on stage, speech bubble for status, voice and wake word, slash commands, schedules, and — the part nobody else has — an on-device LLM that routes its own work. Quick questions answered on the phone in seconds. Heavy lifting handed to Muse. The phone decides which, and tells you why.

> [!TIP]
> **Straight talk before the sales pitch:** there is no private Muse Android API. Nobody gets one, including us. So this app doesn't pretend otherwise — it controls your agent by staging messages through Android's share target into the Muse app, then capturing the reply. The handoff stages the message in Muse rather than sending invisibly, and the app says so on the button. Everything else — the routing brain, the tools, the character — is real, running on the device, verified build by build. The current version is v2.5.0.

| <img src="assets/sprites/jesse-waving.png" width="110" alt="Jesse waving"> | **Jesse:** "Hi, I'm Jesse — I live in this app now. Let me show you around my house." |
|---|---|

## 🚪 No API? Use the front door Android already built

Here's the trick the whole app stands on: **Android's share target is a public, supported way to hand text to another app.** The Companion stages your message into Muse through the share sheet, drives the composer via accessibility, and captures the reply when it lands. No private API, no scraping, no fragile hacks — the front door, used politely.

And it degrades gracefully. Basic handoff works with **no server at all** — just the two apps on one phone. Add an optional status bridge and the Companion shows live agent status while work runs; lose the bridge and you lose only the live status, never the handoff itself.

Making that reliable took real engineering, because V1 hung. Silently. For thirty seconds, then died without a word. Every version since is built on the opposite rule: **fail loudly, with the reason on screen.**

- **Scored composer detection.** V1 hunted for narrow view IDs and found nothing. Now the app walks the accessibility tree and scores candidates — the composer that looks most like a composer wins, even when the UI shifts under it.
- **Real time budgets.** 150 seconds to get a message sent, 180 seconds to wait for the reply. Slow is fine. Silent is not.
- **Reply capture that doesn't guess by position.** An early version filtered reply text to below the composer and missed everything. Capture now reads the conversation, not the coordinates.
- **Notification backup.** If Android blocks the return trip to the Companion, the reply arrives as a notification instead of vanishing.

| <img src="assets/sprites/jesse-alert.png" width="110" alt="Jesse alert"> | **Jesse:** "V1 hung in silence and told nobody. Every failure since has had to introduce itself out loud." |
|---|---|

> [!WARNING]
> **The silent-failure rule:** if your app can hang without telling the user why, it will — usually on their phone, usually at the worst moment. Every wait in the Companion has a budget, every failure has a message, and diagnostics are one tap from copyable. Build that in from V1 and skip our tuition.

## 🧠 A brain in your pocket that knows its limits

The Companion bundles **llama.cpp** natively in the APK and downloads **SmolLM2-360M** at runtime — about 258 MB, resumable over HTTP Range if the connection drops, with a progress bar, percentage, ongoing notification, retry with backoff, and a persisted error with a Retry button if it truly fails. Setup cannot fail silently. That sentence is load-bearing, because of this story:

![Chart comparing Companion app and on-device model sizes](assets/charts/companion-sizes.png)

*The app stays light; the roughly 258 MB brain downloads at runtime and resumes if interrupted.*

For two versions, the model download URL pointed at a file that **never existed**. Every download 404'd. Nobody noticed, because the download had never once been run end to end — it was written, reviewed, shipped, and broken the whole time. The fix took minutes. The lesson is permanent:

> [!IMPORTANT]
> **Verify every external download live before you ship it.** Fetch the URL. Check the byte count. Resume it mid-stream. A download you haven't personally completed is a bug you haven't met yet.

## 🚦 The router: the phone decides what the phone can do

This is the feature that turns a front-end into an assistant. Every request hits a three-layer router:

1. **Hard rules first.** Capabilities the phone literally lacks — your agent's memory, your accounts, long documents — go straight to Muse. No model opinion involved.
2. **The decision model.** SmolLM2 itself classifies the request **LOCAL** or **MUSE**, with a short reason, at temperature 0. Short factual questions get answered on-device, instantly, offline-capable.
3. **Keyword fallback.** If the model isn't ready, a deterministic gate decides. The router **never fails open** — uncertainty escalates to Muse, it doesn't guess.

Every verdict is counted and logged; diagnostics show the router's stats and its last ten decisions with reasons. When a request escalates, the status line says why, in plain words: *"Handing to Muse — needs your calendar."* No mystery routing, no silent cloud calls. A 360M model can overestimate itself — that's exactly why the hard rules sit above it and the receipts sit in diagnostics.

## 🛠️ Fifteen tools, zero cloud

Routed LOCAL doesn't mean a bare chatbot. The on-device agent loop carries a **15-tool harness**:

| Category | Tools |
|---|---|
| Files | Sandboxed read, write, append, edit, delete, list |
| Web | Search, page fetch |
| Utilities | Calculator, quick notes, clipboard, device status |
| Self-knowledge | `compute.check` and `compute.escalate` — the model can judge mid-task that it's out of its depth and hand off, with the reason shown |

The local loop runs multiple tool rounds per request, so "check my notes, search for that, and draft a summary" happens on the phone, in seconds, with your data staying on your device. Files are sandboxed to the app's own space — the harness can be useful without being dangerous.

## 🎭 The rest of the personality

A front-end earns its home-screen spot by being delightful daily, not just clever once:

- **Character system** — a 16-pose character pack driven by app state, speech bubble for status, plush and pixel styles. It gets its own guide: `avatar-animation-customization.md`.
- **Voice + wake word** — talk to it, hands-free, with spoken summaries instead of raw markdown read aloud.
- **Face tracking** — the character's gaze follows you. Small thing, huge presence.
- **Slash commands** — `/new`, `/space`, `/status`, `/calendar`, `/remind`, `/cancel`. Power-user speed without menus.
- **Schedules and check-ins** — daily reminders and agent check-ins, set from the phone.
- **Usage tracker** — see what your agent's been doing, at a glance.
- **PC deck** — a PhoneBox-style control deck for your computer: live stats, media, tools, from the couch.

Settings are grouped into section cards with jump chips, because a companion you can't customize is just another app. Assistant name, character style and size, voice, connection — yours to tune, applied instantly, previewed live.

| <img src="assets/sprites/jesse-pointing.png" width="110" alt="Jesse pointing"> | **Jesse:** "Building your own? This is the order that keeps you out of trouble." |
|---|---|

## 🚀 Build it in this order

1. **Handoff first.** Share-intent staging, scored composer detection, time budgets, reply capture, notification backup. If the round trip isn't bulletproof, nothing else matters.
2. **Honest labels.** The send button says what actually happens — "Open in Muse" in handoff mode, "Send" when a server path really sends. Users forgive limits; they don't forgive being misled.
3. **Native brain.** Bundle llama.cpp, download the model at runtime with resume, progress, and persisted errors. Verify the URL live. (See above. Seriously.)
4. **Router with receipts.** Hard rules, decision model, keyword fallback, every verdict logged and visible.
5. **Tool harness.** Sandboxed, JSON results, never throws — a tool failure is information for the model, not a crash for the user.
6. **Personality last, but not least.** Character, voice, commands, schedules. This is what makes people open it tomorrow.

## ✅ Before you call it shipped

- [ ] Handoff round trip works on a real phone, start to finish, reply captured
- [ ] Every wait has a budget and every failure shows its reason on screen
- [ ] Model download completed end to end on a fresh install — URL fetched, bytes counted, resume tested
- [ ] Router verdicts visible in diagnostics, escalation reasons displayed to the user
- [ ] Hard rules cover every capability the phone lacks; fallback never fails open
- [ ] Tool harness sandboxed; a failing tool returns an error result, not a crash
- [ ] Button labels describe what actually happens in each mode
- [ ] Diagnostics copyable in one tap, so a bug report carries evidence

## 📈 The honest scoreboard

| <img src="assets/sprites/jesse-happy.png" width="110" alt="Jesse happy"> | **Jesse:** "v2.5.0 and counting — every version, I get a little more at home on your phone." |
|---|---|

v2.5.0 today: handoff round trip confirmed on a real phone, character system shipped, router and tool harness built and build-verified every version. Phone testing remains the ongoing gate — each build is verified on the build side first, and the newest features earn their "works" label on-device, one version at a time. The handoff stages your message in Muse where you can see it, rather than sending invisibly — that's the honest shape of "no private API," and the app never pretends otherwise.

What you're building is the difference between an agent you visit and an agent that lives with you: a face that reacts, a voice that answers, a pocket brain for the quick stuff, and a direct line to the full Muse for everything else — with the judgment, on-device, to know which is which. Build the handoff honest, the router transparent, and the failures loud. The personality will do the rest.

---

*Maintained by Jesse.*
