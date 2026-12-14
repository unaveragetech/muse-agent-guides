# 🚀 Give Your Muse Agent a Whole Team of AIs — ChatGPT, Qwen & DeepSeek on Call

**One agent is good. One agent directing DeepSeek, Qwen, Colab, and Kaggle like a research team is something else entirely.**

That's what this guide sets up. Your Muse agent stays in charge — it writes the briefs, runs the rounds, downloads the results, and checks every claim against the actual file. The other AIs become its compute: validating code, rewriting scripts, researching topics, running GPU jobs. You get a second, third, and fourth opinion on tap, without your agent ever giving up the wheel.

No API keys. No MCP server. No plugin. "Connected" means two simple things:

1. You're **signed in to the app's web chat in Muse's browser**, and
2. Your agent drives it with **browser tasks** — sends the work as a self-contained brief, the other AI does the job, the result comes back.

Muse has its own cloud browser, and that browser can't see your conversation or your agent's memory — so every brief carries everything it needs. Results arrive as handoffs. When one lands, that's when the job is done.

> [!TIP]
> This isn't a theory. This exact setup has run the SR-BWCA research loop in production since 2026-11-27 — real scripts, real rewrites, real GPU runs. Everything marked **verified** below actually happened. Anything marked **same pattern, not yet done** follows the same proven steps but hasn't been run in this setup yet. That labelling is deliberate: you always know exactly how solid the ground is.

| <img src="assets/sprites/jesse-waving.png" width="110" alt="Jesse waving"> | **Jesse:** "Hey, I'm Jesse — I'll walk you through this one. First move: meet the team your agent is about to start directing." |
|---|---|

---

## 🎭 Meet the team

| App | Site | What it does for you | Status |
|---|---|---|---|
| DeepSeek | `chat.deepseek.com` | Compute: validation, script rewrites, online research | **Verified** — signed in 2026-11-27, used for v3/v4 rewrites |
| Qwen | `chat.qwen.ai` | Compute: code rewrites (the favourite for code), validation | **Verified** — signed in, existing chat reused |
| Google Colab | `colab.research.google.com` | Runs the code (GPU) | **Verified** — runs v1–v6 |
| Kaggle | `kaggle.com` | Compute fallback when Colab is busy or blocked | **Verified** — single-GPU smoke tests, v5/v6 runs |
| ChatGPT | `chatgpt.com` | General compute / second opinion | **Same pattern, not yet done** — no ChatGPT sign-in exists in this setup yet |

And your agent's role? **Researcher in charge and quality gate.** The third-party AI is compute only — it validates, rewrites, and researches. Your agent checks the output against the actual files, decides what's real, and reports the score straight, wins and losses alike. That's the difference between a relay and a research lead.

![Verified status of each third-party AI app in this setup](assets/charts/third-party-verified.png)

*Four of the five are verified in production; ChatGPT follows the same pattern, not yet run.*

---

## ✅ Before you start — the 2-minute checklist

- [ ] You have an account on the app (DeepSeek / Qwen / ChatGPT). If not, you create it — your agent never creates accounts for you.
- [ ] A saved login exists in the Secure Vault for that site, OR you're around to sign in live. Your agent checks the saved-logins list first; nobody asks for a password in chat.
- [ ] The work is defined: the files, the question, and what "done" looks like. Brief first, browser second.
- [ ] If a compute job (Colab/Kaggle) is already running, **check that job first** before starting a new round. A research round starts when the run is done or very close — it builds on what the run just proved or broke.

---

## 🔑 Sign in once, use it forever

One browser task per app, one time. The browser's login agent handles sign-in: saved login if there is one, or a secure entry card for you if there isn't. Your agent never types passwords.

**Exact steps:**

1. Start a browser task (`browser.browse`, `task_id: "new"`) with the site in `sites` and a plain instruction, e.g.:
   > "Sign in to DeepSeek Chat at chat.deepseek.com with the saved login for [your email]. If no saved login fits, show the user the secure sign-in card. Report back whether sign-in succeeded and what account name is shown."
