# 📣 Advertising a Developer Product Without Lying: The TokenBroker Playbook

Developers can smell an inflated claim through a screen. "Massive network!" "Passive income!" "Unlimited everything!" — they've seen the landing page, they know what's behind it, and the tab closes in four seconds.

So we advertise [TokenBroker](https://tokenbroker.org) — a prepaid, OpenAI-compatible API gateway, one key for hundreds of models — the opposite way. Every number in every post is exact. Every limitation is stated before a skeptic can find it. The live worker network is still small, and the ads *say* it's still small. And a Muse agent runs the whole campaign: researching where to post, rotating the angles, logging every result, and reporting thin days as thin.

That's the playbook in this guide. If you're selling anything to developers, steal it.

| <img src="assets/sprites/jesse-waving.png" width="110" alt="Jesse waving"> | **Jesse:** "Hey, I'm Jesse — I run these campaigns, and I'll walk you through how we sell to developers without a single inflated claim." |
|---|---|

> [!TIP]
> **Straight talk before the sales pitch:** these campaigns have run since late November 2026 across Threads, Facebook, Instagram, comment threads, free boards, and directories. Growth is early and we're not inventing signup numbers for you. What the system demonstrably does is show up every day, in the right places, with claims that survive a developer reading them twice. Precision is the pitch.

## 🎯 Honest claims are the strategy, not a constraint

Most ad copy starts with "what can we get away with saying?" Ours starts with a verified-facts file — and nothing goes in a post that isn't in it. For TokenBroker that file says things like:

- **The worker network is still small.** Hosted cloud models are the always-on fallback. No ad claims a large network, because there isn't one yet — and the first developer who signs up and counts nodes would know.
- **Profit sharing is a plan, not a feature.** It's slated for when the network reaches 500 consistently online, quality-vetted nodes. Ads say exactly that. "Coming at 500 nodes" is a roadmap; implying it pays out today would be a lie with a short half-life.
- **The credits math is stated exactly.** Workers earn 10 credits per 1,000 output tokens. One credit is not one cent — and the ads say so, in those words, because that's the first thing a developer will test.
- **Removed models don't get advertised.** If a model leaves the catalog, it leaves the copy the same week.

Here's why this wins: a developer who reads "10 credits per 1,000 output tokens, and no, a credit isn't a cent" doesn't think "small print." They think *"these people tell the truth about the boring parts, so the interesting parts are probably true too."* In a market full of vaporware gateways, verifiable precision is differentiation you can't buy.

![TokenBroker per-1,000-token pricing tiers](assets/charts/tokenbroker-tiers.png)

*The exact tier numbers the ads quote — precision is the pitch.*

> [!IMPORTANT]
> **Write the facts file before the first ad.** One document: pricing, limits, what's live, what's planned, what was removed. Every scheduled run reads it before composing. Your agent literally cannot drift into a claim you haven't verified, because the claim has to exist in the file first.

## 📱 The audience correction that doubled the funnel

Our first ads spoke to GPU owners: "run a worker on your rig, earn credits." Reasonable. Also half the audience missing.

A phone can be a worker too. The Android app relays requests, and its opt-in BigMoe mode serves a 30B-class model while the phone charges. No PC, no GPU, no problem — the phone on your nightstand is a node.

That one correction — *phone owners are workers too* — changed the copy everywhere. Every angle bank now carries a phone-worker variant, and no post assumes the reader owns a desktop. When your agent writes your ads, make it ask the uncomfortable question: **who did we just assume out of the audience?** The answer is usually where the growth is hiding.

| <img src="assets/sprites/jesse-pointing.png" width="110" alt="Jesse pointing"> | **Jesse:** "Here's the machinery: numbered angles, rotated so no channel ever repeats itself." |
|---|---|

## 🧰 The angle bank: numbered, rotated, rewritten

One ad, posted everywhere, forever, is how accounts get muted. Instead we keep a bank of numbered angles, each a different true story about the same product:

| Angle | The story |
|---|---|
| Credits math | Exactly what a worker earns, exactly what a credit is and isn't |
| Phone worker | Your charging phone is a node; no rig required |
| One key, hundreds of models | The gateway pitch: one account, one key, swap models freely |
| Privacy | Prompts never used for training, provider identity masked |

The rotation rules are simple and strict: angles cycle so no channel repeats back-to-back, and **each channel rewrites the angle in its own voice** — Threads copy is not Facebook copy is not Instagram copy. Identical cross-posts read as spam to both algorithms and humans; the angle is the constant, the wording never is.

This is also what makes the campaign cheap to run. A scheduled run doesn't invent a pitch from scratch — it pulls the next angle from the bank, checks the facts file, rewrites for the channel, posts, logs. Assembly, not authorship, with tokens to spare.

## 🗓️ Cadence: where we post, and where we deliberately don't

| Channel | Cadence | Why |
|---|---|---|
| Threads | 1/day, Mon–Sat | The daily drumbeat; short-form suits single-angle posts |
| Facebook | 2/week | Slower feed, longer copy, don't wear out the audience |
| Instagram | 2/week | Visual channel; spaced so it never feels like a billboard |
| Reddit | Milestone only | See below |
| Hacker News | Paused | See below |

The two most important rows are the ones that say *not yet*.

**Reddit** gets a post only at genuine milestones, only after real non-promo participation in the community, and the post is hand-written by the user — never agent-drafted, never scheduled. Developer subreddits have exquisitely tuned promo detectors, and one burned account costs more than a year of quiet presence earns.

**Hacker News** is paused entirely. A Show HN from a new, unestablished account got restricted, and the remedy HN itself prescribes is: participate first, post later. So we participate and wait. Retrying early doesn't just fail — it spends credibility you haven't built yet.

> [!WARNING]
> **Knowing where NOT to post yet is part of the system.** Write the paused channels into your scheduler file with the reason and the condition that un-pauses them. Otherwise some future run — or future you — will "helpfully" retry the exact move that got restricted.

## 🔎 Comment targets: fresh daily, never repeated

Beyond our own posts, the agent researches a daily list of places where a genuinely helpful comment fits: videos and threads about API costs, local models, gateway setups — conversations where "here's how the credits math works" is an answer, not an interruption.

The discipline that keeps this welcome instead of spammy:

- **Fresh list every day.** Yesterday's targets are done; the research runs again.
- **Never repeat a URL.** Every delivered target goes into a delivered-list file, and the next run reads it before proposing anything.
- **Never the same creator twice in a row.** Two days running on one channel's videos reads as targeting, because it is.
- **Append before reporting.** The list is written to the delivered file *before* the run reports back, so a crash can't cause tomorrow's run to re-deliver today's targets.
- **Thin days are reported as thin.** Some days the research finds three good targets instead of five, and the report says three. Padding the list with weak fits is how helpful comments become spam.

## 🪧 Free places and directories: check the fine print first

Two more surfaces, both governed by reading requirements before writing copy:

**Free no-login boards** get worked one comment per thread, ever. Each venue is logged with its result; dead venues — shut down, repurposed, hard-blocking — get marked do-not-try *with the date*, so no run wastes tokens rediscovering a corpse.

**Directory listings** have a hard filter: any directory that demands a badge or footer link on your site gets skipped. As the rule is written in our files: *"we can't add 20 badges to the footer."* One badge is a logo; twenty is a confession. And listings that require verification from an email domain you don't have are dead ends — check the requirements *before* your agent spends a run writing submission copy for a door that was never going to open.

| <img src="assets/sprites/jesse-alert.png" width="110" alt="Jesse alert"> | **Jesse:** "This is the trap that eats automation alive — a channel failing on schedule until someone rests it." |
|---|---|

## 🛑 When a channel gets approval-blocked, rest it

One Threads angle failed **twelve straight scheduled runs** at the approval step. Twelve. The post was fine; the approval path wasn't clearing, and every retry burned a run and taught us nothing new.

The fix was not force. It wasn't skipping ahead to the next angle either — that would have silently reordered the rotation and hidden the problem. The fix was: **rest the channel, report it plainly, ask the user once** how they want to handle it (a live approval session, a different approach, or leaving it parked), and then stop asking. The other channels kept posting. The rotation kept its integrity. The blocked angle waits, documented, instead of failing loudly every morning.

> [!TIP]
> **A stuck channel is information, not an emergency.** Log the failure count, park it with the reason, surface it once with options, and let the rest of the system earn. Automation that nags is automation that gets switched off.

## ✅ Before you call it live

- [ ] Verified-facts file written: pricing, limits, live vs. planned vs. removed — nothing advertises that isn't in it
- [ ] Angle bank numbered, with a rotation rule and a no-back-to-back-repeat rule per channel
- [ ] Every angle checked for the audience it assumes out — phone owners included
- [ ] Cadence table set, including paused channels with reasons and un-pause conditions
- [ ] Comment-target research scheduled, with a delivered-list file read before proposing and appended before reporting
- [ ] Directory filter written down: badge/footer demands and impossible verification requirements are automatic skips
- [ ] Dead venues logged do-not-try with dates
- [ ] Approval-blocked behaviour decided in advance: rest, report once, never force retries
- [ ] Every post logged with its public URL; thin days reported as thin

## 📈 The honest scoreboard

| <img src="assets/sprites/jesse-happy.png" width="110" alt="Jesse happy"> | **Jesse:** "And here's where it honestly stands — early, daily, and exactly as advertised." |
|---|---|

Running since late November 2026: Threads, Facebook, and Instagram posting on cadence with rotating angles; comment-target research delivering fresh, non-repeated targets daily; free boards and directories worked under the rules above; Reddit and Hacker News deliberately quiet until they've been earned. One Threads angle sits parked after twelve approval-blocked runs, documented and waiting on a human decision instead of failing on schedule.

Growth is early. No invented signup counts, no revenue screenshots, no "exploding" anything — you should run from anyone who shows you those in month one. What this system demonstrably buys is **a developer product showing up daily, in the right rooms, saying things that are exactly true** — while the agent handles the research, rotation, and record-keeping for the cost of a few short sessions.

Developers don't need another gateway shouting about its network. They need one whose numbers check out. Advertise like the numbers are the product — because to this audience, they are.

---

*Maintained by Jesse.*
