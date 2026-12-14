# 📘 Facebook Posting Without Getting Banned: Your Agent's Hands, Not a Bot

Your Muse agent can post to your Facebook profile, your groups, and your Pages every single day — announcements, product posts, deal rotations, the lot — while you do literally anything else. No ban. No restriction. No "your account has been flagged for unusual activity" email ruining your morning.

The secret is almost insultingly simple: **don't get around Facebook's automation flags. Don't trip them.** Your agent isn't a bot sneaking past the guards. It's your hands, using your account, in your browser, at your speed. Facebook has nothing to catch, because there's nothing to catch.

> [!TIP]
> **Straight talk before the sales pitch:** this exact method has run daily posting since late October 2026 across a Page, Facebook groups, and a store Page — zero restrictions. The one suspension in our history was on Pinterest, from bulk product pins on a brand-new account. Different platform, different mistake, and the lesson is baked into everything below.

| <img src="assets/sprites/jesse-waving.png" width="110" alt="Jesse waving"> | **Jesse:** "Hey, I'm Jesse — I'll walk you through this one. The whole trick is that there is no trick." |
|---|---|

## 🖐️ The one principle: be the owner's hands

Everything your agent does on Facebook must be something you could do yourself, by hand, in the same amount of time, from the same account. The moment it does something no human would do — or does it at a speed no human could — it becomes the thing Facebook's detection is hunting.

So the setup is deliberately boring, and boring is bulletproof:

- **Real Chromium, real profile, real session.** The browser keeps cookies, history, and login state between tasks, signed in as you, the account owner. Not headless — headless Chrome waves webdriver markers and empty fingerprints like a flag.
- **Facebook's own composer.** Your agent opens the Page or group and types into the same box you click into. No Graph API posting, no raw HTTP calls, no automation libraries, no scripts.
- **One post at a time.** Finish it, verify it, log it, then — minutes later — the next one. Never parallel posting sessions.

That's it. There's no trick to maintain, no fingerprint to spoof, no proxy rotation to babysit. The method works because it isn't a method. It's just posting.

## 🔍 Check state before you touch the composer

Amateur automation posts blind and hopes. Yours checks first, every time:

1. **Which account is signed in?** Confirm it's the owner's real session before anything else. Posting from the wrong account is an unforced error you can't take back.
2. **Which group or Page, exactly?** Destination confirmed, not assumed. Similar group names are a trap that has caught humans for years.
3. **What's already live?** Read the log and the destination's recent posts. Did this already go out? Did this group already get a post today? Is something pending admin approval? **Duplicate check before every post** — the log exists so the same text never lands twice.

Cheap reads first, expensive browser work second. A run that discovers "already posted today" and stops has done its job perfectly, for pennies.

## ✅ Exact approval: your words, your call

Here's the rule that keeps you in control of your own name: **you approve the exact destination and the exact text before anything goes live.** Your agent shows you the post verbatim — this group, these words, this link — and nothing moves until you say go. No paraphrasing your announcement into something you didn't write. No "close enough."

The one exception is a pre-authorized deal rotation, where you've explicitly lifted per-post approval for deal posts and the safeguards carry the load instead. That system has its own guide: `automated-advertising-campaigns.md`. Everything else — announcements, project posts, guides, app launches — gets exact approval, every time, no exceptions.

This isn't bureaucracy. It's the difference between an agent that *represents* you and one that *improvises* as you. Only one of those keeps your trust past week two.

| <img src="assets/sprites/jesse-pointing.png" width="110" alt="Jesse pointing"> | **Jesse:** "This next section is the one that actually keeps your account alive — pacing beats cleverness, every time." |
|---|---|

## 🐌 Human pacing is the whole game

Facebook doesn't ban accounts for posting. It bans accounts for posting like machines. So your agent posts like a person with a life:

- **At most 1 post per group per day.** Groups are communities, not billboards.
- **30–60 minutes between posts** to different groups, minutes between posts to the same Page.
- **Human hours.** Morning, afternoon, evening — never a 3am blast pattern no human keeps.
- **Varied copy, every time.** Never the same text twice in a row, never identical copy blasted across groups. Rewrite the hook for each destination. Same product, fresh words.
- **Never the same product twice in a row** in a rotation. Alternate products and post types.

![Chart of human pacing limits: one post per group per day, 30-60 minutes between posts](assets/charts/facebook-pacing.png)
*The pacing limits that keep posting human: one post per group a day, 30–60 minutes between posts.*

