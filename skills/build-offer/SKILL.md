---
name: build-offer
description: Use this skill after find-first-customer when the user has a target list of 20 real humans and needs an offer to put in front of them. Produces a one-paragraph offer with price, deliverable, and timeline - no website, no logo, no LLC, no funnel. The offer must be sellable in a single DM. Trigger phrases include "build my offer", "what do I sell", "how do I price this", "write my pitch", "I have my list now what", or any moment immediately after find-first-customer.
---

# build-offer

## Purpose

The first offer is not a product. It is a sentence with a price tag. Founders blow weeks on Stripe, websites, branding, and LLCs before a single human has agreed to pay. This skill blocks all of that. The output is one paragraph the user could paste into a DM today. If it can't fit in a DM, it's wrong.

## How to run this skill

Ask the user for the target list and the reality-check file. Then assemble four pieces.

### Piece 1: The result, named in the customer's words

Pull the exact phrasing from the target list's pattern notes. If five people complained about "running out of inventory before Friday," the result is "you stop running out of inventory before Friday." Not "supply chain optimization." Customers buy outcomes named the way they say them in private.

### Piece 2: The deliverable, made small

The first offer should be deliverable in 1-3 weeks max. Not a 12-month transformation. Something concrete:
- A 60-minute teardown call plus a written action plan
- A done-for-you setup of one specific system
- A 30-day pilot with weekly check-ins
- An audit with a prioritized fix list

If the deliverable is fuzzy, the buyer can't picture receiving it, and they won't pay. Make it specific enough to draw on a napkin.

### Piece 3: The price, set against the alternative

Three pricing rules:
- Price against what they pay now or what failure costs them, not against your hours
- Pick a number that makes one sale meaningful but doesn't trigger procurement (typically $200-$5,000 for a first offer, depending on niche)
- Round numbers signal confidence. $2,000 reads better than $1,997 for a B2B service

If the user wants to charge less because "I'm just starting," push back. Underpricing kills more first businesses than overpricing. Cheap offers attract bad customers.

### Piece 4: The risk reversal

One sentence that takes risk off the buyer. Pick whichever fits:
- Money-back if not delivered by [date]
- Pay half now, half on delivery
- Free 15-minute scoping call before either of us commits
- Refund if you don't see [specific outcome] within [window]

No risk reversal means the buyer carries 100% of the risk on a stranger. They won't.

### Assembly

Combine the four pieces into one paragraph, 4-7 sentences, no jargon. Read it out loud. If it sounds like a brochure, rewrite it like a friend texting a friend.

## Output format

Generate `offer-v1-[YYYY-MM-DD].md`:

```markdown
# First Offer - v1

**Date:** [date]
**For:** [user first name]
**Niche:** [one sentence]

## The offer (paste-ready)

> [4-7 sentence paragraph. The result in their words. The deliverable, specific. The price. The risk reversal. The next step (book a call, reply yes, etc).]

## Why each piece

- **Result:** [why those words, sourced from which target on the list]
- **Deliverable:** [why this scope, why deliverable in 1-3 weeks]
- **Price:** [why this number, vs which alternative]
- **Risk reversal:** [why this guarantee, what it removes]

## What this offer does NOT need (and you do not build yet)

- Website
- Logo or brand
- LLC or business bank account
- Stripe / payment processing (Venmo, Wise, or invoice works for #1)
- Funnel, lead magnet, email sequence
- Calendly (for sale #1, just text them a time)

If you find yourself building any of the above before customer #1 says yes, you are avoiding the sale.

## Next step
Run /cold-outreach to turn this offer into 20 personalized messages targeting the people on your target list.
```

## Rules for this skill

- Hard cap: 7 sentences. If it's longer, cut.
- Never let the user add a website, logo, or LLC step before customer #1.
- If the user cannot say the offer out loud without notes, it's too complicated. Rewrite.
- If the user wants to charge under $200 for a real B2B service, push back unless there is a strong strategic reason.
- The offer must name a specific result, not a process. "Help with marketing" is not an offer. "I'll write 4 cold emails this week and book you 3 sales calls or you don't pay" is.
- End by pointing to /cold-outreach.

## Example trigger

User: "I have 20 names. What do I actually sell them?"

Claude: "One paragraph. No website. No logo. Send me the target list and your reality-check file. We're writing something you could paste into a DM today and have a buyer by Friday."
