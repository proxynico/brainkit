---
name: meetings
description: Turns recorded or pasted meetings into meeting notes, lines on the pages of who was there, and to-dos. Use when they say "process my meetings", "file this meeting", or paste meeting notes.
---
# Meetings

Turns recorded or pasted meetings into meeting notes, lines on the pages of who was there, and to-dos.

A meeting arrives one of two ways:

- **Recorded (Granola).** Through the Granola connector, when connected.
- **In the chat.** Notes, a transcript, or a spoken recap of a meeting they paste or dictate here.

## 1. Find

Match each meeting against saved notes and the others in this batch. Match the recording ID first. With no ID match, compare date, time, participants and what was discussed, including figures, for recordings and pastes alike. Search by content when the date is missing. If it could be an update or a different meeting, ask which before writing. For an existing meeting, keep its note and links; propose only missing or corrected details, including the recording ID on a matched paste. Check open to-dos and completed promises in tasks and recaps before proposing a follow-up again. An unchanged, fully filed repeat ends here.

For recordings, list the last 14 days through Granola or the window they name. Skip titles starting with "Dump". Show unfiled recordings and take them all unless they pick. Without Granola, invite them to paste or dictate their notes.

**Done when** you hold the meeting text from chat, they have seen the list of unprocessed recordings, or you have said there is none.

## 2. Draft

For each recorded meeting, read its transcript. When their Granola plan gives no transcript, read Granola's own notes and say in the report that the note came from a summary. Draft a note from the meeting template:

- **Title and date.** Use `YYYY-MM-DD <who or what it was about>`, dated when it started. If the date is missing, look for it or ask, offering today for confirmation. If still unknown, hold the draft without advancing last contact. Keep a supplied start time beside With. For a different meeting with an occupied title, add the topic or start time as `HH-MM`, then a number if needed. Keep both notes.
- **With.** Everyone there, each linked to their page and company. Correct each name against the pages and their `aliases`. A name that matches nothing is a question in step 3, with your best reading as its default.
- **Summary.** In up to five lines, say what the meeting was for and where it ended, as far as the source shows.
- **Decided.** One line per decision, with who made it.
- **Notes.** The substance by topic, with each figure as it was spoken.

Then list what leaves the note:

- **To-dos.** Each promise with its owner and the date given, and each to-do the meeting shows is done, under the To-dos rule. A date they agreed to be somewhere is a to-do of theirs. Any other promise with no clear owner stays in the note.
- **Pages.** What the meeting changes for each person, company or project it was mainly about, under the Pages rule.
- **New pages.** A person, company or project the Pages rule gives a page.
- **Decisions.** A lasting decision of theirs, under the Decisions rule.

**Done when** every meeting they took has a draft and its list.

## 3. Ask

Send the questions the drafts left open, under Questions. With none, go straight on.

**Done when** they have answered, or there was nothing to ask.

## 4. Write

1. **Meeting note** at `meetings/<title>.md`, with its Granola ID in `recording:` once matched, even if the original note was pasted. A paste without an ID leaves the existing value alone.
2. **Daily note** of that date, created from its template when missing: one line linking the meeting under `## Meetings`.
3. **To-dos, pages and decisions** from the list, each with the meeting note as its source.

**Done when** each distinct meeting has its own note and one daily link, each follow-up is filed once, and the Report gives each meeting's Summary and Decided.
