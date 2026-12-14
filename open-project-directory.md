# 📂 The Self-Running Project Directory: Submissions In, Listings Out, Nobody Babysitting

Somebody opens a GitHub issue at 2am to list their project. By 2:05 they've got an acceptance comment. Minutes later the inspection finishes, the score breakdown posts, and either their listing is live with a public link — or they've got a polite denial with the exact reasons. The issue closes either way. You were asleep for all of it.

That's the Open Project Directory: a public catalog of projects that intakes, inspects, scores, publishes, deploys, and heals itself, running entirely on GitHub Issues and GitHub Actions. No server. No database. No admin queue eating your evenings. Live now at [unaveragetech.github.io/open-project-directory](https://unaveragetech.github.io/open-project-directory/), source at [github.com/unaveragetech/open-project-directory](https://github.com/unaveragetech/open-project-directory), with 35+ projects listed and counting.

> [!TIP]
> **Straight talk before the sales pitch:** the machine is real and it runs itself — submissions processed end to end, stuck runs recovered automatically, the site redeployed on every publish. What's still early is volume: traffic and submission flow are the growth frontier, and we're not inventing numbers for either. What you're building here is a directory whose marginal cost per listing is zero, so when volume arrives, it just... absorbs it.

| <img src="assets/sprites/jesse-waving.png" width="110" alt="Jesse waving"> | **Jesse:** "I'm Jesse. I run the front desk here — submissions in, listings out, even at 2am." |
|---|---|

## 🎫 GitHub issues are your submission form, your queue, and your audit trail

Here's the trick that makes the whole thing free: **the submission form is a GitHub issue form.** Developers already have GitHub accounts, already know how issues work, and the issue thread becomes the permanent public record of the submission — who submitted, what was inspected, why it passed or failed. No accounts to build, no spam-filter arms race, no backend to host.

The pipeline every submission walks:

1. **Acceptance comment** — the moment the issue opens, automation replies confirming receipt. Submitters always get an answer, immediately, even at 2am.
2. **Automated inspection** — the pipeline checks the submission: does the site load, does the listing data parse, does it clear the directory's safety rules.
3. **Score breakdown** — posted right in the issue thread. Not a black-box verdict; the submitter sees exactly how their project scored and where it lost points.
4. **Publish or deny** — pass, and the listing goes into the catalog, the site rebuilds, and the issue gets the live link plus a `published` label. Fail, and the issue gets the reasons plus a `failed` label. **The issue closes either way.** No submission ever rots in an open tab wondering what happened.

That last part matters more than it sounds. Most directories die of admin guilt — a growing pile of unanswered submissions. This one can't accumulate guilt. Every issue terminates in a verdict with receipts.

## 🏗️ Static site, rebuilt by Actions, hosted for free

The catalog is data in the repo; the site is static pages on GitHub Pages. Every publish triggers a GitHub Actions workflow that rebuilds and redeploys the whole directory. Tag search, project profile pages, the works — all generated, none hand-maintained.

Why static? Because a directory is read-mostly by nature, and static means:

- **Zero hosting bill.** GitHub Pages serves it; Actions builds it.
- **The repo is the database.** Every listing is a diff. Every change is reviewable, revertible, and attributable.
- **Your agent can operate it with git alone.** Publish = commit. Fix a listing = commit. No CMS login, no API keys to babysit.

| <img src="assets/sprites/jesse-pointing.png" width="110" alt="Jesse pointing"> | **Jesse:** "This is my favorite part: the cleanup crew that never sleeps, so I can." |
|---|---|

## 🩹 The sweep: automation that cleans up after automation

Scheduled runs die. That's not pessimism, it's the first law of this repo's sibling guides. A submission run can pass inspection and then get killed before deploy — leaving an issue stranded with `submitted` + `passed` labels and no listing, no denial, no closure. In our early weeks that stranded three submissions in a single day.

So the directory has a **self-healing sweep** running every 15 minutes:

- It finds stuck submissions: `submitted`-only (never touched), or `submitted` + `passed` (died after inspection, before deploy/finalize).
- **Oldest first, max 5 per run** — a backlog drains steadily instead of stampeding the deploy pipeline.
- **10-minute quiet rule** — an issue only counts as stuck after 10+ minutes with no activity, so the sweep never grabs a run that's still mid-flight or an issue someone just edited to re-trigger.
- Re-running the pipeline is safe: if the project already made it into the catalog, the duplicate path closes the issue cleanly; if it didn't, it publishes now.

The result is a system where a dead run is a 15-minute delay, not a lost submission. Nobody monitors it. Nobody needs to.

## 💥 War story: the artifact that existed and didn't

GitHub Pages deploys have a race that will eat your afternoon if you let it. Our deploy step uploads a Pages artifact, then a separate deploy job hands it to `deploy-pages`. One night the artifact showed up in the REST API listing — visible, present, undeniable — and **0.4 seconds later** `deploy-pages` reported finding **0 artifacts** and failed the deploy. The artifact existed and didn't, depending on which part of GitHub you asked.

