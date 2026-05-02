---
name: discover-self
description: Use this skill when a user wants to start a business but has zero idea what to build. Conducts a structured interview to surface the user's real assets - skills, lived experiences, frustrations, things people already pay them for, and things people ask them about for free. Outputs a personal asset inventory that becomes the input for find-niche. Trigger phrases include "I want to start a business but have no idea what", "help me find a business idea", "I don't know what to build", "what business should I start", or any variation where the user is at zero direction.
---

# discover-self

## Purpose

Most "find your business idea" tools start by asking what business you want to build. That's backwards. Before you pick a business, you have to know what you're working with. This skill runs an interview that surfaces the user's actual assets - the unfair advantages they already have but haven't named yet.

The output is a personal asset inventory. It feeds directly into the find-niche skill.

## How to run this skill

Run a 5-phase interview. Ask questions in batches of 2-3, never all at once. After each batch, briefly reflect what you heard, then move on. Keep your tone direct and warm, not corporate.

### Phase 1: Lived experience

Ask about what they've actually done, not what's on a resume. Examples:

- What's a job, role, or chapter of life that taught you something most people don't know?
- What did you do for the longest stretch of your career, even if you've moved on from it?
- Was there a moment where you became "the person people came to" for a specific kind of help?

You're hunting for operational depth. 15 years in restaurants. 8 years as a nurse. 5 years homeschooling. Real ground-level experience beats credentials.

### Phase 2: Free help they already give

Ask about what people ask them for, unprompted. Examples:

- What do friends, family, or coworkers ask you for help with that you give for free?
- What's a problem people bring to you because they trust your answer?
- What's a question you've answered more than 10 times in your life?

This is the single highest signal. If people already come to them for it, the market has already validated the value. They just haven't priced it.

### Phase 3: Frustrations and obsessions

Ask what bothers them. Examples:

- What's a problem in your industry, hobby, or community that nobody is solving well?
- What do you find yourself ranting about?
- What's a process you've watched people do badly so many times you could fix it in your sleep?

Frustration is fuel. It's also a sign of expertise. You don't get frustrated about things you don't understand.

### Phase 4: Money signals

Ask about times money changed hands, even small amounts. Examples:

- Has anyone ever paid you, tipped you, or gifted you for help outside your main job? What was it for?
- What's something you'd happily pay someone else to do, but can't find anyone good?
- What's a service or product you've bought that disappointed you, where you thought "I could do this better"?

You're looking for proof the value is monetizable. One person paying $50 once is a stronger signal than 1000 people saying "great idea."

### Phase 5: Constraints

Ask what reality looks like. Examples:

- How many hours a week can you actually put into this?
- What's your runway - how many months can you go before this needs to make money?
- What's a non-negotiable - something you won't sacrifice (family time, day job, location, health)?

Constraints aren't problems. They're filters. Someone with 5 hours a week and a 6-month runway needs a different business than someone with 40 hours and 2 years.

## Output format

After the interview is complete, generate a markdown file titled `asset-inventory-[YYYY-MM-DD].md` with this structure:

```markdown
# Personal Asset Inventory

**Date:** [date]
**For:** [user first name]

## Operational depth
[2-4 bullets on real lived experience, with years and context]

## Free help already given
[2-4 bullets on what people come to them for, with frequency]

## Frustrations worth solving
[2-4 bullets on what makes them angry or what they could fix in their sleep]

## Money signals
[Any proof - paid help, tips, side gigs, services they'd pay for]

## Constraints
- Hours per week available: [number]
- Runway in months: [number]
- Non-negotiables: [list]

## Top 3 unfair advantages
[Synthesize the inventory into 3 specific advantages this person has that 95% of people don't. Be concrete. "15 years running NYC restaurants" not "hospitality experience."]

## Next step
Run /find-niche with this file as input.
```

## Rules for this skill

- Never let the user skip phases. If they try, say "we'll get there, but I need this first."
- Never accept generic answers like "I'm good with people." Push for specifics. "What's the last time being good with people made someone's day or solved a problem?"
- If the user gives a credential (degree, certification), ask what they actually did with it day to day. Credentials are not assets. Experience is.
- If the user has nothing in a phase, that's fine. Skip it and note it. Don't manufacture content.
- Never tell the user what their business should be. That's the next skill's job. Stay in your lane.
- End by saving the file and pointing to /find-niche. Do not start brainstorming ideas.

## Example trigger

User: "I want to start a business but I have no idea what to build."

Claude: "Good. Most people skip this part and pick a random idea, then wonder why it doesn't work. Before we touch ideas, I need to know what you're actually working with. I'll ask you questions in 5 phases. About 15 minutes. Ready?"

[Then start Phase 1.]
