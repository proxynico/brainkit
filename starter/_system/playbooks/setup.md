# Setup

Set up their notes using what they already have. To resume a partial setup, use the saved store and parts in step 5, inspect what already exists and get approval for any work whose approval you cannot recover.

## 1. Choose where the notes live and how big to start

Ask two questions in one message, and take the first answer of each as the default.

Where your notes live:

1. **Notion (recommended).** Your notes live online, so you can read them on your phone and computer, with tables for to-dos and contacts.
2. **Obsidian.** Your notes stay as files in this folder on this computer.

How big to start. It grows whenever you ask:

1. **Basic (recommended).** A daily journal, one to-do list, and a page for each person.
2. **Personal.** Basic, plus a library for things worth keeping and a recap of each week.
3. **Work.** Personal, plus companies, meetings, and a handbook of how your business works.

**Done when** they have chosen both.

## 2. Connect

Look among your tools for each connector below, then send one message: what is already connected, and for each one missing, what it gives them and the steps. In Codex (ChatGPT desktop app): Settings, Plugins (or Apps / Connectors), search its name, Install or Connect. In Claude: Settings, Connectors, search its name, Connect.

| Connector | When | What to tell them it gives |
|---|---|---|
| Notion | They chose Notion. Wait until it is connected | Where their notes live |
| Email: Gmail or Outlook | Always offered | You read their sent mail to learn how they write and who they deal with, so they type less now. Later, prep and write read it too |
| Calendar: Google Calendar or Outlook | Always offered | Their meetings in the morning list |
| Granola | Checked silently. When it is connected, read the title of their latest note to confirm it works. When it is not, say nothing now | Meetings recorded and filed |

Email and calendar are theirs to skip: take a skip at once and go on. When their app lists no connector for their mail, say so and go on.

For Obsidian, check whether local history is available. On Mac check `xcode-select -p` before running Git; on Windows or Linux check `git --version`. Without Git, silently use the Undo rule's file copies and carry on.

**Done when** Notion is connected if they chose it, and email and calendar are each connected or skipped.

## 3. Investigate

With email connected, read their sent mail of the last 30 days, newest first and 40 messages at most, with the replies in those threads. Bring back:

- **How they write**, described as `write.md` step 1 says.
- **Who they deal with:** the three to five people they wrote to most, each with the company and role a signature or address shows, and one line on what they are dealing with.
- **What is open:** each promise they made, and each thing they asked for, that its thread does not show done, with its date. Five at most, newest first.
- **Who they are:** their name, the language they write in, and what their work is, as the mail shows it.

With a calendar connected, read the next seven days and note who they meet.

Read for these lines and nothing more. The Private rule holds for what you read: a personal thread or event teaches how they write and gives no page, and what it leaves open is a to-do for `## Home`. A password, card number or ID number in a mail is copied nowhere.

With neither connected, skip this step.

**Done when** you hold each line above from what you read, or have said what the mail did not show.

## 4. Ask

Send one short numbered message. Tell them they can type or tap their mic and talk, in any order, and skip anything.

When you investigated, open with what you found in six lines at most, so they can correct it. A question your findings answer is left out, and one they answer in part carries the finding as its default. Otherwise ask:

1. Your name, and the language you want your notes in.
2. What fills your days, and the people and companies you deal with most, with a few words on each.
3. What you most want to stay on top of right now, and how you like replies (short or detailed).
4. With no email connected: two or three messages you wrote, pasted here, so drafts sound like you.

**Done when** they have replied.

## 5. Write

Send the list of everything you will create, under Approval, with each page and each to-do on its own line so they can strike one. Wait for their yes.

After approval, initialize local history for Obsidian if Git is available and this folder lacks its own repository. Set missing Git name or email locally to `Brain` or `brain@localhost` and commit the starter as `start`. Use Undo for the remaining writes.

Keep `setup: pending` in `_system/store.md` while saving `store: notion` or `store: obsidian` and the `parts:` line:

| Size | `parts:` |
|---|---|
| Basic | `daily, todo, people` |
| Personal | `daily, todo, people, library, weeks` |
| Work | `daily, todo, people, library, weeks, companies, meetings, company` |

For Notion, build or resume Brain as `_system/notion.md` says. Match existing notes, rows and promises before filling in missing approved items. Recover the approved inputs from the chat or ask for the missing details. Keep to the active parts:

- **Today's daily note**, from its template, with their intro in their words under `## Filed`, below a bold `HH:MM` line with the time now. Under it, each finding from their mail and calendar that they approved, one line each, below a line that says where it came from. It is the source of everything else setup writes.
- **About me** from their answers, in their words, with what they want to stay on top of as their morning question, the language named under `## How to work with me`, and how they write under `## How I write` when their mail or their pasted messages showed it.
- **One page** for each person and company they named or approved, from its template: the opening line in their words, `kind` and `stage` only when they track business relationships and said enough to choose, what they said is true today under `## Now`, and one Timeline line for anything dated they said.
- **A to-do** for each thing they said or approved that they must do or are waiting for.

Read back the approved notes, tasks and store settings. Only then remove `setup: pending` and any temporary setup name. In a local Git brain, commit as `setup: <their name>'s brain`.

**Done when** the store opens, every approved item is present once, and the pending marker is gone.

## 6. Show them

Reply with:

- Where to open their brain: the Notion link to Brain, or in Obsidian, Open folder as vault and this folder.
- Three starter things they can say right away:
  - **"Process my dump"** (or just type/dictate thoughts and say **"Sort this"**)
  - **"What's on today?"**
  - **"Prep me for [name]"**, with the name of a person who now has a page
- A one-line note that they can also say **"Process my meetings"**, **"Do my week"**, **"File this"**, or **"Undo that"**, and below Work size, that their brain grows when one of these needs more, or when they say **"make it a Work brain"**.

Then invite them to try a 2-minute dump right now: what is on their mind today, what they owe, and what they are waiting on. When Granola is connected, mention they can also start a Granola note titled "Dump" and talk.

**Done when** they have where to open their brain, the three starter prompts, and the invite for their first dump.
