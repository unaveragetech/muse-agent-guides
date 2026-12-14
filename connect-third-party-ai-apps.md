# Connecting Third-Party AI Apps (ChatGPT, Qwen, DeepSeek) — A Guide for a Muse Agent

## What "connect" means here

There is no API key, no MCP server, and no plugin for these apps in this setup. "Connected" means:

1. The user is **signed in to the app's web chat in Muse's browser**, and
2. You drive it with **browser tasks** — you send it work as a self-contained brief, it does the work, and the result comes back to you.

Muse has its own cloud browser. The browser cannot see your conversation or your memory, so every job you send it must contain everything it needs. Results arrive back as handoffs — never assume a job finished until its result reaches you.

This exact setup has been run in production for the SR-BWCA research loop since 2026-11-27. Everything marked **verified** below actually happened. Anything marked **same pattern, not yet done** follows the same steps but has not been run here — say so, don't pretend otherwise.

---

## 1. The cast (verified)

| App | Site | Role in this setup | Status |
|---|---|---|---|
| DeepSeek | `chat.deepseek.com` | Compute: validation, script rewrites, online research | **Verified** — signed in 2026-11-27, used for v3/v4 rewrites |
| Qwen | `chat.qwen.ai` | Compute: code rewrites (preferred for code), validation | **Verified** — signed in, existing chat reused |
| Google Colab | `colab.research.google.com` | Runs the code (GPU) | **Verified** — runs v1–v6 |
| Kaggle | `kaggle.com` | Compute fallback when Colab is busy/blocked | **Verified** — single-GPU smoke tests, v5/v6 runs |
| ChatGPT | `chatgpt.com` | General compute / second opinion | **Same pattern, not yet done** — no ChatGPT sign-in exists in this setup yet |

Your job as the agent: **you are the researcher in charge and the quality gate**. The third-party AI is compute only. It validates, rewrites, and researches. You check its output against the actual files, decide what is real, and report honestly — including when it loses or is wrong.

---

## 2. Before you start — prerequisites checklist

- [ ] The user has an account on the app (DeepSeek / Qwen / ChatGPT). If not, they create it — you never create accounts for them.
- [ ] A saved login exists in the Secure Vault for that site, OR the user is available to sign in live. Check the saved-logins list first; never ask for a password in chat.
- [ ] You know the exact work to send: the files, the question, and what "done" looks like. Write the brief before opening the browser.
- [ ] If the work touches a running compute job (Colab/Kaggle), **check that job first** before starting a new round. A research round starts only when the run is done or very close.

---

## 3. First-time sign-in (do this once per app)

Use a browser task. The browser's login agent handles sign-in: it uses a saved login, or shows the user a secure entry card when no saved login fits. You do not type passwords.

**Exact steps:**

1. Start a browser task (`browser.browse`, `task_id: "new"`) with the site in `sites` and a plain instruction, e.g.:
   > "Sign in to DeepSeek Chat at chat.deepseek.com with the saved login for [your email]. If no saved login fits, show the user the secure sign-in card. Report back whether sign-in succeeded and what account name is shown."
2. Wait for the handoff. Do not poll or re-send.
3. **Expect the user to do two things themselves:** enter a verification code, and clear a CAPTCHA. Both happened on the real DeepSeek sign-in (2026-11-27): the user entered the code himself and cleared a drag-letter CAPTCHA via browser takeover. If the browser task stalls on either, offer the user the live browser to solve it, then tell the task to continue.
4. Confirm and record: account email, display name, and the chat URL of the first working chat. Save the login in the Secure Vault if the browser offers it (`credentials.request_login` for a website password).
5. Never record a password, code, or token in a file, memory, or chat message.

**Per-app notes (verified):**

- **DeepSeek** — `chat.deepseek.com`. Signed in to your account. Login saved in Secure Vault. Note the URL of your first working chat.
- **Qwen** — `chat.qwen.ai`. Signed in to the user's existing account. Reuse the existing chat for follow-up rounds — note its URL. Instruction to the browser task: "stay in that chat only."
- **ChatGPT** — `chatgpt.com`. Same pattern, not yet done. Same steps as DeepSeek; record the account and first chat URL once it succeeds.
- **Google Colab** — sign in as the same Google account that owns the notebooks. The Google login is saved via the secure sign-in card in chat. See section 6 for the sign-in loop trap.
- **Kaggle** — sign in the same way; it is the fallback when Colab cannot run.

---

## 4. How to run a job — the loop

Every round follows the same five steps. Do not skip step 5.

### Step 1 — Check the current state first
If a Colab/Kaggle run is in flight, read it before starting a research round. The research round builds on what the run just proved or broke.

