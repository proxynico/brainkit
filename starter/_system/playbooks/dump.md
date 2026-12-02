# Dump

A dump is the person thinking out loud: their journal, personal and work alike. This playbook puts it in the day's daily note, then sends its to-dos and work facts where they are used.

A dump arrives one of three ways:

- **Recorded.** A Granola note whose title starts with "Dump". Match its link in the daily note. Under `## Filed`, skip it. Under `## Dump`, reuse that pending passage exactly once, keeping any hand edits. For old entries without links, use the recording date and start time.
- **Typed.** `## Dump` holds text waiting to be sorted. Keep it in their words and skip step 2. Older notes mix filed and new text below a bold time. A matching filed task or fact is evidence the corresponding words were sorted. A bold time alone does not settle new handwriting beneath it. In a read-only count, exclude confirmed old text and name uncertain passages separately. When sorting, ask which unclear words are new and move confirmed old text to `## Filed` on approval.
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

1. **Daily note.** Start from its template when missing. For new chat or recorded text, put their cleaned words under `## Dump` first, with the recording link and start time when available. Reuse a matching pending entry. For local undo, preserve that state as `their edits` in Git or as the daily note's before-copy without Git, even for a new note. Move just the approved passage to `## Filed` with its bold start time (now for typed or chat text) and the recording link when available. Leave other pending text under `## Dump`. Replace Focus only when they gave new priorities.
2. **To-dos, pages, calls and about-them items** they approved, each with the daily note as its source.

**Done when** every approved item is written and the Report is sent.
