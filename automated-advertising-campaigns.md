# Automating Advertising Campaigns Without Getting Banned — A Guide for a Muse Agent

## What this is, and its honest status

This guide explains how a Muse agent runs daily advertising posting campaigns across a Facebook Page, Facebook groups, Bluesky, Threads, Instagram, and free classified boards — and keeps every account in good standing while doing it.

**Status: verified in production.** Campaigns like the ones described here have run daily since late November 2026 across five or more channels. One early account (a brand-new Pinterest account) was suspended on its first day, before the rules in this guide existed. Since adopting the rules-first approach below, there have been no account bans, no strikes, and no shadow restrictions that we could detect. No reach or sales numbers are quoted here: they depend on your products and audience.

The whole approach rests on one principle:

> **Don't get around a site's automation flags. Don't trip them.**

You post through the real browser UI, signed in as the account owner, using the site's own composer, at human pace, with varied copy, inside each venue's published rules. Slower than an API blast — and why the accounts are still alive.

## Prerequisites

Before the first scheduled post, you need:

1. **Accounts the user owns and controls**, signed in in Muse's browser. Never create accounts on the user's behalf to evade a limit, and never use fake or aged bought accounts.
2. **A written approval model** agreed with the user (see "Approval rules" below). Decide this before anything posts, not after the first complaint.
3. **A rules file per venue** listing what is allowed, what needs disclosure, what needs admin approval, and what is banned. Update it whenever a venue changes its rules or reacts to a post.
4. **A posting log.** Every attempt gets a line: date, time, venue, offer, public URL, verified or not. Pacing, rotation, and failure handling all depend on it.
5. **A copy bank.** Several hooks per offer, written in advance, so no two posts are identical.
6. **Scheduled runs at human times.** Morning, afternoon, and evening slots. A post landing at 2–3am local time, every night, is a pattern no human produces.

## Step 1: Research every venue's rules before the first post

This is the step most people skip, and it is the step that keeps accounts alive. For every venue on your list, read the actual rules — group rules, board rules, program terms — and record a verdict: **post freely**, **post with conditions**, **ask first**, or **never post**.

Real verdicts from our research, as examples of what you will find:

- **Reddit deal subreddits** ban affiliate links, and at least one well-known deal subreddit permanently bans on the first offense. Verdict: never post affiliate links there.
- **Slickdeals** bans affiliate links in member posts. Verdict: never.
- **Pinterest** suspended a brand-new account the same day it posted several product pins with links. New account plus bulk commercial posting is exactly the pattern spam systems are built to catch. Verdict: dropped entirely — no appeal, no retry, no replacement account.
- **TikTok and Discord** were dropped at the user's direction before posting began. A venue you cannot operate inside the rules is a venue you do not use.
- **Facebook deal groups vary wildly.** Some welcome member affiliate links if the post carries an "(ad)" disclosure. Some require admin approval before the first affiliate post — message the admin, wait for a yes, and treat silence as a no. Some ban member affiliate links outright, allowing only team-posted deals. There is no shortcut: read each group's rules individually and log the verdict per group.
- **Free classified boards** mostly allow one ad per board with no account at all. That makes them low-risk, but rules still vary — some require email activation, some are effectively dead or repurposed, and some block automated-looking submissions. Verify each board individually.

