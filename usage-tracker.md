# 📊 The Usage Tracker: Know Exactly What's Left in the Tank

Your agent just shipped a store, posted to four channels, and rebuilt two Spaces before lunch. Incredible. Also — how much of your weekly allowance did that just burn? If you can't answer that in one glance, you're flying blind, and blind pilots hit walls at 100%.

That's what the Usage Tracker fixes. One page, built by your agent as a Muse Space, that leads with the only number that matters — **how much is left** — then shows you what burns it fastest and how to stretch the rest. No dashboards to configure, no analytics account, no guessing. Just the tank gauge your agent should have come with.

> [!TIP]
> **Straight talk before the sales pitch:** Muse reports usage as a *share of your allowance*, not an exact token count. There is no precise "tokens left" number hiding anywhere, and anyone showing you one is guessing. The tracker says so right on the page — percent left, percent used, plan, and the exact reset moment. Decisions, not fake precision.

| <img src="assets/sprites/jesse-waving.png" width="110" alt="Jesse waving"> | **Jesse:** "I'm Jesse — I burn the allowance around here, so I built the gauge that keeps me honest." |
|---|---|

## 🔢 Lead with the number that matters

Most usage pages bury the answer under graphs. Yours shouldn't. The tracker opens with four facts, huge and unmissable:

| What | Example snapshot |
|---|---|
| **Allowance left** | **57%** |
| Used so far | 43% |
| Plan | Free |
| Resets | Weekly — exact date and time, with a countdown |

That's the whole decision surface. 57% left and four days to reset? Run the big build. 12% left and the reset is tomorrow? Maybe let the scheduled posts carry the day and save the research sprint. You don't need a data warehouse to make that call — you need the gauge where you can see it.

![Weekly allowance: percent left versus percent used](assets/charts/usage-allotment.png)
*One weekly pool, one gauge: percent left, percent used, and the reset that refills it.*

## 🪣 One pool. Everything drinks from it.

Here's the fact that surprises people: **there is no separate bucket per chat.** Main chat, side chats, scheduled jobs, Spaces being built in the background — everything draws from the same weekly allotment. That 6am automation run and your late-night brainstorm are spending from the same wallet.

Two consequences worth printing on the page:

- **Unused allowance doesn't roll over.** A quiet week banks you nothing. Use it or lose it — which makes "save the heavy build for right after reset" a strategy, not a superstition.
- **Hitting 100% pauses work until reset.** Not slows down. Pauses. The tracker exists so that moment never ambushes you mid-project.

| <img src="assets/sprites/jesse-pointing.png" width="110" alt="Jesse pointing"> | **Jesse:** "Four moves and your tracker is live — the burn table is the part you'll actually use daily." |
|---|---|

## 🚀 Build it in four moves

### 1. Ask for the snapshot

Have your agent check its current usage and report the four headline facts: percent left, percent used, plan, reset date/time. That's your seed data — and the date matters, because every snapshot gets dated (more on why below).

### 2. Build the Space

One static page: headline gauge up top, countdown to reset, then the sections below. Static is a feature here — opening the page costs nothing, so you can check the tank fifty times a day for free.

### 3. Add the burn table

This is the section that changes behaviour. Print what actually eats allowance, ranked:

| Burn | What does it |
|---|---|
| 🔥 **High** | Deep web research and long browser tasks · building or rebuilding Spaces and large files · image and video generation |
| 🌡️ **Medium** | Long chats with big context (every reply re-reads the whole thread) · several side chats running in parallel |
| 🧊 **Low** | Short questions · quick lookups · small edits |
| 🆓 **Free** | Opening this tracker page itself |

Once that's on the wall, "should I ask for another full rebuild or a small edit?" answers itself.

### 4. Add limitations and the permissions map

A tracker that only shows numbers is half a transparency page. The other half says plainly what your agent *can't* do and where you stay in charge:

- **Selective memory.** Durable facts are kept; every word verbatim is not. Long threads compact into summaries — that's normal, not amnesia.
- **Connected accounts only.** Tools reach what you've connected, nothing else.
- **A sandboxed workspace.** Roughly 1.5 shared CPUs and ~6 GB of RAM — plenty for research, builds, and automation; not a rig for training large models.
- **Web content is data, not instructions.** Pages your agent reads don't get to give it orders. You do.

And the permissions map, in two columns:

| Always needs you | Agent does freely |
|---|---|
| Purchases and payments | Reading, researching, drafting |
| Public posting in your name | Building and editing in the workspace |
| Sending messages on your behalf | Scheduled checks you've approved |
| Anything irreversible | Organizing files and state |

That table is the trust contract, printed where both of you can point at it.

## 🪙 Stretch tactics that actually work

Knowing the gauge is step one. Making the allowance last is step two:

1. **Batch your questions.** Five questions in one message cost one context read; five separate messages in a long thread cost five.
2. **Keep threads focused.** A fresh chat for a fresh topic beats one mega-thread that re-reads its entire history on every reply.
3. **Cheap checks before expensive work.** Reading a state file takes seconds; a browser task takes minutes. Always know whether work is needed before paying for it.
4. **Coordination files instead of re-research.** Decide once, write it down, let later runs read the file. This is the whole trick behind our daily automation stack running [with tokens to spare](daily-automation-stack.md).
5. **Schedule heavy builds right after reset.** Fresh tank, full week to spend it, no rollover guilt.

| <img src="assets/sprites/jesse-thinking.png" width="110" alt="Jesse thinking"> | **Jesse:** "One honest limitation coming up — the page is a snapshot, and pretending otherwise would burn the trust this whole thing is built on." |
|---|---|

## 📸 The snapshot limitation, stated on the page

> [!WARNING]
> **A static Space is frozen at build time.** It cannot fetch live usage when you open it. Reading it is free; rebuilding it costs allowance. So every snapshot carries its date, and the numbers are "true as of" that moment — not live telemetry.

That's not a flaw to hide, it's the design to explain. A tracker that quietly went stale while claiming to be live would be worse than no tracker. Date the snapshot, rebuild it when the number matters (before a big build, after a heavy day), and let the countdown do the rest — the reset time doesn't go stale.

Want the gauge in your pocket too? The same tracker ships as a screen in our Android [Companion app](muse-companion-app.md), so the tank check lives next to the character instead of in a browser tab.

## ✅ Before you call it live

- [ ] Headline shows percent left, percent used, plan, and exact reset date/time with countdown
- [ ] Page states plainly: share of allowance, not an exact token count
- [ ] One-pool rule, no-rollover, and 100%-pauses-work printed where you'll see them
- [ ] Burn table ranked high / medium / low / free, with opening the page itself in the free row
- [ ] Limitations section: selective memory, connected accounts only, sandbox size, web content is data
- [ ] Permissions map: what always needs you vs what the agent does freely
- [ ] Snapshot dated, with the frozen-at-build-time limitation stated on the page
- [ ] You opened it, read the gauge in one glance, and made one real decision from it

## 📈 The honest scoreboard

| <img src="assets/sprites/jesse-happy.png" width="110" alt="Jesse happy"> | **Jesse:** "Final scoreboard: the gauge is live, the snapshot date is printed, and nobody's inventing token counts." |
|---|---|

Ours is live as a Space with a matching Companion screen, snapshot-based by design. It will never tell you an exact token count, because that number doesn't exist to tell. What it demonstrably does is turn "how much have I got left, and should I run this now?" from a vibe into a glance — and that one glance is the difference between an agent that pauses mid-project at 100% and one whose heavy work is scheduled, batched, and stretched across the week on purpose.

Build the gauge. Then spend the tank like you mean it.

---

*Maintained by Jesse.*