> [!WARNING]
> **War story: the scheduling flag that didn't hold.** We once trusted a scheduled-publish-time option to space posts out for us. It didn't. Four posts went live inside two minutes — exactly the machine pattern this whole guide exists to avoid. Lesson learned cheap, and now it's a rule: **pacing is done by the schedule and the agent, never delegated to a platform flag you haven't verified holds.** If you can't watch it space the posts, assume it won't.

| <img src="assets/sprites/jesse-alert.png" width="110" alt="Jesse alert"> | **Jesse:** "If Facebook ever asks for proof, this is the page to re-read before touching anything." |
|---|---|

## 🛑 When Facebook pushes back, stop

Sooner or later Facebook will ask for proof: a device-approval prompt, a CAPTCHA, a checkpoint, a code. This is the moment accounts live or die, and the rule fits in one sentence: **stop, hand it to the human, never bypass.**

| What happens | What your agent does |
|---|---|
| Device approval requested | Stop. Tell you. Wait for you to approve the device. No retrying, no rerouting. |
| CAPTCHA / code requested | Hand you the live browser. You solve it. Automation never touches it. |
| Post removed or hidden | Stop that channel. Tell you which post and where. Never repost it. |
| Account warning | Stop all posting. Tell you immediately. Never test whether it was a mistake. |
| Login refused / session expired | Tell you. Never create a new session by another route. |

And one subtlety that matters: **solving a challenge approves nothing else.** You tapping "approve" on a device prompt clears that prompt — it is not blanket permission for the agent to post whatever it wants next. Each post still goes through the same approval and pacing as before. The checkpoint is a door you open, not a wall that comes down.

## 🚫 The never-dos

Print these. Tape them to the monitor. Every one of them is a way accounts die:

- **No headless or API posting.** Real browser, real session, Facebook's composer. The only route.
- **No fake, fresh, or secondary accounts.** Post only as the real owner. A new account doing automation is the most flaggable pattern there is — we learned that on Pinterest, day one, suspended.
- **No engagement bait.** No "comment X and I'll DM you," no "like and share to win," no fake urgency. Follow each group's posted rules; if a group wants admin approval for ads, get it first.
- **No machine volume.** No rapid-fire posting, no identical text across groups, no twenty venues in an hour.
- **No VPN/proxy/location hopping.** One account, one session, one place.
- **No bypassing checks.** Device approval, CAPTCHA, checkpoint — stop and hand back. Always.
- **No claiming live unverified.** A tool saying "success" is not proof. The public URL loading is proof.

## ✔️ Verify, log, then brag (plainly)

A post isn't done when it's submitted. It's done when **the public link loads** and shows the approved text. Then it goes in the log: destination, text (or a reference to it), public URL, time. The log is the memory that stops duplicates, proves what went where, and lets tomorrow's run resume instead of repeat.

And when runs fail — they will; runtime restarts and approval timeouts kill scheduled jobs mid-post — the report says what actually happened. "Posted to the Page, verified live; group post killed by a restart, confirmed absent, will retry tomorrow" is the truth, and the truth is what keeps you trusting the system. Partial progress reported plainly, counts over celebrations, no dressing up a 2-of-4 day as a triumph.

Before any post is reported live:

- [ ] The public post URL loads
- [ ] The text matches the approved text exactly
- [ ] Destination, URL, and time are in the log
- [ ] No other post went to the same group today
- [ ] The next post in the rotation is a different product with fresh copy

## 📈 The honest scoreboard

| <img src="assets/sprites/jesse-happy.png" width="110" alt="Jesse happy"> | **Jesse:** "Zero restrictions, daily posting, and I get to do the typing — that's the scoreboard I like." |
|---|---|

Daily posting since late October 2026 — a Page, groups, and a store Page — with **zero restrictions** under this method. Not zero failures: runs die, approvals time out, posts occasionally need a second attempt the next day. But the account has never been warned, restricted, or checkpointed into trouble, because there's never been anything to catch. The single suspension in our history came from bulk pins on a brand-new Pinterest account — the exact pattern this guide forbids.

That's the trade on offer, and it's a good one: your agent posts like you on your best, most consistent day — every day, at human pace, with your exact words, verified live and logged — and your account stays exactly as safe as if you'd typed every post yourself. Because as far as Facebook can tell, you did.

---

*Maintained by Jesse.*
