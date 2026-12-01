# Setup

Turns the empty starter into this person's brain, in one short sitting of about 10 to 15 minutes.

## 1. Choose where the notes live

Ask one question, and take the first as the default:

1. **Notion (recommended).** Your notes live online, so you can read them on your phone and computer, with tables for to-dos and contacts.
2. **Obsidian.** Your notes stay as files in this folder on this computer.

**Done when** they have chosen.

## 2. Check the tools

- **Notion**, when they chose 1. Look for a Notion connector among your tools. When there is none, give them the steps for their app and wait until it is connected. In Codex (ChatGPT desktop app): Settings, Plugins (or Apps / Connectors), search Notion, Install or Connect. In Claude: Settings, Connectors, search Notion, Connect.
- **Recordings (optional).** Check silently for a Granola connector. If it is already connected, read the title of their latest note to confirm it works. If not, do not ask them to install it now: tell them they can type or use voice dictation right in this chat, and add Granola anytime later if they want automatic meeting recording.
- **Undo**, when they chose 2. Check silently whether Git is already available: on a Mac run `xcode-select -p` first (do not run `git` if that fails), and on Windows or Linux run `git --version`. When Git is present and this folder is not yet a repository, run `git init`, set `user.name` to `Brain` and `user.email` to `brain@localhost` for this folder when `git config user.name` prints nothing, and commit every file as `start`. When Git is missing, say nothing about Terminal or installing Git: Undo works automatically through `_system/.undo/`.

**Done when** Notion is connected if they chose it, and you know whether Granola is connected.

## 3. Quick intro

Send one short numbered message. Tell them they can type or tap their mic and talk, in any order, and skip anything:

1. Your name, the language you want your notes in, and whether this brain is for work, personal life, or both.
2. What fills your days, and the people (and companies, if for work) you deal with most, with a few words on each.
3. What you most want to stay on top of right now, and how you like replies (short or detailed).

**Done when** they have replied to the intro.

## 4. Write

Ask only what their answers leave open, under Approval, and list everything you will create. Wait for their yes.

Then replace `setup: pending` in `_system/store.md` with `store: notion` or `store: obsidian`. When `store: notion`, build Brain as `_system/notion.md` says. Then write:

- **Today's daily note**, from its template, with their intro in their words under `## Dump`, below a bold `HH:MM` line with the time now. It is the source of everything else setup writes.
- **About me** from their answers, in their words, with the language named under `## How to work with me`.
- **One page** for each person and company they named, from its template: the opening line in their words, `kind` and `stage` only when they track business relationships and said enough to choose, what they said is true today under `## Now`, and one Timeline line for anything dated they said.
- **A to-do** for each thing they said they must do or are waiting for.

When notes live in this folder and it is a Git repository, commit as `setup: <their name>'s brain`.

**Done when** `_system/store.md` no longer carries `setup: pending`, Brain is built if in Notion, and every person and company they named has a page.

## 5. Show them

Reply with:

- Where to open their brain (the Notion link to Brain, or Obsidian).
- Three starter things they can say right away:
  - **"Process my dump"** (or just type/dictate thoughts and say **"Sort this"**)
  - **"What's on today?"**
  - **"Prep me for [name]"**
- A one-line note that they can also say **"Process my meetings"**, **"Do my week"**, **"File this"**, or **"Undo that"**.

Then invite them to try a 2-minute dump right now: what is on their mind today, what they owe, and what they are waiting on. When Granola is connected, mention they can also start a Granola note titled "Dump" and talk.

**Done when** they have where to open their brain, the three starter prompts, and the invite for their first dump.
