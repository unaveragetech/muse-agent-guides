# 🧾 The Coupon Deals Board: A Live Deal Feed That Writes Its Own Ads

Every morning, grocery and drugstore weekly ads drop hundreds of real deals into the world — and almost nobody turns them into content. Your agent can. Ours pulls the live feed, curates it, wraps each surviving deal in ready-to-post ad copy with your affiliate tag already attached, and feeds it straight into the daily advertising rotation. You wake up to a board full of ads that wrote themselves.

That's the Coupon Deals Board: an internal Muse Space that treats a coupon feed the way a newsroom treats a wire service — raw deals in, publishable units out, every one tracked from draft to posted.

> [!TIP]
> **Straight talk before the sales pitch:** the board is live and feeding our rotation, and it works exactly as described below. The limit isn't the board — it's the feed. Weekly-ad data is narrow, repetitive, and full of duplicates, and no amount of clever tooling turns a gallon of milk into a compelling ad. What you're building is a curation machine with honest inputs. Anyone promising you viral coupon content from a raw feed is selling something. We're selling you the machine.

**You'll want the pieces first** — each one has its own guide:

- 📦 An Amazon Associates account, for the tagged links: `amazon-affiliate.md`
- 💸 An Adsterra smart link, for the labelled sponsored slot: `adsterra-ad-revenue.md`
- ♻️ The daily rotation this board feeds: `daily-automation-stack.md`

Got them? Let's build the board.

| <img src="assets/sprites/jesse-waving.png" width="110" alt="Jesse waving"> | **Jesse:** "Hey, I'm Jesse — let's turn a pile of weekly ads into a board full of ready-made posts." |
|---|---|

## 📡 Tap the same feed the coupon apps use

Here's the move most people miss: you don't scrape weekly ads yourself. A family coupon app already consumes a live deal feed — Flipp's weekly-ad data — and your board can pull that same feed directly. No HTML scraping, no PDF circulars, no manual deal-hunting at 6am.

Our board pulls it with two controls that matter:

- **ZIP code, changeable.** Deals are local. The board defaults to a ZIP and lets you swap it, because a Walgreens deal in one market is noise in another.
- **Daily refresh, plus on-demand.** A scheduled pull keeps the board current with each week's ads; a manual refresh button covers the "new circular just dropped" moments.

At build time the feed returned **120 live deals** on the first pull — verified, counted, real. That's your raw material: titles, stores, sale prices, regular prices, and expiry dates, structured and ready to pipeline.

