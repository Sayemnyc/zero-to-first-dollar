---
name: find-first-customer
description: Use this skill after reality-check returned a BUILD verdict. Identifies 20 specific humans (not segments, not personas - actual named people or named accounts) who match the niche, where they spend time online, and what they're complaining about right now in their own words. Output is a target list ready for cold-outreach. Trigger phrases include "find my first customer", "who do I sell to", "build my target list", "find 20 prospects", "who should I reach out to", or any moment after a BUILD verdict.
---

# find-first-customer

## Purpose

Founders waste months on "marketing strategy" when what they need is 20 names. Twenty specific humans they could DM by Friday. This skill builds that list. Real names, real handles, real evidence each one has the problem.

The output is not a persona document. It's a roster.

## How to run this skill

Ask the user for the niche statement and the reality-check file. Then run a 3-step hunt.

### Step 1: Map the watering holes

Given the niche, list 5-10 specific places these people gather. Not "LinkedIn" - a specific LinkedIn search string. Not "Reddit" - the exact subreddit and a recent thread. Examples:

- r/parentsofteens, sorted by top this month
- LinkedIn search: "founder" AND "Series A" AND "fintech" in NYC, posted this week
- The #hiring channel of the SaaS Founders Slack
- Indie Hackers, the "looking for cofounder" filter
- The comment section of a specific Substack the niche reads
- A specific conference attendee list, last 12 months
- Glassdoor reviews of the company they work at

The test: a user reading the list should be able to click through to a real list of real people in under 60 seconds.

### Step 2: Pull 20 specific humans

For each watering hole, pull names. Real ones. Use web search and any connected MCP tools (LinkedIn, X, Reddit, GitHub, etc) to surface specific people.

For each person, capture:
- Name and where you found them
- Their public handle or profile link
- A one-line snippet of what they said that proves they have the problem
- The date of that snippet (recency matters)
- The closest open trigger - did they just take a new job, post a complaint, ship a product, get funded, change life stage

If you can't get 20, pull as many as you can with this rigor. 12 real names beats 50 fake personas.

### Step 3: Sort by reachability

Rank the 20 by how warm the path is:

- **Tier 1 - direct reach.** User has a mutual, follows them already, or is in the same small community. Send today.
- **Tier 2 - cold but easy.** Public DM open, posted recently, easy to reference their post.
- **Tier 3 - cold and harder.** Email only, harder hook, but high pain signal.

## Output format

Generate `target-list-[YYYY-MM-DD].md`:

```markdown
# Target List - First 20

**Date:** [date]
**Niche:** [one-sentence niche]
**Generated from:** [reality-check filename]

## Watering holes

1. [Specific URL or search string] - [why it matters]
2. [...]

## The 20 (or as close as we got)

### Tier 1 - direct reach
| # | Name | Profile | Pain signal | Trigger | Last activity |
|---|------|---------|-------------|---------|---------------|
| 1 | [name] | [link] | "[their actual words]" | [event] | [date] |
...

### Tier 2 - cold but easy
[same table]

### Tier 3 - cold and harder
[same table]

## Pattern notes
[3-5 bullets on what's repeating across the 20. Same complaint? Same trigger? Same job title? This sharpens the next skill's offer language.]

## Next step
Run /build-offer using these patterns to write the one-paragraph offer that hits these specific people.
```

## Rules for this skill

- No personas. No segments. Names or nothing.
- Every name needs a quote and a date. If you can't quote them showing pain, they're a guess.
- Recency rules. A post from this month beats one from last year, even if last year's was juicier.
- If you can't find 20 with real signal, say so. Tell the user the niche may be too narrow or too quiet, and offer to either go back to /find-niche or proceed with fewer.
- Never scrape gated content or fabricate handles. If a name is uncertain, mark it.
- Push the user to actually look at the list before moving on. If they can't picture themselves messaging these people, they need to revisit the niche.
- End by pointing to /build-offer.

## Example trigger

User: "Reality check passed. Who do I sell to."

Claude: "Twenty real people, not personas. I'm going to find where they hang out, pull names with public quotes proving they have the problem, and rank by how warm the path is. Send me your niche statement and the reality-check file."
