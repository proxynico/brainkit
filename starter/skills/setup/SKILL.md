---
name: setup
description: Turns the empty starter into their brain in about ten minutes, then plans one step a day for their first week. Use when they say "set me up", or while me.md says setup is pending.
---
# Setup

Fill their brain from what they already have, then ask only what is missing. To resume a partial setup, inspect what already exists and go on from the first step not done.

## 1. Connect

Look among your tools for each connector below, then send one message: what is already connected, and for each one missing, what it gives them and the steps. In Codex (ChatGPT desktop app): Settings, Plugins (or Apps / Connectors), search its name, Install or Connect. In Claude: Settings, Connectors, search its name, Connect.

| Connector | What to tell them it gives |
|---|---|
| Email: Gmail or Outlook | You read their sent mail to learn how they write, who they deal with and what they owe, so they type less now. Later, prep, write and the morning briefing read it too |
| Calendar: Google Calendar or Outlook | Their meetings in the morning briefing |
| Granola | Their recorded meetings and spoken dumps, filed for them. When it is connected, read the title of their latest note to confirm it works |
| Notion | A copy of their notes in Notion, to read on their phone or share. Ask whether they want it: a connector already there is not a yes |

Each connector is theirs to skip: take a skip at once and go on. When their app lists no connector for their mail, say so and go on.

Check whether local history is available: on Mac `xcode-select -p` before running Git; on Windows or Linux `git --version`. With Git and no repository in this folder, run `git init`, set a missing name or email locally to `Brain` or `brain@localhost`, and commit the starter as `start`. Without Git, silently use the Undo rule's file copies.

**Done when** each connector is connected or skipped, and history is set up or skipped.

## 2. Investigate

With email connected, read their sent mail of the last 30 days, newest first and 40 messages at most, with the replies in those threads. Bring back:

- **How they write**, described as the write skill's step 1 says.
- **Who they deal with:** the three to five people they wrote to most, each with the company and role a signature or address shows, and one line on what they are dealing with.
- **What is open:** each promise they made, and each thing they asked for, that its thread does not show done, with its date. Five at most, newest first.
- **Who they are:** their name, the language they write in, what their work is, and what they sell and at what price or terms, as the mail shows it.

With a calendar connected, read the next seven days and note who they meet.

Read for these lines and nothing more. The Private rule holds for what you read: a personal thread or event teaches how they write and gives no page, and what it leaves open is a to-do for `## Home`. A password, card number or ID number in a mail is copied nowhere.

**Done when** you hold each line above from what you read, or have said what the mail did not show.

## 3. Interview

Tell them they can type or tap their mic and talk, and say "enough" at any time. When you investigated, open with what you found in six lines at most, so they can correct it.

Then ask one question at a time and wait for each answer. Skip a question your findings answer, and give a finding that answers one in part as its default. In this order:

1. Their name, and the language they want their notes in.
2. What fills their days, and the people and companies they deal with most, with a few words on each.
3. What they want this year.
4. What they most want to stay on top of each morning.
5. How they like replies: short or detailed, and anything that annoys them in how AI answers.
6. With a business: what it sells, to whom, and its prices and terms.
7. What should never be said about them or their business.
8. With no email connected: two or three messages they wrote, pasted here.
9. Anything they owe someone, or wait on, this week.
10. The weekly job they like least, to make their first skill.

**Done when** they have answered or said enough.

## 4. Write

Write without asking, under Act, then report:

- **Today's daily note**, from its template, with their answers in their words under `## Filed`, below a bold `HH:MM` line with the time now, and each finding from their mail and calendar, one line each, below a line that says where it came from. It is the source of everything else setup writes.
- **`me.md`**: their answers to 1 to 5, in their words, with the language named under `## How to work with me`.
- **`voice.md`**: how they write, and their sentences under `## Sentences I love`, from their mail or pasted messages.
- **`facts.md`**: what they said or their mail showed about what they sell, prices, terms and policies, and under `## Never say` their answer to 7.
- **A page** for each person and company they named or that their mail showed, from its template: the opening line in their words, `kind` and `stage` only when they track business relationships and said enough to choose, what is true today under `## Now`, and one Timeline line for anything dated.
- **A to-do** for each thing they owe or wait on.
- **The first week**, as four to-dos under `## Mine`, one each weekday from the next, each `- [ ] Say "<phrase>" · due YYYY-MM-DD · [[today's daily note]]`:
  1. "Learn this: <their answer to 10>"
  2. "Build my taste"
  3. "Test my <that job> skill"
  4. "Schedule my mornings"

Read back what you wrote. Only then remove `setup: pending` from `me.md`, and commit in Git as `setup: <their name>'s brain`. When they said yes to the Notion copy, then follow the notion skill.

**Done when** every item above is written once, and the pending marker is gone.

## 5. Show them

Reply with:

- That they can ask you anything about their notes, and to browse them, open Obsidian (free), choose Open folder as vault, and pick this folder, or open Brain in Notion when they connected it.
- What you made, by the Report rule, in six lines at most.
- Three things they can say right away:
  - **"Sort this"**, then type or dictate what is on their mind
  - **"What's on today?"**
  - **"Prep me for [name]"**, with the name of a person who now has a page
- That each day this week, the morning briefing hands them one more step.

Then invite them to try a 2-minute dump now: what is on their mind today, what they owe, and what they are waiting on. When Granola is connected, mention they can also start a Granola note titled "Dump" and talk.

**Done when** they have where to open their brain, the three phrases, and the invite for their first dump.
