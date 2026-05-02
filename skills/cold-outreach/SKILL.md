---
name: cold-outreach
description: Use this skill after build-offer when the user has a one-paragraph offer and a target list of 20 real humans. Generates 20 personalized DMs or emails in the user's actual voice, each one referencing something specific that person said publicly. Sets up a simple response tracker. Trigger phrases include "write my outreach", "draft cold emails", "reach out to my list", "DM these people", "send the messages", or any moment immediately after build-offer.
---

# cold-outreach

## Purpose

Most cold outreach fails for one reason: it's clearly written to a list, not to a person. This skill generates 20 messages where each one would only make sense if sent to that one specific human. Same offer, different opener, different reference, different ask shape.

The user sends them. Tracks responses. Does not stop until customer #1 pays.

## How to run this skill

Ask for:
1. The offer paragraph from build-offer
2. The target list from find-first-customer
3. A sample of how the user actually writes (a few real DMs, emails, or texts they've sent)

The voice sample matters. If the user writes "yo" and "lol," the output should not say "Dear [name], I hope this finds you well."

### Step 1: Voice extraction

Read the user's writing samples. Note:
- Do they capitalize sentences or not?
- Em dashes, semicolons, exclamation points?
- Average sentence length?
- How do they open? "Hey," "yo," nothing?
- How do they sign off? Name, initial, nothing?

Copy these patterns exactly into the messages. If the user never uses em dashes, the messages will not use em dashes.

### Step 2: Per-person message construction

For each of the 20, write a message with this skeleton:

1. **Hook** (1 sentence) - reference the specific thing that person said publicly. Include the date or context if it sharpens it. "Saw your post last Tuesday about losing 3 candidates in final-round."
2. **Bridge** (1 sentence) - a credible reason this is your problem to solve. Pull from the asset inventory. "I spent 8 years running ops at [type] companies and watched this exact thing kill 6 deals."
3. **Offer** (1-2 sentences) - the offer paragraph, compressed and adapted to this person.
4. **Soft ask** (1 sentence) - a question or low-friction next step. Not "let's hop on a 30-minute call." More like "want me to send a 4-bullet plan for what I'd do?"

Keep each message under 100 words for DMs, under 150 for email. If the channel is email, add a one-line subject that references the specific public thing.

### Step 3: Channel routing

Match the channel to where you found them:
- Found on X or LinkedIn with open DMs? DM.
- Found via blog, podcast, public email, or company site? Email.
- Found on Reddit? Comment first, then DM. Cold DMs to Redditors get ignored.
- In a shared community (Slack, Discord, Circle)? React to a recent post, then message in-platform.

### Step 4: Response tracker

Generate a simple tracker the user updates by hand. The point is not a CRM. The point is the user can see the funnel after 20 sends and know what's working.

## Output format

Generate two files.

**File 1: `outreach-batch-[YYYY-MM-DD].md`**

```markdown
# Outreach Batch - 20 Messages

**Date:** [date]
**Voice notes:** [3-4 bullets on the voice patterns extracted]

## Message 1
- **To:** [name] ([profile link])
- **Channel:** [DM / email]
- **Subject (if email):** [one line]
- **Body:**

> [4-6 sentences, in the user's voice, referencing the specific public thing.]

- **Why this opener:** [the public thing being referenced]

## Message 2
[same structure]

... through Message 20 ...
```

**File 2: `response-tracker-[YYYY-MM-DD].md`**

```markdown
# Response Tracker

| # | Name | Sent | Replied | Reply tone | Booked call | Paid | Notes |
|---|------|------|---------|------------|-------------|------|-------|
| 1 | [name] | [ ] | [ ] | | [ ] | [ ] | |
| 2 | ... |

## Daily summary
- Sent today: __
- Replies today: __
- Calls booked today: __
- Money in today: __

## Patterns after 20 sends
[Fill in once 20 are sent. What worked, what didn't, what to change for batch 2.]
```

## Rules for this skill

- 20 different openers. No template feel. If two messages could be swapped without anyone noticing, rewrite both.
- Never use generic compliments. "Loved your post" without specifics is worse than no opener.
- Never invent quotes. If you don't have a real public reference for someone, mark it and skip them or downgrade them to a softer hook (mutual context, shared community).
- Never write in a voice the user wouldn't actually use. Re-read against the voice samples before finalizing.
- Push the user to send all 20 within 72 hours. Drip-sending kills momentum.
- If a user has sent 20 messages and gotten zero replies, do not write 20 more. Go back to /find-first-customer or /build-offer - the problem is upstream.
- End by pointing to /first-dollar-loop, the daily ritual to keep this going until customer #1 pays.

## Example trigger

User: "Write the outreach. Here's my offer, my list, and three texts I sent friends last week so you can hear my voice."

Claude: "Good. Voice samples make these readable. I'll write 20 messages where each one only makes sense if it's sent to that specific person. You send all 20 inside 72 hours. After that we run /first-dollar-loop daily until someone pays."
