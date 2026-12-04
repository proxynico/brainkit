---
name: skill
description: Saves a job they describe, or just did with you, as a skill they start with a short phrase, and changes or removes one. Use when they say "learn this", "from now on, when I say", "save that as a skill", "write down how we do this", or "forget the quote skill".
---
# Skill

A skill is one job written down so any fresh chat can do it their way: `skills/<name>/SKILL.md`, and any examples beside it. This skill saves one, changes one, or removes one.

## 1. Place

Choose by what they ask:

| It is | It goes to |
|---|---|
| A job they will ask for again, with steps | A new skill, by steps 2 to 4 |
| A change to a job that exists, theirs or the starter's | That skill, edited, by step 4 |
| A skill they no longer want | Its folder, removed, by step 4 |
| How they want replies or to be worked with | `me.md`, under `## How to work with me` |
| A lasting decision | The Decisions rule |

For a preference or decision, follow its rule and finish. Continue below for a skill.

**Done when** what they asked has one place.

## 2. Get the job

The best skill comes from a job done once and corrected until right. When they only describe it, offer to do it once together now on a real case, and take the skill from that run.

A skill needs five things: the phrases they will say to start it, what it reads, what it gives back, what it keeps in the notes, and what finished looks like.

- When they did the job with you in this chat, take all five from how it went, every correction included.
- When they only described it and want no run, take the five from their words and work one example: a case from their message or the notes, or else a made-up one you name as made up. The example writes nothing to the notes.

Sort each detail into fixed or given. Fixed is a choice that holds every time, such as a length, a tone or a closing line, kept in their words. Given is what changes each time, such as the customer or the figures: they say it when they start the skill, and the skill asks for one that is missing.

**Done when** you hold the five, and each detail is fixed or given.

## 3. Draft

Keep one job per skill: a skill that does two jobs does both worse. Write `skills/<name>/SKILL.md`, the name in lowercase with hyphens, such as `quote-for`:

- Frontmatter: `name`, and `description` saying what it does and, after "Use when they say", the phrases they say out loud for it. The description is how a fresh chat picks the skill, so it carries their words.
- `# <Name>`, then one line on what it does, and what they give each time.
- The steps in order and in plain words, each with its reason, such as "Never estimate a number, because people forward this email". A reason lets the job decide well in a case nobody foresaw.
- What it reads named by its path in Layout, its connector, its app, or as their message alone. A step that works an app follows the computer skill.
- What it keeps goes to a place Layout names, through the rule or skill that owns that place. A draft or an answer stays in the chat.
- `## Before you finish`: the checks that say it is right, ending in **Done when**.
- `## Mistakes to avoid`: one dated line per correction from the run.
- A rule from `AGENTS.md` named, such as "under Act, then report", and never copied or changed.

When they have examples of the output they loved, save up to three beside it as `skills/<name>/example-1.md` and name them in a step: examples teach more than rules.

Keep it to a page.

**Done when** another agent could run the job from the file alone and get what they got.

## 4. Check and write

Write the skill, its examples, the edit or the removal. For a new or changed skill, start a fresh helper agent when your app has them, with only the skill, the files it reads, and the example's input, and compare what it gives with the example. When it needed something the file lacks, add that to the file and run again.

Then reply with the result of the run, the steps in plain words, and the phrase that starts it. Follow Undo for the files this job wrote.

**Done when** the skill is written, edited or removed, and the Report gives the phrase to say.
