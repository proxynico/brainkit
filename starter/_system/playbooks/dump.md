# Dump

A dump is the person thinking out loud: their journal, personal and work alike. This playbook puts it in the day's daily note, then sends its to-dos and work facts where they are used.

A dump arrives one of three ways:

- **Recorded.** A Granola note whose title starts with "Dump". It is unprocessed when the daily note of its date has no bold `HH:MM` line with its start time under `## Dump`.
- **Typed.** Text they wrote under `## Dump` in a daily note, with no bold `HH:MM` line above it. It stays as they wrote it: skip step 2, and in step 5 add only the `HH:MM` line above it, with the time now.
- **In the chat.** Text they paste or dictate after asking you to process it.

## 1. Fetch

For each unprocessed recording, read its transcript through the Granola connector. When their Granola plan gives no transcript, read Granola's own notes for it and say in the report that the dump came from a summary.

**Done when** you hold the text of every unprocessed dump, or have said there is none.

## 2. Clean

Write the dump as they said it, in the first person and in their notes language:

- Correct each name against the pages and their `aliases`. A name that matches nothing is a question in step 4, with your best reading as its default.
- Remove filler, false starts and repetition, and break paragraphs by subject.
- Leave out a garbled passage that nothing settles.
- Add no summary, heading, comment or interpretation. A link on a name is the one addition.

**Done when** the cleaned text holds every point they made and nothing they did not.

## 3. Sort

List what leaves the dump. Each item quotes or closely follows their words and names where it goes:

- **Focus.** The priorities they state for the day, at most three. When they state none, there is no Focus item.
- **To-dos.** What they say they must do, what they say someone owes them, and what they say is now done, under the To-dos rule.
- **Pages.** What they say about a work person or company: where things stand, a decision about them, a judgment, a lesson, an open issue. Each goes on its page under the Pages rule.
- **New pages.** A person or company the Pages rule gives a page.
- **Calls.** A lasting decision, proposed as the Calls rule says.
- **About them.** A goal, belief or pattern worth keeping, proposed for `me/about.md`.

Everything else stays in the dump.

**Done when** every to-do and every work point in the dump is an item or was left in the dump on purpose.

## 4. Approve

Send the list under Approval. The cleaned dump itself needs no approval: they read it in the daily note.

**Done when** they have said yes.

## 5. Write

1. **Daily note** for the dump's date, created from its template when missing. For a recorded or chat dump, append the cleaned text under `## Dump` first, without the bold `HH:MM` line. When notes live in this folder, preserve their words before sorting: with Git, commit the daily note alone as `their edits`; without Git, take the `_system/.undo/before/` backup now. Then add the bold `HH:MM` line above the dump text (start time of the recording, or time now for a typed or chat dump) and put any Focus items under `## Focus`, replacing what was there, so an undo keeps their words and removes the `HH:MM` marker so the dump can be processed again.
2. **To-dos, pages, calls and about-them items** they approved, each with the daily note as its source.

**Done when** every approved item is written and the Report is sent.
