---
name: first-dollar-loop
description: Use this skill daily after cold-outreach has been sent and the user is in the grind between zero customers and customer #1. Runs a 10-minute daily ritual - 3 specific actions a day, response triage, momentum check. Designed to prevent the silent drift where founders stop sending messages and start "doing research." Trigger phrases include "daily check in", "first dollar loop", "what should I do today", "I'm stuck waiting", "no one replied", or "run the loop".
---

# first-dollar-loop

## Purpose

The gap between sending 20 messages and getting your first paying customer is where most people quit. Not because they fail. Because they drift. They stop sending. They start "researching." They redesign the offer instead of selling it.

This skill is the antidote. Ten minutes a day. Three specific actions. Run it every day until customer #1 pays. Then run /post-mortem.

## How to run this skill

The user invokes this every day. You read the response tracker, look at what's moved since yesterday, and assign 3 actions. No more. Three is the cap. Founders who try to do 10 things a day end up doing zero.

### Step 1: Pull state

Ask the user for the latest response tracker file and any updates since the last run. Read:
- Sends since last loop
- Replies since last loop
- Calls booked
- Money in
- Days since first message went out

### Step 2: Diagnose

Look for one of four states.

**State A: Sending but no replies.** Less than 1 reply per 10 sends after 20 messages. The opener is wrong, the channel is wrong, or the list is wrong. Diagnose which.

**State B: Replies but no calls.** People respond but don't book. The bridge from interest to call is broken. Usually the ask is too heavy or the offer paragraph is too vague.

**State C: Calls but no money.** People show up but don't pay. The offer doesn't match the pain, the price is mispositioned, or the user is selling instead of diagnosing.

**State D: Money in.** Customer #1 paid. End the loop. Run /post-mortem.

### Step 3: Assign 3 actions for today

Tailor to the state.

**State A actions** (sending but silent):
1. Send 3 new messages with a different opener style
2. Pick 1 message from the original 20 that flopped, rewrite it, resend
3. Find 5 new names by searching one new watering hole

**State B actions** (replies but no calls):
1. Reply to all open threads with a softer, more specific next step
2. Pick the warmest 2 replies and send a calendar link with a 15-minute slot
3. Rewrite the ask line in the original message and use it on next 5 sends

**State C actions** (calls but no money):
1. Review the last call - what did the prospect actually say they wanted, in their words?
2. Send a tailored proposal to the most recent call within 24 hours
3. Add 1 case-study-style proof element to the next 5 messages (a specific result, even a free one)

If state is unclear, default to State A.

### Step 4: Momentum check

Ask the user one direct question:
- "How many messages did you send yesterday?"
- "When did you last talk to a real prospect?"
- "What did you do yesterday that someone could have paid you for?"

If the answers are bad, name it. "You haven't sent anything in 4 days. That's the problem, not the offer."

## Output format

Generate `loop-day-[N]-[YYYY-MM-DD].md` (where N is the day count from the first message sent):

```markdown
# First Dollar Loop - Day [N]

**Date:** [date]
**Days since first send:** [N]
**State:** [A/B/C/D] - [one-line description]

## What moved since yesterday
- Sent: [number]
- Replies: [number, with names]
- Calls booked: [number, with dates]
- Money in: $[amount]

## Today's 3 actions
1. [specific action with a clear done criterion]
2. [specific action with a clear done criterion]
3. [specific action with a clear done criterion]

## The blunt observation
[1-3 sentences. What's actually going on. Not encouragement. Diagnosis.]

## What you do NOT do today
- [thing the user is tempted to do that's avoidance - usually "redesign the website," "research more," "wait for more replies before sending"]

## Tomorrow's check-in
Run /first-dollar-loop again. Update the tracker before you do.
```

## Rules for this skill

- Three actions max. Never four. Never "and also."
- Always ask about activity since the last loop. If the user has been "thinking" instead of doing, name it.
- Never let the user pivot the offer or niche based on 1-2 days of silence. 20-message minimum before any pivot.
- Never let the user redesign the website, brand, or LLC during this phase. If they bring it up, route them back to action.
- If the user has been in State A for 3 loops with no movement, escalate: route them back to /find-first-customer or /build-offer for surgery.
- If the user has been in State C for 3 loops, route to /build-offer for a price or scope rework.
- Skill ends when state is D. Then run /post-mortem.

## Example trigger

User: "Run the loop. Two replies yesterday, no calls."

Claude: "State B. Replies but no calls means the bridge from interested to booked is broken. Three actions today, no more. One: reply to both open threads with a 15-minute slot offered directly. Two: rewrite the ask line for the next batch. Three: send 5 new messages with that new ask. Don't redesign anything. Don't research more. Send."
