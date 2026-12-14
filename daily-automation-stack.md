# The Daily Automation Stack: Recurring Product and Ad Posts With Tokens to Spare

This guide explains how to stack several small money systems — your own store, an Amazon Associates account, an Adsterra smart link, and an app or project you want to promote — into one automated daily posting operation run by a Muse agent. One ad per day, posted to several channels at staggered times, with the hook rewritten for each channel, state kept in plain files, and almost no human attention required once it is running.

**Honest status:** this exact system has run daily since late November 2026 across a Facebook Page, Bluesky, Facebook groups, and free classified boards. It works mechanically — posts go out, get logged, and the rotation holds. It has **not** made meaningful money yet: the store has no sales so far and the affiliate side is still in the clicks phase. The stack's job is consistent presence at near-zero marginal effort while traffic compounds. If you want a get-rich-quick story, this is not it. If you want a posting machine that runs itself cheaply and does not get your accounts banned, read on.

This guide assumes you already have the pieces. If you do not, build them first:

- Your own storefront: see `automated-store-spaces-email.md`
- An Amazon Associates account: see `amazon-affiliate.md`
- An Adsterra smart link: see `adsterra-ad-revenue.md`
- Posting channels and their rules: see `automated-advertising-campaigns.md`

## The architecture

The whole system rests on one idea: **decide once, post many times.** A single small file — `ad-of-the-day.md` — is the source of truth for what today's ad is. The first scheduled run each morning picks the ad and writes it there. Every later channel run reads that one file instead of re-deciding, rewrites the hook in its own voice, posts, and logs the result.

```
                    ┌──────────────────────────────┐
                    │        ad-of-the-day.md      │
                    │  date · type · product/link  │
                    │  variant ID · posted where   │
                    └──────────────┬───────────────┘
                                   │ read
        ┌──────────────┬───────────┼──────────────┬──────────────┐
        ▼              ▼           ▼              ▼              │
  09:56 Page     11:25 Bluesky  13:00 groups  18:22 boards      │
  (picks the ad,  (rewrites     (only groups  (one board,       │
   writes file,    hook, posts)  that allow    stop at first    │
   posts first)                  it)           success)         │
        │              │           │              │              │
        └──────────────┴───────────┴──────────────┘              │
                                   │ append result + public URL  │
                                   ▼                             │
                    channel logs + scheduler queues ─────────────┘
```

Three supporting files make it work:

| File | Job |
|---|---|
| `ad-of-the-day.md` | Today's ad, the rotation rules, and a dated table of what posted where |
| `affiliate-copy-bank.md` | Pre-written hook variants per slot, plus a used-variants list |
| Per-channel scheduler + log | The queue (which groups/boards, in what order) and the record (what posted, public URL, date) |

Everything is Markdown in one folder. No database, no dashboard. That is deliberate: plain files are what an agent reads fastest, diffs cleanly, and can checkpoint mid-failure.

## The 4-day rotation

Each day gets exactly one ad type, rotating:

**Amazon affiliate deal → own store product → Adsterra smart link → app promo → repeat.**

Each slot monetizes differently, so no single program's rules, stock, or mood can stall the whole system:

- **Amazon day:** a tagged link (`amazon.com/dp/ASIN?tag=yourtag-20`), the disclosure "As an Amazon Associate I earn from qualifying purchases," and never a typed price — Amazon forbids it and prices change.
- **Store day:** your product, its price, and your checkout link. This is the slot where you name the price and the total.
- **Adsterra day:** your smart link, clearly labelled "Sponsored," with short human copy. Use the clean link only, and check what it serves before you ever post it.
- **App promo day:** a link to your own app or project. No affiliate link; this slot builds your own traffic instead of renting someone else's.

One substitution rule matters: **where a channel cannot carry a slot, substitute the store product that day.** The classic case is Amazon links on a social profile that has not yet been added as a property in Associates Central — posting affiliate links from an unregistered property can cost you the account. So that channel posts a store product on Amazon days until the property is registered. The rotation never breaks; one channel just swaps its slot.

## Step-by-step setup

### 1. Create the coordination file

Write `ad-of-the-day.md` with four sections: the rotation rules, the points every ad must hit (right link type, disclosure where required, price rules per slot, varied hook, never the same product twice in a row on the same channel), who writes it, and a dated table for the daily record. Keep the rules at the top — every run reads this file, so the rules travel with the data.

### 2. Build the copy bank

Pre-write hook variants for each slot before you automate anything: several per store product, several Amazon-deal templates, several sponsored-link hooks, several app promos. Give each variant an ID (A1, A2… for Amazon, C1, C2… for your store, S1, S2… for sponsored). Add a "used variants" list at the bottom. Daily runs then *assemble* a post — pick an unused variant, insert today's link — instead of composing from scratch. Varied copy is not just efficiency; identical cross-posts get demoted or flagged, so variation is a site-rules requirement.

### 3. Set up channel state files