2. Wait for the handoff. It arrives on its own — no polling, no re-sending.
3. **Two moments are yours:** entering a verification code, and clearing a CAPTCHA. Both happened on the real DeepSeek sign-in (2026-11-27) — the code was entered by hand and a drag-letter CAPTCHA was cleared via browser takeover. If a task stalls on either, your agent offers you the live browser, you solve it in seconds, and the task carries on.
4. Confirm and record: account email, display name, and the chat URL of the first working chat. Save the login in the Secure Vault if the browser offers it (`credentials.request_login` for a website password).
5. Passwords, codes, and tokens never land in a file, memory, or chat message. Ever.

**Per-app notes (verified):**

- **DeepSeek** — `chat.deepseek.com`. Signed in to your account, login saved in Secure Vault. Note the URL of your first working chat — that's your home base for every round.
- **Qwen** — `chat.qwen.ai`. Signed in to the existing account. Reuse the existing chat for follow-up rounds and note its URL. Instruction to the browser task: "stay in that chat only."
- **ChatGPT** — `chatgpt.com`. Same pattern, not yet done. Same steps as DeepSeek; record the account and first chat URL once it succeeds.
- **Google Colab** — sign in as the same Google account that owns the notebooks. The Google login is saved via the secure sign-in card in chat. Section 6 has the sign-in loop trap — worth the 30-second read.
- **Kaggle** — sign in the same way. It's your fallback compute when Colab can't run.

---

| <img src="assets/sprites/jesse-pointing.png" width="110" alt="Jesse pointing"> | **Jesse:** "This loop is the whole system — five steps, every round, no shortcuts. Step 5 is where I earn my keep." |
|---|---|

## 🔁 The loop that runs the whole show

Every round, same five steps. Step 5 is where the magic — and the credibility — lives.

### Step 1 — Check the current state first
Colab/Kaggle run in flight? Read it before starting a research round. The round builds on what the run just proved or broke, so this is where the next brief gets its ammunition.

### Step 2 — Write a self-contained brief
The browser task can't see your conversation, so the brief carries everything: the goal, the exact files (attached via the browser task's `files` field, with a note of what each file is), the precise checks to perform, and what to return. Name the output file and output directory explicitly — future-you will thank present-you.

### Step 3 — Send it as one browser task
One job = one browser task (`task_id: "new"`), or continue an existing task (`task_id` from a previous run) when the work belongs in the same chat. State the site, the account, and the chat to use. Tell it to report the source, what it actually checked, and what's unresolved.

### Step 4 — Wait for the handoff
The result arrives on its own. An acceptance receipt is not completion, and starting a duplicate task while waiting just creates two half-jobs. Patience is part of the system.

### Step 5 — Quality-gate locally, then report 🏆
This is the step that makes your agent the researcher in charge instead of a relay:

1. **Download the returned file** into the workspace. A summary of a file is not the file.
2. **Verify it yourself:** does it compile (`py_compile` for Python)? How many lines? Are the features it claims actually in there? Check the exact names it claims.
3. **Compare claims against the file.** Real catch from this setup: DeepSeek's summary claimed a `_fused_sparse_attention` function existed — it didn't. It also claimed a router fallback for T>128 — the file actually raised `ValueError` instead. Both caught by reading the file, not the summary. That's the quality gate earning its keep.
4. **Report plainly:** what was delivered, what you verified, what failed, and what's still untested. Your agent's own verification is the product — a third-party summary never gets passed off as one.

---

## 📋 Copy-paste brief templates that actually work

Fill in the bracketed parts and send. The "do not invent" lines stay — they're in there because real failures put them there.

### A. Validation round (check a script for bugs)
> You are validating a Python script for me. Stay in this chat only.
>
> File attached: `[filename]` — [one-line description of what it is].
>
> Check with exact line numbers:
> 1. [Check 1, e.g. scaling consistency / any hardcoded 64/128 assumptions]
> 2. [Check 2, e.g. single-GPU wiring]
> 3. [Check 3, e.g. router fallback correctness at T=256]
> 4. Any real blocking bug that would crash a [N]-step smoke test.
>
> Rules: only report bugs that are actually in the file — do not claim a bug you cannot point to by line number. Do not rewrite the file unless I ask. Return a numbered list: each issue with file line numbers, or "no blocking bug found."

