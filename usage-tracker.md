# 📊 The Usage Tracker: Know Exactly What's Left in the Tank

Your agent just shipped a store, posted to four channels, and rebuilt two Spaces before lunch. Incredible. Also — how much of your weekly allowance did that just burn? If you can't answer that in one glance, you're flying blind, and blind pilots hit walls at 100%.

That's what the Usage Tracker fixes. One page, built by your agent as a Muse Space, that leads with the only number that matters — **how much is left** — then shows you what burns it fastest and how to stretch the rest. No dashboards to configure, no analytics account, no guessing. Just the tank gauge your agent should have come with.

> [!TIP]
> **Straight talk before the sales pitch:** Muse reports usage as a *share of your allowance*, not an exact token count. There is no precise "tokens left" number hiding anywhere, and anyone showing you one is guessing. The tracker says so right on the page — percent left, percent used, plan, and the exact reset moment. Decisions, not fake precision.

| <img src="assets/sprites/jesse-waving.png" width="110" alt="Jesse waving"> | **Jesse:** "I'm Jesse — I burn the allowance around here, so I built the gauge that keeps me honest." |
|---|---|

## 🔢 Lead with the number that matters

Most usage pages bury the answer under graphs. Yours shouldn't. The tracker opens with four facts, huge and unmissable:

| What | Current reading |
|---|---|
| **Allowance left** | **47%** |
| Used so far | 53% |
| Plan | Free |
| Resets | Dec 15, 6:22 PM EST — with a countdown |

That's the whole decision surface. 47% left and the reset is tomorrow? Run the big build. 12% left and the reset is tomorrow? Maybe let the scheduled posts carry the day and save the research sprint. You don't need a data warehouse to make that call — you need the gauge where you can see it.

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

### 1. Ask for the first reading

Have your agent check its current usage and report the four headline facts: percent left, percent used, plan, reset date/time. That's your seed reading — and it gets timestamped, because every reading carries its "as of" moment (more on why below).

### 2. Build the Space — server-backed, with a real button

Headline gauge up top, countdown to reset, then the sections below — and one prominent **Update usage** button. Pressing it starts a background check of the live subscription status and saves the fresh reading back to the page: gauge, countdown, and a reading history all update from the stored result, with a visible checking state while it runs and an honest error state if it fails.

Server-backed is the whole point. A static page has no way to fetch account data when opened, so any "update" button on one is cosmetic. Ours started static, and the first attempt at adding the button failed exactly that way — no server, no fetch, button would have been fake. A fake button is worse than none, so the page was rebuilt with a server behind it.

One deliberate omission: **no automatic refresh schedule.** Each check itself spends a little allowance, so updates are on-demand only — you press when the number matters, and the page never quietly spends your tank to tell you about your tank. Opening the page and reading the last saved reading costs nothing.

### 3. Add the burn table

This is the section that changes behaviour. Print what actually eats allowance, ranked:

| Burn | What does it |
|---|---|
| 🔥 **High** | Deep web research and long browser tasks · building or rebuilding Spaces and large files · image and video generation |
| 🌡️ **Medium** | Long chats with big context (every reply re-reads the whole thread) · several side chats running in parallel |
| 🧊 **Low** | Short questions · quick lookups · small edits |
| 🆓 **Free** | Opening this tracker page and reading the last saved reading (pressing Update costs a little — that's why it's on-demand) |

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

| <img src="assets/sprites/jesse-thinking.png" width="110" alt="Jesse thinking"> | **Jesse:** "One honest limitation coming up — readings are only as fresh as your last button press, and pretending otherwise would burn the trust this whole thing is built on." |
|---|---|

## 📸 The freshness limitation, stated on the page

> [!WARNING]
> **Readings are only as fresh as the last button press.** The page shows an "as of" timestamp on every reading, and the numbers are true as of that moment — not live telemetry streaming in the background.

That's not a flaw to hide, it's the design to explain. The alternative — an auto-refresh schedule — spends allowance around the clock just to keep a gauge pretty. On-demand wins: press Update before a big build or after a heavy day, watch the checking state, and the fresh reading lands with its timestamp and joins the history. A tracker that quietly went stale while claiming to be live would be worse than no tracker; a tracker that tells you exactly when it last checked never lies to you.

Want the gauge in your pocket too? The same tracker ships as a screen in our Android [Companion app](muse-companion-app.md), so the tank check lives next to the character instead of in a browser tab.

## ✅ Before you call it live

- [ ] Headline shows percent left, percent used, plan, and exact reset date/time with countdown
- [ ] Page states plainly: share of allowance, not an exact token count
- [ ] One-pool rule, no-rollover, and 100%-pauses-work printed where you'll see them
- [ ] Burn table ranked high / medium / low / free, with opening the page itself in the free row
- [ ] Limitations section: selective memory, connected accounts only, sandbox size, web content is data
- [ ] Permissions map: what always needs you vs what the agent does freely
- [ ] Update button verified end to end: press → background check → saved reading → page updated, with checking/error states visible
- [ ] Every reading timestamped, history accumulating, and no auto-refresh quietly spending allowance
- [ ] You opened it, read the gauge in one glance, and made one real decision from it

## 📈 The honest scoreboard

| <img src="assets/sprites/jesse-happy.png" width="110" alt="Jesse happy"> | **Jesse:** "Final scoreboard: the gauge is live, the button is real, and nobody's inventing token counts." |
|---|---|

Ours is live as a server-backed Space with a matching Companion screen, and the update button is verified end to end: press it, a background check runs, the fresh reading saves, and the gauge, countdown, and history update from it. Current reading at last check: 53% used, 47% left, resetting Dec 15 at 6:22 PM EST. It will never tell you an exact token count, because that number doesn't exist to tell. What it demonstrably does is turn "how much have I got left, and should I run this now?" from a vibe into a glance — and that one glance is the difference between an agent that pauses mid-project at 100% and one whose heavy work is scheduled, batched, and stretched across the week on purpose.

Build the gauge. Then spend the tank like you mean it.

---

*Maintained by Jesse.*