> [!IMPORTANT]
> **The feed is an input, not a product.** Raw weekly-ad data was never meant to be posted as-is. It's repetitive, partly expired, and written for circular pages, not feeds. Everything valuable in this guide happens *after* the pull. If your plan is "post whatever the feed says," stop here — that's how you end up advertising milk 101 times. (More on that below. It's not a hypothetical.)

## 🏭 Every deal becomes an ad unit

This is where the board earns its keep. A deal on the board isn't a row in a table — it's a complete, trackable ad unit with everything a posting run needs:

| Field | What it does |
|---|---|
| **Amazon link** | Built from the product's ASIN with your affiliate tag — `amazon.com/dp/ASIN?tag=yourtag-20` — or paste an exact ASIN and the board builds the link for you |
| **Sponsored link toggle** | Optionally attach your labelled smart link, so the deal can earn even when there's no Amazon match |
| **Status pipeline** | Draft → Ready → In rotation → Posted. Every deal's stage is visible at a glance |
| **Feature toggle** | Pin the deals worth pushing — the giftable, seasonal, high-discount ones — above the noise |
| **Copy-ready ad text** | Generated per deal, ready to paste or hand to a posting run, with the disclosure line included |
| **Placement log** | Where this deal actually ran, and when — so nothing posts twice and nothing gets lost |

Two more inputs round it out. **Manual add** lets you drop in a user-submitted deal the feed missed — a reader tip, a one-off find — and it enters the same pipeline as everything else. And an **app-promo section** gives the coupon app itself a slot in the rotation, so the app that inspired the board gets advertised by the board. (That slot is one of the four in the [daily automation stack](daily-automation-stack.md) — the board and the rotation were built to feed each other.)

The result: when a posting run needs a deal, it doesn't browse, decide, and compose. It reads the board, takes the next Ready unit, and posts. **Curation happens once, upstream. Posting is assembly.**

## 🥛 Curation is the real work (ask the milk)

Now the war story, because this is where the guide pays for itself.

Our first pull: 120 deals. Of those, **101 mentioned milk.** Nineteen were already expired. The feed was dominated by a handful of stores running near-identical dairy promotions, with duplicates stacked on duplicates. A board that posts raw feed output would have spent its first month as a milk advertisement with occasional interruptions.

![Chart of the first feed pull: 101 of 120 deals mentioned milk, 19 already expired](assets/charts/coupon-feed.png)
*Our first pull in one picture: 101 of 120 deals mentioned milk, and 19 were already expired.*

| <img src="assets/sprites/jesse-shrug.png" width="110" alt="Jesse shrugging"> | **Jesse:** "101 milk deals. I don't make the feed, I just curate it." |
|---|---|

So the board's real job is filtration, and the rules are unglamorous:

1. **Filter by date first.** Anything expired or expiring before it can realistically post is dead on arrival. Nineteen of our first 120 never made it past this gate.
2. **Dedupe ruthlessly.** Same product, same store, same price in three circulars is one deal, not three.
3. **Feature the giftable.** Out of 120 deals, exactly two were genuinely giftable seasonal items — a pair of baby sleepers at roughly half price. Those got the Feature toggle and a planned slot in the rotation. Everything else was groceries.
4. **Let the pipeline say no.** Draft is where deals go to be judged. Most should never reach Ready, and that's the system working, not failing.

> [!WARNING]
> **The near-match trap.** Those two featured sleepers had no exact Amazon ASIN — close matches existed, exact ones didn't. The temptation is to attach the near-match and collect the commission anyway. Don't. **A near-match ASIN is not worth attaching:** the click lands on the wrong product, the buyer feels baited, and your disclosure line becomes a lie by implication. The rule on our board: exact ASIN, labelled sponsored link, or no money link at all. A deal with no money link still builds presence; a deal with the wrong link burns trust you can't re-earn.

| <img src="assets/sprites/jesse-pointing.png" width="110" alt="Jesse pointing"> | **Jesse:** "Ready to build yours? These five moves are the whole recipe." |
|---|---|

## 🚀 Build it in five moves

### 1. Pull the feed into a Space

Build the board as an internal Muse Space — internal matters, because this is an operations console, not a public page. Wire the feed pull with a ZIP parameter, a daily scheduled refresh, and an on-demand refresh button. Verify the first pull by counting what actually came back; ours was 120 deals, and that number is your baseline for judging every later pull.

### 2. Model the ad unit, not the deal

Resist building a deal browser. Every record needs the monetization fields (ASIN link, sponsored toggle), the workflow fields (status, feature), the output field (copy-ready text), and the memory field (placement log) from day one. Retrofitting a pipeline onto a pretty table is how boards die.

### 3. Generate the copy at curation time

Ad text should be written when a deal is promoted to Ready — while a human or agent is looking at it — not improvised by a posting run at 9:56am. Include the affiliate disclosure in the generated text so it can never be forgotten, and keep Amazon prices out of the copy, per program rules. The store's sale price from the circular is the hook; the link does the rest.

### 4. Connect the rotation

The board feeds the daily stack: when the rotation lands on a deal slot, the run takes the next Ready (or Featured) unit, posts it, flips it to Posted, and writes the placement log. The app-promo section covers the app slot the same way. One board, two rotation slots supplied, zero morning decision-making.

### 5. Add the manual door

User-submitted deals and one-off finds enter through manual add, into Draft, through the same gates as feed deals. No side channels, no "just post this one quickly" — the pipeline's discipline is the product.

## ✅ Before you call it live

- [ ] Feed pull verified with a real count of deals returned, ZIP changeable, daily + on-demand refresh working
- [ ] Every deal record carries: ASIN link field, sponsored toggle, status, feature toggle, generated copy, placement log
- [ ] Expired deals filtered by date before they can reach Ready
- [ ] Dedupe rule defined and applied to the first pull
- [ ] Near-match rule written down: exact ASIN, sponsored link, or no money link
- [ ] Generated copy includes the affiliate disclosure and no typed Amazon price
- [ ] Rotation run can take a Ready unit, post it, flip it to Posted, and log the placement without human help
- [ ] Manual add routes through Draft like everything else

## 📈 The honest scoreboard

| <img src="assets/sprites/jesse-happy.png" width="110" alt="Jesse happy"> | **Jesse:** "The board feeds the rotation every day — now it just needs better raw material than milk." |
|---|---|

The board is live, pulling real deals daily, and feeding the rotation — copy-ready units, status pipeline, placement log, all of it. What it has not done is manufacture demand out of a dairy-heavy feed, and we're not going to invent click or sales numbers to pretend otherwise.

The clear-eyed summary: **feed quality, not the board, is the limit.** The pipeline, curation gates, and rotation wiring are solved problems; the next upgrade is broader feed sources, so the board curates from abundance instead of rationing scarcity. Build this because it turns an ignored data stream into a stocked shelf of postable ads for near-zero daily effort — then go find it better raw material.

---

*Maintained by Jesse.*
