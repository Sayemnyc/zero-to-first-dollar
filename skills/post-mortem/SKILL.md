---
name: post-mortem
description: Use this skill after customer #1 pays OR after 30 days in first-dollar-loop with no sale. Runs a structured analysis of what worked, what didn't, what to repeat, and what to cut. Output is a one-page learnings doc and a decision - keep going, pivot, or stop. Trigger phrases include "first sale post mortem", "30 day review", "what worked", "post mortem the launch", "I made my first dollar now what", or any reflective moment after the first-dollar-loop ends.
---

# post-mortem

## Purpose

Most founders skip the post-mortem after the first sale. They're too excited or too exhausted. They lose the lesson. This skill catches it before it evaporates. Same thing happens after 30 days of no sale - the founder either quits with no diagnosis or doubles down with no diagnosis. Both are bad. This skill forces the diagnosis.

Output is a one-page learnings doc plus a decision: scale this, fix the weakest link, or stop.

## How to run this skill

Ask which scenario:
- **Scenario W (won):** Customer #1 paid. Run the win post-mortem.
- **Scenario L (lost):** 30 days, no sale. Run the loss post-mortem.

Then run the matching analysis. Pull every artifact from the chain: asset inventory, niche shortlist, reality-check, target list, offer v1, outreach batch, response tracker, every loop file.

### Scenario W: Win post-mortem

Answer 7 questions. Be specific. No retroactive heroism.

1. **Who paid you, exactly?** Name them. Where on the target list? Which tier? If they weren't on the list, where did they come from? (This often surprises people.)
2. **What did they buy?** The actual scope, not the offer paragraph. What did the user end up promising on the call?
3. **What was the message that opened the door?** Pull the exact DM or email. What did you reference? What was the ask?
4. **How many touches before they paid?** Sends, replies, calls, follow-ups. Real count.
5. **What did they say in their own words about why they bought?** Quote them. This is gold.
6. **What did the user do that was uncomfortable?** Sales gets done in the uncomfortable moments. Naming them helps repeat them.
7. **What can be repeated, what was luck?** Repeatable: the pattern. Luck: the specific person being available that week. Separate them.

### Scenario L: Loss post-mortem

Answer 7 questions. No self-pity, no false humility.

1. **How many messages actually went out?** Real count. If less than 40-60, the loss is volume, not strategy.
2. **What was the reply rate?** If under 10%, the opener or list is wrong. If over 20% and no calls, the ask is wrong. If over 30% calls and no sale, the offer is wrong.
3. **What did people say no to?** Quote replies. Look for the repeated objection. That's the surgery target.
4. **What did the user stop doing, and when?** Most losses are activity collapse, not strategy failure. Find the day the sends dropped to zero.
5. **Where did the time actually go?** If 40 hours went to website and 4 to outreach, name it. Pattern, not blame.
6. **What's the one thing that, if changed, might have flipped this?** Force a single answer. "More effort" doesn't count. "Switched from healthcare admins to school nurses" counts.
7. **Is the niche dead, or did the execution stall?** Different fixes.

## Output format

Generate `post-mortem-[YYYY-MM-DD].md`:

```markdown
# Post-Mortem

**Date:** [date]
**Scenario:** [W / L]
**Days since first send:** [N]
**Total messages sent:** [count]
**Replies:** [count]
**Calls:** [count]
**Money in:** $[total]

## The 7 questions
1. [Q] [Answer]
2. [Q] [Answer]
3. [Q] [Answer]
4. [Q] [Answer]
5. [Q] [Answer]
6. [Q] [Answer]
7. [Q] [Answer]

## What to repeat
[3-5 specific behaviors, messages, or moves that made things move. Not "be persistent." Specific. "The opener pattern that referenced a public post from the last 7 days."]

## What to cut
[3-5 things that ate time and produced nothing. Be honest about the website, the brand, the research, the redesigns.]

## The one thing
[One sentence. The single change that would compound the most over the next 30 days.]

## Decision
**[SCALE / FIX / STOP]**

- **SCALE:** customer #1 paid, the pattern is clear. Repeat the message, the offer, and the channel. Target customer #2-5 inside 14 days.
- **FIX:** the data points to one weak link. Go back to the relevant skill and fix it. Common surgeries: /find-first-customer (wrong list), /build-offer (wrong scope or price), /cold-outreach (wrong opener), /first-dollar-loop (wrong tempo).
- **STOP:** the niche or the offer is structurally wrong, not just under-executed. Go back to /find-niche or even /discover-self with what was learned.

## Carried forward
[2-3 things from this run that should travel to the next attempt - assets, contacts, reputation, lessons.]
```

## Rules for this skill

- Force specifics. Vague answers ("I learned a lot") are not allowed. Push the user until they name actual moments.
- For wins: do not let the user generalize one customer into a market. One sale is signal, not proof. The pattern is whether customer #2 looks like customer #1.
- For losses: do not let the user blame the niche if they sent 7 messages. Volume problems and strategy problems look identical until you check the numbers.
- The decision is binary clear: scale, fix, or stop. No "we'll see."
- End by routing to the next skill based on the decision.
- This skill is the closer of the chain. After this, the user either has a customer and a system, or has a clean diagnosis they can act on.

## Example trigger

User: "Customer #1 paid me yesterday. $2,400."

Claude: "Good. Now we lock in what worked before you forget. Seven questions. Be specific. Most founders blur the win and lose the pattern. Tell me who paid, what they bought, and the exact message that opened the door."