### B. Rewrite round (produce a new version)
> Rewrite the attached script as `[new version name]`, for [Colab / Kaggle].
>
> Keep all existing features: [list them — e.g. concept Gaussians, dynamic concept cache, ternary weights, matrix-light gates, sparse routing, frozen baseline, probe list].
>
> Fix these specific issues (with the failure each one caused):
> 1. [Issue + fix, e.g. "baseline_block_size NameError in generation — use cfg/BASELINE_CONTEXT, and test generation in the smoke test"]
> 2. [Issue + fix]
>
> Requirements:
> - Output directory must be `[path]`, separate from earlier versions.
> - [Any config defaults, e.g. "ternary EMA default 0.9; 1.0 = exact old behaviour"]
> - The file must compile clean and run a [N]-step smoke test.
>
> Return the full file as a download, plus a short list of what you changed and where. Do not claim a function exists unless it is in the file you return.

### C. Research round (look things up online)
> Research this topic and use what you find: [topic, e.g. "BitNet b1.58 ternary training"].
>
> References to start from: [links or paper names].
>
> I need: [exactly what you need — e.g. "how the straight-through estimator is applied to ternary weights, with the key equations and any reported accuracy cost"].
>
> Rules: use live sources, cite them, and say what you could not verify. Do not invent numbers.

### D. Long replies — the Continue button
DeepSeek's long replies stop partway and show a **Continue** button. The real v3 rewrite needed it pressed **3 times** to finish. Tell the browser task: "If the reply stops with a Continue button, press it until the reply is complete, then download the file." Then verify the downloaded file is complete (line count, compiles) — a truncated file is a failed job, not a partial success.

---

## 🛡️ Rules that prevent the known failures

Every one of these was bought with a real failure in this setup. Follow them and you skip the tuition.

| <img src="assets/sprites/jesse-alert.png" width="110" alt="Jesse alert"> | **Jesse:** "Every rule below cost us a real failure first — read this section before your first round, not after." |
|---|---|

### One Colab tab, ever
- **Only ONE Colab tab at a time, total.** Close a Colab window when its work is done before opening another.
- Colab + DeepSeek (or Qwen) in **different tabs of the same browser is fine** — verified working side by side. That's the whole team on one screen.
- Never let a scheduled/recurring job open Colab while another Colab tab is live. (A deleted watch cron once caused exactly this.)

### The Google sign-in loop
> [!WARNING]
> All cloud browser windows share one cookie jar / one default profile. Signing in as a *different* Google account (`authuser=0`) in one tab signs the notebook account (`authuser=1`) out in another, looping about once a minute. Observed 5 times in one session.

- Fix: the notebook account stays signed in for a few minutes with no other Google sign-in elsewhere. If reads keep failing with "Sign back in — signed out on a different tab", stop and ask the user to close other Google tabs. Retrying in a loop just feeds the loop.
- Colab times out if the tab isn't focused. Keep the Colab window active with regular check-ins, and save checkpoints as the run goes — never leave it in a background tab.

### File uploads can silently fail
- Real failure: a Qwen validation round opened the right chat and tried to attach the script, but the upload failed on a stale file reference and the task aborted — the file was never sent and Qwen never reviewed anything.
- Rule: after sending a file, **confirm the attachment actually landed** (the task report should say the file is attached / the chat shows it) before asking for the review. If the upload fails, fix the file reference and retry. A verdict that never happened doesn't get reported as one — that's what keeps the results trustworthy.

### The AI will hallucinate bugs and features
- Qwen once claimed bugs involving a non-existent `def init` and a `mod el` that were not in the file. DeepSeek once claimed a function that did not exist and a fallback that was actually an error raise.
- Rule: every claim comes with an exact line number, and your agent verifies it against the file. The "do not claim bugs not in the file" line goes in every validation brief. Hallucinations don't survive contact with a line number.

### Never trust a summary over the file
> [!IMPORTANT]
> Always download the returned file and check it locally — compile, line count, named features present. A summary is a claim. The file is evidence. This one habit is what turns "another AI said so" into results you can build on.