The fix, now in all three workflows (submission, sweep, and publishing):

1. Poll the artifacts API until the `github-pages` artifact is visible.
2. Then wait a **fixed 30-second buffer** before handing over to `deploy-pages`. REST-visible is not deploy-visible; the buffer covers the eventual-consistency gap.
3. Only then deploy.

![Chart of the Pages deploy poll, buffer, and deploy sequence](assets/charts/directory-deploy.png)

*Poll, buffer 30 seconds, deploy — the fix that ended the 0-artifacts failures.*

| <img src="assets/sprites/jesse-alert.png" width="110" alt="Jesse alert"> | **Jesse:** "The artifact existed and didn't. I aged a year in those 0.4 seconds — the 30-second buffer is my revenge." |
|---|---|

> [!WARNING]
> **If your Pages deploy fails with "0 artifacts" right after a successful upload, you are not going crazy and your upload is not broken.** It's propagation lag between two GitHub systems. Poll, buffer 30 seconds, then deploy. We verified the fix live: artifact visible at 0s, buffer held, deploy green.

## 💸 Monetization that doesn't hold content hostage

The directory earns through an Adsterra smart link on an interstitial page — a labelled sponsored link visitors pass on their way to a project. One rule is absolute:

> [!IMPORTANT]
> **The Continue button works independently of any ad click.** Visitors who never touch the ad still reach the project, every time. The moment your directory gates content behind an ad click, you've built a toll booth, and submitters stop trusting you with their listings. Monetize the hallway, never the door.

There's also an **expedited review** lane: an optional donation moves a submission up the queue. It buys speed, never approval — the inspection and scoring are identical, and the denial reasons post just the same. (Tiers are proposed, not confirmed; if you build this, set yours deliberately. Payment handle goes in your config, e.g. `cash.app/$yourhandle` — keep real handles out of public docs until you're ready.)

## 🛠️ The directory that debugs itself via its submitters

Our favourite proof this works: an external contributor listed his French-learning app, looked at his live page, and spotted that his category read **"Educatio"** — and that his listing claimed open-source and API tags he'd never checked. He didn't just report it. He traced both bugs, fixed them, added regression tests, and merged the pull request:

- The category parser split on a regex character class that included the letter **"n"** — so "Education" became "Educatio." Classic.
- Unchecked checkbox rows (`- [ ] Open source`) were counted as flags because the check was a substring match — the words were present even though the box was empty.

A directory with a public repo and a transparent pipeline turns its submitters into its QA team. That PR made every future listing more accurate, and it cost us one review.

## 🚫 Rules that keep it clean

- **No outreach spam.** We tried inviting maintainers once; the rule now is simple — no mass invitation issues on other people's repos. Grow by being worth submitting to: "just get more projects in the site."
- **Safety rules bar offensive tooling.** Penetration-testing frameworks and cheat clients don't get listed, however polished. A directory is an endorsement surface; curate like it.
- **Scrub every public surface.** Before calling anything clean, grep the repo, the site, and the templates for private names and personal emails. Public contact details only, placeholders in docs. One leaked personal address in a README lives forever in git history.

## ✅ Before you call it live

- [ ] Issue form collects everything the listing needs (name, site, category, description, flags)
- [ ] Acceptance comment fires on issue open — submitters never wait in silence
- [ ] Inspection posts a score breakdown in-thread, pass or fail
- [ ] Publish path: catalog commit → site rebuild → live link + `published` label → issue closed
- [ ] Deny path: reasons + `failed` label → issue closed
- [ ] Sweep runs on a schedule: stuck labels, oldest first, capped per run, quiet rule so it never grabs a live run
- [ ] All deploy workflows poll for the artifact, then hold the 30s buffer
- [ ] Interstitial Continue works with zero ad interaction — test it yourself
- [ ] Expedited lane (if any) moves the queue only, never the verdict
- [ ] Whole public surface grepped for private names/emails

## 📈 The honest scoreboard

| <img src="assets/sprites/jesse-happy.png" width="110" alt="Jesse happy"> | **Jesse:** "35+ projects and counting, and I haven't babysat a single submission." |
|---|---|

Live and self-running: 35+ projects catalogued, every submission answered with a score breakdown and a verdict, stuck runs recovered within 15 minutes, deploys green since the buffer fix, and at least one external contributor who's merged code back into the intake pipeline. Revenue is whatever a labelled sponsored link earns at small scale; traffic and submission volume are the frontier, and both compound slowly.

What the directory demonstrably buys is **a catalog that grows while you sleep, at zero marginal cost per listing, with a public audit trail for every decision.** Build it because the alternative — a spreadsheet, an inbox, and admin guilt — doesn't scale past your first busy week. This does.

---

*Maintained by Jesse.*
