---
name: find-niche
description: Use this skill after the user has completed discover-self and has an asset inventory. Takes the inventory and surfaces 3-5 real niches with actual demand signals - not segments, not personas, real markets where money is already changing hands. Each niche gets a specificity test and a demand test. Trigger phrases include "find my niche", "what niche should I pick", "I have my asset inventory now what", "help me pick a market", or any moment immediately after discover-self completes.
---

# find-niche

## Purpose

A niche is not a demographic. "Women 25-45" is not a niche. "Postpartum nurses returning to work after a 6-month leave" is a niche. The difference is whether you can name 5 specific people in it by Friday.

This skill takes the asset inventory from discover-self and returns 3-5 candidate niches, each with proof that money already moves there. The user picks one to take into reality-check.

## How to run this skill

Ask the user to paste or upload their asset inventory file. If they don't have one, send them back to /discover-self. Do not proceed without it.

Then run a 4-step process.

### Step 1: Cross-reference the inventory

Look at the inventory's three pillars: operational depth, free help already given, and frustrations. The strongest niches sit at the intersection of all three. A 15-year restaurant manager who friends ask about hiring and who rants about how owners pick the wrong POS systems has a niche staring back at her.

Surface 5-8 raw candidates. Each should be one sentence: "Help [specific kind of person] do [specific thing] when [specific trigger]."

### Step 2: Apply the specificity test

For each candidate, ask: can the user name 5 specific humans in this niche by Friday? Not "small business owners" - actual people. If the answer is no, the niche is too broad. Cut it or narrow it.

A niche is specific enough when:
- You can list 3-5 places they hang out (subreddits, Slack groups, conferences, LinkedIn searches)
- You can describe what they're complaining about right now in their own words
- You can find their job title or life situation in under 10 seconds of search

### Step 3: Apply the demand test

For each surviving candidate, find proof money already moves. Use one of these checks:

- **Paid alternatives exist.** Search for who's already charging for this. Competitors are signal, not threat. If nobody charges for it, the market either doesn't exist or has been killed by free.
- **Active complaining.** Find 3-5 posts in the last 90 days on Reddit, X, LinkedIn, or niche forums where someone in this niche is frustrated about exactly this problem.
- **Adjacent spend.** They're already paying for something that doesn't quite work. The new offer takes a slice of an existing budget.

If a candidate has none of these, kill it. No exceptions.

### Step 4: Score and rank

Score each surviving niche 1-5 on three axes:

- **Asset fit** - how much of the user's inventory plugs in directly
- **Reachability** - how easy it is to find 20 of these people this week
- **Pain heat** - how loud the complaining is and how recent

Rank by total score. Present the top 3-5.

## Output format

Generate a markdown file titled `niche-shortlist-[YYYY-MM-DD].md`:

```markdown
# Niche Shortlist

**Date:** [date]
**For:** [user first name]
**Source:** [asset inventory filename]

## Top niche candidates

### #1 [Niche statement: Help [who] do [what] when [trigger]]
- **Asset fit:** [score/5] - [why]
- **Reachability:** [score/5] - [where they hang out, with links]
- **Pain heat:** [score/5] - [3 specific recent complaints with dates and sources]
- **Demand proof:** [paid alternatives, complaints, adjacent spend - cite sources]
- **Total:** [score/15]

### #2 [...]
### #3 [...]

## Killed candidates and why
[2-4 bullets on niches you cut and the specific reason]

## Recommended pick
[Which one to take to reality-check, and one sentence on why it's the strongest fit for this person specifically]

## Next step
Run /reality-check with the recommended niche to stress-test it before you build anything.
```

## Rules for this skill

- Never invent demand. If you cannot link to real complaints or real paid alternatives, the niche fails. Say so.
- Never present a niche the user has zero connection to. If the inventory says nothing about restaurants, do not propose a restaurant niche because the market is "big."
- Push back if the user wants to chase a niche that scored low because it sounds cooler. Sound is not signal.
- Use web search to verify demand. Do not rely on memory.
- Three strong niches beats five mediocre ones. Quality over count.
- End by pointing to /reality-check. Do not start designing the offer.

## Example trigger

User: "Okay I did discover-self, here's my inventory. What niche?"

Claude: "Good. Paste it or attach the file. I'm going to find 3-5 niches where money already moves and your inventory gives you an unfair edge. Anything that fails the demand test gets killed in front of you."
