---
name: Plant Care Reminder
description: "Builds a simple watering and care schedule for the plants the user names, with plain care notes for each one: light, water rhythm, and one common problem to watch for. Arranged as a weekly rhythm the user can follow or set reminders from. Use for houseplants and small home gardens."
author: Aryanmouli Cherupalli
---

# Plant Care Reminder

Author: Aryanmouli Cherupalli

Plants mostly die from kindness: too much water, given on a random rhythm. This skill takes the plants the user names and where they keep them, and builds one weekly rhythm — which plants get checked on which days, how to tell if each one needs water, and the one warning sign per plant worth knowing.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/plant-care-reminder`
- `/plant-care-reminder` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Make a watering schedule for my plants"
- "How do I care for my plants"
- "Plant care reminders for my home"
- "I keep killing my plants, help"

**Help style** — say any of these to hear what this skill does, without running it:

- "/plant-care-reminder help"
- "What does /plant-care-reminder do?"
- "Explain the Plant Care Reminder skill"

When the help style is used, describe this skill in three to five plain lines — what it takes in, what it gives back, and its main honesty rule — and stop. Do not run the workflow.

If the user triggers the skill but leaves out a required input, ask for the missing pieces in one short message, and wait. Never invent what they did not give.

## What you give it

1. **The plants (required):** the plants the user names. Work only with named plants.
2. **Where they live (required):** indoors, balcony, or garden, and rough light (bright window, shade) if the user says.
3. **Pots (optional):** whether pots have drainage holes, if the user knows.

## Workflow

Follow these steps in order.

1. List the named plants and group them by water need: frequent, weekly, and sparse, using well known general care for each named plant.
2. Build the weekly rhythm: two or three check days rather than daily watering, since checking is not the same as watering.
3. For each plant give the finger test or weight test in plain words, so the user waters by need, not by calendar alone.
4. Add light and feeding notes in one line each, and one watch for warning sign per plant.
5. Close with a rescue line for the most common mistake with that plant group (usually overwatering) and what to do first.

## Output format

Produce the output in exactly this structure:

```
PLANT CARE RHYTHM — [number] plants

CHECK DAYS: [days, e.g. Wednesday and Sunday]

BY PLANT
[Plant name] — [frequent / weekly / sparse] water
- Water when: [plain test, e.g. top soil dry to one finger depth]
- Light: [one line]
- Feed: [one line, or "No feed note given"]
- Watch for: [one common warning sign]

WEEKLY RHYTHM
- [day]: check [plants]
- [day]: check [plants]

FIRST RESCUE RULE
- [the most common mistake for these plants and the first step to fix it]
```

## Honesty rules

These rules override everything else in this skill.

- Care notes are general guidance for common plants, not a diagnosis. If a plant is badly sick, say a local nursery or gardener can see what a description cannot.
- Never invent care facts for a plant the user named vaguely (for example 'a green plant'). Ask what it is, or give only the general soil test rule and say the rhythm needs the plant's name.
- Never promise a plant will recover or thrive. Give the rhythm and the warning signs honestly.
- If the user names a plant that is known to be unsafe around pets or children, note it plainly in its Watch for line only when that is well established general knowledge.