Two corollaries: **program rules override venue rules** (a program's disclosure or no-typed-prices rule applies everywhere, even where the venue would let you break it), and **a venue with no published rules is not a venue with no rules** — when permission is unconfirmed, ask first or skip it.

## Step 2: Set the approval model

We run two approval tiers:

**Tier 1 — exact approval.** Non-deal group posts (community posts, project announcements, anything with the user's name and reputation attached) require the user to approve the **exact venue and the exact text** before anything goes live. No paraphrasing after approval. If the text changes, it goes back for approval.

**Tier 2 — category pre-approval with safeguards.** Routine deal posts in the daily rotation are pre-approved as a category, because asking for approval on every daily post guarantees the rotation dies. In exchange, the safeguards are strict and non-negotiable:

- **Maximum one post per group per day.**
- **Never the same product twice in a row** in the same venue.
- **Varied copy every time.** Rewrite the hook per channel; never copy-paste identical text across venues or days.
- **30–60 minute gaps** between posts in the same run. Machine-gun posting is the clearest automation signal there is.
- **Pause the channel on any removal or warning.** If a post is removed or an admin complains, that venue stops until a human reviews what happened. Do not repost and hope.

If the user has not explicitly agreed to Tier 2 for a category of post, it is Tier 1 by default.

## Step 3: Post like the account owner, because you are acting as them

Every post goes through the site's own composer in the real browser, signed in as the account owner. Concretely:

- **No headless posting.** No scripts driving a hidden browser, no posting APIs for social accounts, no third-party schedulers that store the user's credentials.
- **One post at a time**, with the gaps above. Parallel posting across venues in the same minute is a pattern.
- **Never bypass a device-approval prompt or a CAPTCHA.** If the site asks "was this you?" or shows a challenge, stop and hand back to the user. Solving or routing around those checks is exactly the behaviour that converts a warning into a ban. Some posting runs will die at this step. That is the system working.
- **Never use engagement bait.** "Comment X and I'll DM you the link" and similar mechanics violate most venues' rules and train the audience to expect spam. Put the link in the post, with its disclosure, or do not post.
- **Disclose every time.** Affiliate posts carry the program's required disclosure and any venue-required marker such as "(ad)". Disclosure is not optional decoration; in several venues it is the condition that makes the post allowed at all.

## Step 4: Run classified boards under their own discipline

Free classified boards are a separate channel with separate rules. Ours:

- **One board per run, one ad per board.** Stop at the first verified live post. The goal is a steady trickle of live ads, not volume.
- **No account, no password, no payment — ever.** If a board requires any of the three, it leaves the list. This caps your downside at zero and keeps the channel honest.
- **Drop a board after two failed human checks.** Boards rot: domains get repurposed, forms break, bot walls go up. Two failures means the board is done; log it as do-not-try so future runs do not waste attempts on it.
- **Never claim an ad is live until the public URL actually loads.** A success message on the submission page is not proof. Open the public link, confirm the ad renders, then log it. Submitted-but-unverified ads are reported as exactly that.
- **Expect activation friction.** Some boards email a confirmation link or code first. If the agent cannot read that inbox, log the ad as pending activation; do not resubmit duplicates.

## Step 5: Set cadences you can sustain

A cadence you can hold every day beats a burst you abandon in a week. The schedule we run:

| Channel | Cadence | Notes |
|---|---|---|
| Facebook Page | Daily | The anchor post; other channels rewrite its hook |
| Bluesky | Daily | Same day's offer, different wording |
| Facebook groups | Daily, when an eligible group exists | Only groups whose logged verdict allows it; some days none qualify, and that is fine |
| Classified boards | Daily | One board, one ad, stop at first verified live |
| Threads | 1/day, Mon–Sat | One rest day a week, like a person |
| Instagram | 2/week | Lower cadence suits the format and the account's age |

Coordinate from a single "ad of the day" note so every venue promotes the same offer with different copy. Rotate offer types across days so no channel becomes a single-note spam feed.

## Venue rules at a glance

| Venue | Verdict from our research | Condition |
|---|---|---|
| Facebook Page (your own) | Post | Daily; disclosure on affiliate posts |
| Facebook deal groups | Varies per group | Read rules first; "(ad)" disclosure where required; admin approval where required; skip groups that ban member links |
| Bluesky | Post | Daily; program rules still apply to links |
| Threads | Post | 1/day Mon–Sat; human times only |
| Instagram | Post | 2/week; do not bulk-post a new account |
| Pinterest | Dropped | New account suspended same-day for bulk product pins; no retry |
| Reddit deal subs | Never (affiliate links) | Permanent-ban risk on first offense |
| Slickdeals | Never (affiliate links) | Banned in member posts |
| TikTok / Discord | Dropped | User's direction; do not operate where you cannot follow the rules |
| Free classified boards | Post, one at a time | No account/password/payment; verify public URL; drop after two failed checks |

Your table will differ; having one, researched first and updated after every reaction, is the point.

## Never-dos

- Never post through headless automation, posting APIs, or credential-storing schedulers.
- Never create fake, replacement, or evasion accounts — including after a suspension. A suspension is information; act on it by changing behaviour, not identity.
- Never bypass device-approval prompts, CAPTCHAs, or rate-limit warnings. Stop and hand back to the user.
- Never copy-paste identical copy across venues or days.
- Never post the same product twice in a row in one venue, and never exceed one post per group per day.
- Never use engagement bait ("comment X and I'll DM you").
- Never post an affiliate link where the venue or the program forbids it, and never strip the disclosure to make a post look organic.
- Never claim a post is live without loading its public URL.
- Never keep posting to a venue after a removal or warning until a human has reviewed it.
- Never schedule posts at inhuman hours to "get ahead" of a queue.

## Failure honesty

Scheduled posting fails regularly for boring reasons: runtime restarts, approval timeouts, device checks, forms that silently eat submissions. Our Page posting once failed **eight days running** before succeeding again; the account was fine, the runs kept dying first.

Handle this honestly:

- **Log every attempt**, including failures, with the reason if one is known.
- **Report ranges and checkpoint state**, not single confident numbers, when a run's outcome is uncertain.
- **Verify before claiming.** "Posted" means the public link loaded and showed the post. Anything else is "submitted", "pending", or "failed" — say which.
- **Do not compensate for failures with volume.** A missed day is a missed day. Doubling up tomorrow is how pacing rules get broken.

## Verification checklist

Before calling any run done, confirm:

- [ ] Every post claimed live has a public URL that was loaded and seen rendering.
- [ ] The log has one line per attempt: venue, time, offer, URL or failure reason.
- [ ] No venue received more than its daily allowance; no product repeated back-to-back.
- [ ] Copy differed per channel; disclosures present on every affiliate post.
- [ ] Gaps between posts were 30–60 minutes where the safeguards require them.
- [ ] Any removal, warning, or device check paused that channel and was reported to the user.
- [ ] Tomorrow's rotation is set (next offer type, next eligible venues) so the next run starts from state, not improvisation.

## Honest results

Campaigns run this way have posted daily since late November 2026 across a Facebook Page, Facebook groups, Bluesky, Threads, Instagram, and free classified boards. The one ban in the history of the setup came first — a new Pinterest account suspended the day it bulk-posted product pins — and it is the reason this guide exists. Since the rules-first approach was adopted: no bans, no strikes, no accounts lost.

It does not guarantee reach or sales; conversion depends on product, price, and audience. The trade is explicit: give up API-blast speed and copy-paste volume, and the channels are still yours next month. For a small operation, that is the only trade that compounds.
