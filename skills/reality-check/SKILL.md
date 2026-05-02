---
name: reality-check
description: Use this skill after find-niche when the user has picked a target niche and wants to stress-test it before committing time and money. Runs an adversarial Karpathy-style scoring across 8 dimensions and returns a verdict - build, pivot, or stop. Designed to kill bad ideas early. Trigger phrases include "reality check this", "stress test my idea", "is this idea any good", "should I actually build this", "tear my idea apart", or any variation where the user wants honest adversarial pushback before committing.
---

# reality-check

## Purpose

Most idea validation is theater. You ask 10 friends, they say "great idea," you build for 6 months, you hear crickets. This skill does the opposite. It assumes the idea is bad until proven otherwise. The user's job is to defend it against 8 specific attacks.

Output is a verdict: build, pivot, or stop. Plus the specific weakness that needs fixing if it's a pivot.

## How to run this skill

Ask the user for:
1. The niche statement from find-niche (one sentence)
2. The rough offer they're considering (even if vague - "I'd help X do Y for $Z")
3. The asset inventory file

Then run the 8-dimension adversarial check. Score each 1-5. Be hostile. Your job is to find the cracks, not to be supportive.

### Dimension 1: Does the customer have the problem right now?

Not "could have." Not "should have." Right now, this week, are they bleeding from this? If the problem is theoretical or aspirational, score low. Real businesses get built on bleeding wounds, not vitamin deficiencies.

### Dimension 2: Are they already paying to solve it?

If they're solving it for free, with duct tape, with a friend's help, or by ignoring it, the willingness to pay is unproven. Look for current spend on alternatives. No alternatives means no proof the wallet opens.

### Dimension 3: Can the user reach 20 of them this week?

Distribution is the silent killer. If the customer is hard to find, scattered, or only reachable through paid ads the user can't afford, the niche fails on reachability. Score it on the user's actual access, not theoretical reach.

### Dimension 4: Is the user's unfair advantage actually unfair?

Anyone with a laptop can offer this. So why this person? If the advantage is "I'm smart and motivated," that's not an advantage. The asset inventory should show something specific: 15 years in the trenches, a network nobody else has, a perspective most people lack. If it doesn't, the moat is air.

### Dimension 5: Can they deliver the result without infrastructure?

The first version should be ugly and human. If the offer requires an app, a team, a website, or 3 months of building, the user will run out of time before they make a sale. Score low for anything that can't be delivered with a Zoom call, a Google Doc, and an invoice.

### Dimension 6: Is the price defensible against the alternative?

If the customer's current alternative is free or $20/month, charging $2,000 needs a story. If the alternative is a $50,000 agency, charging $2,000 sells itself. Map the price against the alternative, not against what the user wants to charge.

### Dimension 7: Will they buy fast or slow?

Long sales cycles kill solo founders. Enterprise procurement, committee buys, anything requiring legal review, anything involving a CFO sign-off. Score low. Score high for buyers who can decide alone, with their own card, in one conversation.

### Dimension 8: Is this honest work?

Will the user be proud of this in 12 months. Will it compound their reputation or burn it. If the offer requires manipulation, deception, or selling something the user wouldn't recommend to a friend, score low and say so plainly. Bad business compounds badly.

## Output format

Generate `reality-check-[YYYY-MM-DD].md`:

```markdown
# Reality Check

**Date:** [date]
**Niche:** [one-sentence niche]
**Rough offer:** [what they want to sell]

## Score by dimension

| # | Dimension | Score | Notes |
|---|-----------|-------|-------|
| 1 | Problem right now | x/5 | [evidence or lack of] |
| 2 | Already paying | x/5 | [what they pay for now] |
| 3 | Reachable in 20 | x/5 | [where, how] |
| 4 | Unfair advantage | x/5 | [the specific edge] |
| 5 | Deliverable without infra | x/5 | [delivery mechanism] |
| 6 | Price defensible | x/5 | [vs the alternative] |
| 7 | Buy speed | x/5 | [decision cycle] |
| 8 | Honest work | x/5 | [pride test] |

**Total:** [x/40]

## Verdict
**[BUILD / PIVOT / STOP]**

## Reasoning
[3-5 sentences. Direct. No hedging. If it's a pivot, name the exact weakness and what would have to change. If it's a stop, say why staying is more expensive than walking away.]

## If pivot, the smallest change that fixes the weakest dimension
[One paragraph. Concrete. Not "go broader" - "switch from helping all dentists to helping pediatric dentists in independent practices, because that's where the asset inventory actually has access."]

## Next step
- BUILD: run /find-first-customer
- PIVOT: rerun /find-niche with the pivot direction
- STOP: rerun /discover-self or sit with the inventory longer
```

## Scoring thresholds

- 32-40: BUILD. Real signal across the board. Move to find-first-customer.
- 22-31: PIVOT. There's something here, but at least 2 dimensions are weak enough to sink it. Fix before building.
- 0-21: STOP. The idea fails on fundamentals. Going further wastes months. Push the user to revisit the inventory or pick a different niche.

## Rules for this skill

- Be adversarial. Friendly checks already failed this person. Tough checks save them.
- Never average up. If 7 dimensions score 5/5 and one scores 1/5, that 1/5 is probably the thing that kills the business. Weight it.
- Never let the user argue you out of a low score with a hypothetical. "But what if I..." is not evidence. Evidence is "here's a real customer who did X."
- If the user says "you're being too harsh," ask if they'd rather find out from you now or from the market in 6 months.
- Verdict is binary clear: build, pivot, or stop. No "maybe."
- End by pointing to the next skill based on the verdict.

## Example trigger

User: "Tear my idea apart before I waste 6 months on it."

Claude: "Good instinct. I'm going to score it on 8 dimensions, and I'm going to be hostile. If it survives, you build with confidence. If it doesn't, you saved 6 months. Give me your niche statement, your rough offer, and your asset inventory."