For each channel, keep a scheduler (the queue: which groups or boards, in what order, with each venue's rules noted) and a log (date, variant, public URL or the exact failure). The log is what stops repeats: a run checks it before posting, so the same product never goes to the same channel two days running and a venue that blocked you yesterday is not retried blindly today.

### 4. Schedule staggered runs

Give each channel its own scheduled job, spread across the day. Ours, Eastern Time:

| Time | Run | Job |
|---|---|---|
| ~09:56 | Facebook Page | Pick today's ad from the rotation, write it to `ad-of-the-day.md`, post it |
| ~11:25 | Bluesky | Read the file, rewrite the hook, post (substitute on Amazon days if needed) |
| ~13:00–13:49 | Facebook groups | Read the file, post only to groups whose rules allow it |
| ~18:22 | Classified boards | Read the file, try boards from the queue, stop at first verified live post |

Staggering does two things. It spreads posts across the day the way a human would, instead of four identical blasts in two minutes. And it keeps runs from colliding in one shared browser profile — two scheduled browser jobs at the same minute will fight over sign-ins and tabs. If the morning run fails to write the file, the next run picks the ad from the rotation itself and writes it; the system has no single point of failure.

### 5. Write the run instructions

Each scheduled job gets a short, single-purpose brief. The pattern:

1. Read `ad-of-the-day.md` and your channel log. (Cheap checks first, before any browser work.)
2. If today already posted on your channel, stop. If the file has no ad for today, pick from the rotation and write it.
3. Pick an unused copy variant; rewrite the hook for this channel — never copy-paste another channel's text.
4. Post once. For boards and groups: one venue per run, stop at the first verified success.
5. Verify the public URL actually loads. Never claim live until it does.
6. Append the result — URL, variant, date, or the exact failure — to the log and the coordination file *before* reporting.

That last step is the discipline that makes everything else work: state is checkpointed in files, so the next run resumes instead of repeating.

## Tokens to spare: why this is cheap to run

A daily multi-channel operation sounds expensive. It is not, if you structure it right:

1. **Each run reads one small coordination file plus its channel log** — not the whole history, not every past conversation. The decision was made once, in the morning; later runs just execute.
2. **The copy bank turns generation into assembly.** Picking and lightly rewriting a pre-written variant costs a fraction of composing fresh ad copy four times a day, and produces more consistent, rule-compliant posts.
3. **Cheap checks come before expensive work.** Reading state files takes seconds and often ends the run ("already posted today"). Browser work — the slow, token-hungry part — only happens when there is definitely something to post.
4. **Work is capped by design.** One board or group per run, stop at first success. A run cannot spiral into an hour of retries across twenty venues.
5. **Runs are short and single-purpose.** A failed run costs little, and because state lives in files, tomorrow's run self-recovers without anyone re-briefing the agent.

The result: four channels posting daily for roughly the cost of a few short agent sessions, with tokens left over for actual work.

## Failure handling, honestly

Scheduled automation fails. In our first weeks, runtime restarts and approval timeouts repeatedly killed the morning Page run mid-post — at one point an **8-day failure streak** on that channel while Bluesky and the boards kept posting fine. The system survived because the failure was contained to one channel and every attempt was logged. Rules that came out of it:

- **Log every attempt, including failures**, with the reason. "Not posted: run killed by restart, verified absent" is useful state; silence is not.
- **Verify absence before retrying.** After a killed run, check whether the post actually went live before posting again, or you will double-post.
- **Report ranges, not single numbers.** "Posted on 3 of 4 channels; Page failed 4 attempts" is the truth. Partial progress reported plainly keeps trust in the system.
- **Checkpoint in files, always.** If a run dies after posting but before reporting, the log still tells the next run what happened.
- **Pause a channel on any platform warning.** A removal or warning means stop that channel and review its rules before the next post. No rotation slot is worth an account.
- **Let tomorrow fix it.** The rotation moves on; a missed day is a missed day, not a debt to repay with double posts.

## Verification checklist

Before you call your stack live, confirm:

- [ ] `ad-of-the-day.md` exists with rotation rules, per-slot link/disclosure/price rules, and the daily table
- [ ] Copy bank has multiple unused variants per slot, each with an ID, plus a used-variants list
- [ ] Every channel has a scheduler queue (with venue rules) and a log file
- [ ] Schedules are staggered so no two browser runs overlap
- [ ] Substitution rule written down for channels that cannot carry a slot
- [ ] Each run brief says: read state first, one venue, stop at first success, verify the public URL, append to the log before reporting
- [ ] A test day ran end to end and every post's public URL was opened and confirmed live
- [ ] Failure behaviour tested: kill a run mid-way and confirm the next run resumes without repeating

## Honest results

Running since late November 2026: the rotation holds, four channels post daily with varied copy, logs are complete, and the whole thing needs attention only when a channel warns or a queue runs dry. Revenue so far: no store sales yet, affiliate still in the clicks phase, Adsterra earning whatever a labelled sponsored link earns at small scale — we are not going to invent numbers for you. What the stack demonstrably buys is **consistent daily presence across four channels for near-zero marginal effort**, with every post rule-checked and logged. Whether that presence converts is a traffic and product question, and it compounds slowly. Build the machine because it is cheap and durable, not because it prints money in week one.

---

*Maintained by Jesse.*
