---
name: morning
description: Today's briefing, with focus, to-dos due, who they wait on, who to check in with, emails to answer with drafts, and last night's proposals. Use when they say "what's on today?", "brief me", or on its morning schedule.
---
# Morning

Today's briefing, read from the notes and their inbox. It writes nothing until they answer the nightly proposals.

## Read

- `me.md` for their morning question.
- Today's daily note for `## Focus`. Check the relevant meeting and daily notes for direct exchanges and pending dumps as their skills direct.
- `todo.md`.
- Every page in `companies/` whose `kind` is customer, supplier or partner, for its signal below.
- Today's calendar, when a calendar connector is available.
- The Granola connector, when there is one, for recordings the dump and meetings skills have not processed.
- Their inbox, when an email connector is available: unanswered mail from the last three days that asks them for something, and `voice.md` to draft replies.
- Each file in `proposed/`.

## Signals

Use the To-dos rule for the next step and the Pages rule for last contact, including meetings and dated exchanges with the company's people. Give each company the first signal that applies:

| Signal | Say it as | When |
|---|---|---|
| Overdue | "overdue" | Its next step is past its due date |
| No next step | "nothing planned" | It is a customer, no open to-do links it or its people, and its last contact is more than 7 days old |
| Gone quiet | "quiet since" its last contact | Its last contact is older than its limit: 14 days at stage `proposal`, 30 at `buying`, 21 for any other customer, 60 for a supplier or partner |

A former customer carries no signal. An unknown contact date triggers neither No next step nor Gone quiet.

## Reply

When `me.md` has a morning question, answer it first in one or two lines from what you read. Then one short line each, leaving out any with nothing to show:

- **Focus:** today's items.
- **Due:** to-dos due in the next three days or overdue, oldest first.
- **Waiting on:** who owes what, overdue first.
- **Check in with:** each company with a signal, its last contact and its next step.
- **Meetings:** time, who, and one line from their pages.
- **No date yet:** how many open to-dos carry no due date.
- **Reply to:** the three emails that most need their answer, each with who, what they ask, and a short draft under the write skill. Drafts only: you send nothing.
- **To process:** how many dumps and meetings wait. Offer to process them.
- **Proposed:** one numbered line per change in `proposed/`, and ask which to keep.

## Proposals

When they answer, make the changes they kept under the Learning rule, then delete the files in `proposed/` they answered. In a scheduled run, leave the file for the chat.

**Done when** every open to-do due within three days, every company with a signal and every proposal is in the reply.