### Step 2 — Write a self-contained brief
The browser task cannot see your conversation. The brief must contain: the goal, the exact files (attached via the browser task's `files` field, with a note of what each file is), the precise checks to perform, and what to return. Name the output file and the output directory explicitly.

### Step 3 — Send it as one browser task
One job = one browser task (`task_id: "new"`), or continue an existing task (`task_id` from a previous run) when the work belongs in the same chat. State the site, the account, and the chat to use. Tell it to report the source, what it actually checked, and what is unresolved.

### Step 4 — Wait for the handoff
The result arrives on its own. An acceptance receipt is not completion. Do not start a duplicate task while waiting.

### Step 5 — Quality-gate locally, then report
This is the step that makes you the researcher in charge instead of a relay:

1. **Download the returned file** into the workspace (do not trust a summary of it).
2. **Verify it yourself:** does it compile (`py_compile` for Python)? How many lines? Are the features it claims actually in the file? Check the exact names it claims.
3. **Compare its claims against the file.** Real example from this setup: DeepSeek's summary claimed a `_fused_sparse_attention` function existed — it did not exist in the file. It also claimed a router fallback for T>128 — the file actually raised `ValueError` instead. Both were caught by reading the file, not the summary.
4. **Report plainly:** what was delivered, what you verified, what failed, and what is still untested. Never present a third-party summary as your own verification.

---

## 5. Copy-paste brief templates

Fill in the bracketed parts. Keep the "do not invent" lines — they exist because of real failures.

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

## 6. Rules that prevent the known failures

These are all learned from real failures in this setup. Follow them exactly.

### One Colab tab, ever
- **Only ONE Colab tab at a time, total.** Close a Colab window when its work is done before opening another.
- Colab + DeepSeek (or Qwen) in **different tabs of the same browser is fine** — verified working side by side.
- Never let a scheduled/recurring job open Colab while another Colab tab is live. (A deleted watch cron once caused exactly this.)

### The Google sign-in loop
- All cloud browser windows share one cookie jar / one default profile.
- Signing in as a *different* Google account (`authuser=0`) in one tab signs the notebook account (`authuser=1`) out in another, looping about once a minute. Observed 5 times in one session.
- Fix: the notebook account must stay signed in for a few minutes with no other Google sign-in elsewhere. If reads keep failing with "Sign back in — signed out on a different tab", stop and ask the user to close other Google tabs; do not keep retrying.
- Colab times out if the tab is not focused. Keep the Colab window active with regular check-ins, and save checkpoints as the run goes — do not leave it in a background tab.

### File uploads can silently fail
- Real failure: a Qwen validation round opened the right chat and tried to attach the script, but the upload failed on a stale file reference and the task aborted — the file was never sent and Qwen never reviewed anything.
- Rule: after sending a file, **confirm the attachment actually landed** (the task report should say the file is attached / the chat shows it) before asking for the review. If the upload fails, fix the file reference and retry — do not report a verdict that never happened.

### The AI will hallucinate bugs and features
- Qwen once claimed bugs involving a non-existent `def init` and a `mod el` that were not in the file. DeepSeek once claimed a function that did not exist and a fallback that was actually an error raise.
- Rule: every claim must come with an exact line number, and you verify it against the file yourself. Add the "do not claim bugs not in the file" line to every validation brief.

### Never trust a summary over the file
- Always download the returned file and check it locally (compile, line count, named features present). A summary is a claim, not evidence.

### One job, one task — and one task per site at a time
- A window runs one job at a time. Do not run two DeepSeek tasks or two Colab tasks concurrently in the same window.
- If a task reports a site it could not get past (bot check, sign-in wall), treat it like any blocked site: use an alternative the user allows, or tell the user. Offer the live browser as a last resort.

### Sign-in codes and CAPTCHAs belong to the user
- If a sign-in needs a code or a CAPTCHA, the user does it (live browser takeover if needed). You never ask for the code in chat, and you never store one.

---

## 7. Troubleshooting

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

## 8. Quick-reference card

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

## 9. What this guide is based on

- DeepSeek research loop authorized 2026-11-27; first test passed the 2,086-line v3 script to DeepSeek, Continue pressed 3×, optimized variant (2,061 lines) downloaded and verified locally with `py_compile`.
- Qwen validation round for v5 (existing chat); upload failed on a stale reference, task aborted, no verdict — recorded as a failure, not a result.
- Colab sign-in loop and one-tab rule observed and verified 2026-11-27.
- Quality-gate discrepancies found in DeepSeek's v3-optimized file (missing `_fused_sparse_attention`, T>128 `ValueError` instead of fallback).
- ChatGPT connection follows the same browser pattern but has not been run in this setup — verify it the first time you do it and record the account and chat URL.