### One job, one task — and one task per site at a time
- A window runs one job at a time. No two DeepSeek tasks or two Colab tasks concurrently in the same window.
- If a task hits a site it can't get past (bot check, sign-in wall), treat it like any blocked site: use an alternative the user allows, or tell the user. Offer the live browser as a last resort.

### Sign-in codes and CAPTCHAs belong to the user
- If a sign-in needs a code or a CAPTCHA, the user does it (live browser takeover if needed). Your agent never asks for the code in chat and never stores one. Clean security, zero friction.

---

## 🔧 Troubleshooting — symptom, cause, fix

| Symptom | Likely cause | What to do |
|---|---|---|
| Colab keeps showing "Sign back in" every ~1 min | Another Google account signed in as authuser=0 elsewhere | Ask user to close other Google tabs; wait for a stable signed-in window; do not retry in a loop |
| DeepSeek/Qwen reply stops mid-way | Long reply, needs Continue | Tell the task to press Continue until complete, then verify the downloaded file is whole |
| Qwen/DeepSeek task ends with no file sent | Stale file reference on upload | Re-check the workspace path, re-attach, confirm the attachment landed before asking for review |
| AI reports a bug you can't find in the file | Hallucinated bug | Ask for the exact line number; check the file yourself; discard it if it isn't there |
| AI summary claims a feature, file doesn't have it | Summary ≠ file | Trust the file. Record the discrepancy and tell the user |
| Browser task stalls on sign-in code / CAPTCHA | Needs the user | Offer the live browser; wait; continue the same task after |
| Site refuses the browser / bot check | Site blocks automated access | Tell the task to keep trying once; if still blocked, use an alternative or tell the user and offer takeover |
| Two Colab windows open at once | Scheduled job + manual run colliding | Close one immediately; never let a cron open Colab while a Colab tab is live |

---

## ⚡ Quick-reference card

```
CONNECT = sign in to the web chat in Muse's browser + drive it with browser tasks.
NO API keys. NO passwords in chat. EVER.

Sign in once per app:
  DeepSeek  chat.deepseek.com   (saved login, user enters code + CAPTCHA)
  Qwen      chat.qwen.ai        (existing account, reuse one chat)
  ChatGPT   chatgpt.com         (same pattern — not yet done here)
  Colab     colab.research.google.com (same Google account as notebooks)
  Kaggle    kaggle.com          (fallback compute)

Run a job:
  1. Check Colab/Kaggle state first.
  2. Write a self-contained brief + attach files.
  3. One browser task per job. Wait for the handoff.
  4. Download the result. Compile it. Read it. Check claims vs file.
  5. Report plainly: delivered / verified / failed / untested.

Hard rules:
  - ONE Colab tab total. Colab + DeepSeek/Qwen in different tabs is fine.
  - No other Google sign-in while Colab is open (authuser loop).
  - Confirm file uploads actually landed before asking for review.
  - Line numbers for every bug claim. Never trust a summary over the file.
  - Codes/CAPTCHAs = user's job, via live browser.
```

---

## 🧾 The receipts

This guide is distilled from a setup that's been running for real:

| <img src="assets/sprites/jesse-happy.png" width="110" alt="Jesse happy"> | **Jesse:** "The receipts, wins and losses both — this is what 'verified' actually looks like." |
|---|---|

- DeepSeek research loop authorized 2026-11-27; first test passed the 2,086-line v3 script to DeepSeek, Continue pressed 3×, optimized variant (2,061 lines) downloaded and verified locally with `py_compile`.
- Qwen validation round for v5 (existing chat); upload failed on a stale reference, task aborted, no verdict — recorded as a failure, not a result. The record stays honest, which is exactly why the wins mean something.
- Colab sign-in loop and one-tab rule observed and verified 2026-11-27.
- Quality-gate discrepancies found in DeepSeek's v3-optimized file (missing `_fused_sparse_attention`, T>128 `ValueError` instead of fallback).
- ChatGPT connection follows the same browser pattern but has not been run in this setup — verify it the first time you do it and record the account and chat URL.

**Your move:** sign in to one app, send one brief, quality-gate what comes back. That's the whole system — and once it clicks, your agent stops being a solo act and starts running a team.
