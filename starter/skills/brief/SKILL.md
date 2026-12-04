---
name: brief
description: Turns what they want done into a written brief a fresh agent could do alone, and runs saved briefs with a check before they see the result. Use when they say "brief this", "save this task for later", "run this brief", or "run my briefs".
---
# Brief

A brief is a task written so an agent with nothing else could do it: `briefs/<YYYY-MM-DD title>.md`. A finished one moves to `briefs/done/`.

## Write a brief

1. Take what they said, typed or dictated: a long spoken ramble holds the context a typed line leaves out. Sort it into:

   - **Goal:** what they want, and why it matters
   - **Context:** who it is for, what exists, the notes and files to read first
   - **Done looks like:** the exact output, its format and length
   - **Avoid:** mistakes seen before, and what they already tried that did not work, from `taste.md`, the pages' `## Tried` and the skills' `## Mistakes to avoid`
   - **Check your work:** how to test it before showing them

2. Ask up to five questions about what is still unclear, under Questions.
3. For a big task, add the steps you would take, then say what you would do differently if it were yours, and what they may be missing.
4. Save it in `briefs/`. When they want it now, run it below.

When the same kind of brief is saved a third time, offer to make it a skill.

**Done when** the brief is saved and each field is filled or marked open.

## Run briefs

"Run my briefs" takes every brief in `briefs/`, and "run this brief" one.

1. Give each brief to a fresh helper agent with only the brief and the files it names, when your app has them; otherwise run them one at a time in this chat. A helper gives back its result and writes nothing.
2. Check each result against the brief's **Check your work**, and as a piece of work under the review skill. A result that fails goes back once with its misses. When it fails again, it waits for them.
3. Write what the results keep, one brief at a time, under Act, then report. What leaves this folder waits for their yes.
4. Add its result under `## Result`, and move a finished brief to `briefs/done/`. A stuck one stays in `briefs/`.

Ask nothing until every brief is done or stuck. Then send one summary: what is done, what failed, and what needs their decision.

**Done when** every brief ran and the summary names each one's state.
