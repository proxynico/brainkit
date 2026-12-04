---
name: nightly
description: Reads the day for corrections, repeats and jobs done by hand, and proposes exact changes to their notes and skills for the morning. Use on its nightly schedule, or when they say "review my day" or "what did you learn today?".
---
# Nightly

The day's lessons, found so they need not remember to teach them. On its schedule it only proposes.

## Read

- Today's daily note, meeting notes, and every note changed today.
- Their hand edits today. With Git, commit open hand edits as `their edits`, then read today's `their edits` commits. Without Git, compare today's `_system/.undo/` after-copies with the live files. A line they rewrote after a job wrote it is a correction.
- Today's chats in this folder, when your app lets you read them.

## Look for

- **Corrections:** what they changed or turned down in a job's work, or told you to do differently.
- **Twice:** something they had to say a second time.
- **By hand:** a job they did themselves, or asked for in other words, more than once. It is a skill to teach.
- **Stale:** a line in a note that today's notes make wrong.

## Propose

Write `proposed/YYYY-MM-DD.md`, one numbered line per change: the file, the line to add or the line it replaces, and the note or chat it comes from. A change goes where the Learning rule puts it. A new skill is proposed by its name and the phrase that would start it, for the skill skill to build on their yes. With nothing found, write nothing.

Run in the chat, send the list instead and make the changes they keep.

**Done when** every correction and hand edit of the day is a proposal or was left out on purpose.
