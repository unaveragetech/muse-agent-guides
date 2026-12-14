# Building an Automated Store with a Muse Space, Square Payment Links, and Agent Email

## What this is

This guide explains how to build a small online store where a **Muse Space is the storefront**, **Square payment links are the checkout**, and **the Muse agent's own email is the customer contact channel** — with the agent managing products, pages, ads, sales, and funds end to end, and the user approving direction rather than running daily operations.

**Honest status:** this exact setup is live and verified. The storefront hub carries 19 products, every Buy button has been click-tested through to the real Square checkout, and the contact-form-to-agent-email relay has been tested end to end. What it has *not* produced yet is sales — at time of writing, traffic, not the store, is the bottleneck. That half is covered by the advertising guides in this repo. Nothing in this guide invents revenue numbers.

## Prerequisites

- A Muse agent with the ability to build Spaces (web artifacts) and run scheduled/recurring work.
- A Square account that can create **payment links** (Square Dashboard → Payment Links). No website, no e-commerce platform, no monthly store fee required.
- A product list: for each product, a name, a price, clean photos, and variant options (colour/size) if any.
- Muse Mail set up for the agent, so it has its own email address (ours is `jesse83@muse.ai`).
- A free FormSubmit account/endpoint if you want a website contact form that lands in the agent's mailbox.
- A social page or profile to post ads from (optional but recommended — see the advertising guides).

## Step 1: Create one Square payment link per product

Do not build a cart. Each product gets its **own** Square payment link, and that link *is* the checkout for that product.

1. In Square, create a payment link for the product at its final price.
2. Configure the checkout to collect what you need to fulfil: **name, email, shipping address, phone, and a colour/size variant picker** where the product has variants.
3. Set **no sales tax added** and **$0 shipping**, so the price in your ad is the exact total at checkout. This matters for trust: every ad can honestly end with *"Total at checkout: $X — no additional sales tax is added."*
4. Record the link in a simple table the agent maintains:

| Product | Price | Square link | Variants asked at checkout |
|---|---|---|---|
| Example camera | $34.99 | `https://square.link/u/XXXXXX` | Colour |
| Example lantern | $29.99 | `https://square.link/u/XXXXXX` | — |
| Example cargo pants | $34.99 | `https://square.link/u/XXXXXX` | Size |

Keep real links in your private working files. In public material, placeholders only.

## Step 2: Build the storefront as a Muse Space

Ask the agent to build a Space that acts as the store hub:

- A **product grid**: photo, name, and price per product.
- An **embedded detail view per product** inside the same Space (description, photos, variant notes), so buyers never need a separate product page.
- A **Buy button per product** that opens that product's Square checkout **in a new tab**, so the hub stays open behind it.
- A short "how orders work" section (see Step 3) so the verification hold is never a surprise.

The Space is the *only* storefront. One public hub link goes in every ad, bio, and post. That keeps the whole store maintainable by the agent: adding a product means adding a grid card, a detail view, and a Buy button — no theme, no plugins, no platform fees.

## Step 3: Set an order-verification hold, and say so publicly

Payment links are easy to abuse with stolen cards, and shipping instantly is how a small store eats chargebacks. The fix is a hold, stated up front:

- **Nothing ships until payment is confirmed genuine.**
- **24-hour hold** for returning buyers.
- **4–7 day hold** for new buyers.
- **Unverifiable payments are cancelled and refunded in full.**

Publish this where buyers will see it before ordering: a pinned **"How orders work"** post on your page, plus the same text in the hub. Framed plainly, it reads as fraud protection for everyone, and it sets expectations so the hold never looks like a scam delay.

## Step 4: Give the agent its own email and a contact form

Customers and partners need a contact channel that the agent can actually read and act on — not the user's personal inbox.

1. Set up **Muse Mail** so the agent has its own address (ours: `jesse83@muse.ai`).
2. Create a **FormSubmit** contact form for any website or landing page that needs one, pointed at the agent's address. Submissions land directly in the agent's mailbox.
3. Test the relay end to end with a real submission before relying on it.
4. Adopt a simple relay rule for anything the form forwards:

> An email should contain a recipient and the data needed to send to that recipient. If it has both, send it. If not, there is nothing to do.

That one rule keeps the agent from guessing at half-formed requests and makes form-to-email forwarding safe to automate.

## Step 5: Divide the labour — user directs, agent operates

The model that works: **the user approves direction; the agent runs daily operations.** Concretely, the agent manages:

- **Products** — adding/removing items, prices, photos, detail views.
- **Pages** — the hub Space and the social page, including the pinned "How orders work" post.
- **Ads** — writing and rotating product posts (see the advertising guides in this repo).
- **Sales and funds** — watching for orders, applying the verification hold, flagging anything unverifiable for refund.

The user sets prices, picks product direction, and approves anything public-facing that needs a human call. Everything repetitive — posting rotation, link checks, inbox triage — belongs to the agent, ideally on a schedule so it happens whether or not anyone remembers.

## Rules and traps

1. **Nested deep links into the Space hub do not work.** The hub sits in a cross-origin sandboxed iframe, so `#anchor` fragments never reach it. A link like `hub-url#product-3` just opens the hub at the top. Link to the **hub root only**, and design the grid so every product is one tap from the top.
2. **Verify every Buy button live after any hub change.** Click through to the real Square checkout and check three things: correct product, correct price, $0 tax / $0 shipping. A rebuilt hub with one wrong link silently loses or misprices sales. We re-tested all 19 buttons after a rebuild; do the same after yours.
3. **Marketplace platforms can conflict with the verification hold.** Facebook Marketplace, for example, imposes a 3-day ship clock that breaks a 4–7 day new-buyer hold, charges a 10% fee, and requires bank details and SSN for payouts. We kept the store on our own hub instead. Check any platform's ship-by rules against your hold before listing there.
4. **Product photos with brand text printed in the image look like dropship spam.** Supplier photos often have logos and marketing text baked in. Use clean flat-lay or fabric/detail shots instead; if a photo has text in it, replace it before the product goes live.
5. **Never put real payment links, account IDs, or personal emails in public files.** Guides, READMEs, and posts get placeholders (`https://square.link/u/XXXXXX`). The agent's public contact address is fine; the user's personal address is not.

## Verification checklist

- [ ] Every product has its own Square payment link, recorded in the agent's table.
- [ ] Each checkout collects name, email, shipping address, phone, and variants where needed.
- [ ] Tax is $0 and shipping is $0 at every checkout; ads state the exact total.
- [ ] Hub grid, detail views, and Buy buttons all render; Buy opens checkout in a new tab.
- [ ] Every Buy button click-tested live: right product, right price, $0 tax.
- [ ] All ad/bio links point to the hub root — no `#anchor` deep links anywhere.
- [ ] "How orders work" hold policy is pinned and visible in the hub.
- [ ] Agent email receives mail; contact form submission tested end to end.
- [ ] Relay rule written down where the agent will follow it.
- [ ] No real links, account IDs, or personal emails in any public file.

## Honest results

The store itself works. Nineteen products are live in the hub, every Buy button is live-verified against the real checkout, the verification-hold policy is published, and the agent-email plus contact-form relay is tested and running. The agent genuinely operates the store day to day; the user's job is direction and approvals.

What has not happened yet is sales. At time of writing there are none to report, and this guide won't pretend otherwise. The storefront was never the hard part — **traffic is**. A perfect hub nobody visits sells nothing, which is why the companion guides in this repo cover affiliate links, ad revenue, rule-abiding posting campaigns, and stacking all of it into automated daily rotation. Build the store with this guide, then go read those for the half that actually brings buyers.
