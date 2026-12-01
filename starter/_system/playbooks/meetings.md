# Meetings

Turns recorded or pasted meetings into meeting notes, lines on the pages of who was there, and to-dos.

A meeting arrives one of two ways:

- **Recorded (Granola).** Through the Granola connector, when connected.
- **In the chat.** Notes, a transcript, or a spoken recap of a meeting they paste or dictate here.

## 1. Find

When they pasted or dictated a meeting in chat, take that text and move to step 2.

Otherwise, through the Granola connector, list the meetings of the last 14 days, or of the window they name. A meeting is unprocessed when no note in `meetings/` carries its Granola ID in `recording:`. Skip any titled "Dump": the dump playbook owns those. Show the list and take them all unless they pick. If no Granola connector is connected, tell them they can paste or dictate their meeting notes right here and you will file them.

**Done when** you hold the meeting text from chat, they have seen the list of unprocessed recordings, or you have said there is none.

## 2. Draft

For each recorded meeting, read its transcript. When their Granola plan gives no transcript, read Granola's own notes and say in the report that the note came from a summary. Draft a note from the meeting template:

- **Title and date.** `YYYY-MM-DD <who or what it was about>`, on the day the meeting started (or today if no date is given).
- **With.** Everyone there, each linked to their page and company. Correct each name against the pages and their `aliases`. A name that matches nothing is a question in step 3, with your best reading as its default.
- **Summary.** Three to five lines: what the meeting was for and where it ended.
- **Decided.** One line per decision, with who made it.
- **Notes.** The substance by topic, with each figure as it was spoken.

Then list what leaves the note:

- **To-dos.** Each promise with its owner and the date given, and each to-do the meeting shows is done, under the To-dos rule. A promise with no clear owner stays in the note.
- **Pages.** What the meeting changes for each person or company it was mainly about, under the Pages rule.
- **New pages.** A person or company the Pages rule gives a page.
- **Calls.** A lasting decision of theirs, proposed as the Calls rule says.

**Done when** every meeting they took has a draft and its list.

## 3. Approve

For each meeting, send its Summary and Decided, then one list under Approval.

**Done when** they have said yes.

## 4. Write

1. **Meeting note** at `meetings/<title>.md`, with the Granola ID in `recording:` when it came from Granola, otherwise blank.
2. **Daily note** of that date, created from its template when missing: one line linking the meeting under `## Meetings`.
3. **To-dos, pages and calls** they approved, each with the meeting note as its source.

**Done when** every approved note, line and to-do is written and the Report is sent.
