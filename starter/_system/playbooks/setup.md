# Setup

Turns the empty starter into this person's brain, in one sitting of about 15 minutes.

## 1. Choose where the notes live

Ask one question, and take the first as the default:

1. **Obsidian.** Notes are files in this folder, on this computer.
2. **Notion.** Notes are pages online, readable on a phone, with tables and boards for companies and to-dos.
3. **Both.** To-dos, people and companies in Notion, everything else in Obsidian.

**Done when** they have chosen.

## 2. Check the tools

- **Notion**, when they chose 2 or 3. Look for a Notion connector among your tools. When there is none, give them the steps for both apps and wait until it is connected. In Claude: Settings, Connectors, search Notion, Connect. In ChatGPT: Settings, search Notion, connect.
- **Recordings.** Look for a Granola connector and read the title of their latest note with it. When there is none, give them the same steps with Granola in place of Notion. Setup carries on without it.
- **Undo**, when they chose 1 or 3. On a Mac run `xcode-select -p`; on any other computer run `git --version`. When Git is there and the folder is not yet a repository, run `git init`, set `user.name` to `Brain` and `user.email` to `brain@localhost` for this folder when `git config user.name` prints nothing, and commit every file as `start`. When Git is missing, tell them how to add it and carry on. On a Mac, they open Terminal, run `xcode-select --install` and click Install. On Windows, they install Git for Windows from git-scm.com.

**Done when** Notion is connected if they chose it, and you can tell them which of recordings and undo work today.

## 3. Interview

Send one numbered message. They answer in any order, typed or dictated, and may skip any question:

1. Your name, and the language you want your notes in.
2. What you do: your company and your role, or what fills your days.
3. The five to ten people and companies you deal with most, each with one line on who they are to you.
4. What you want from this year, at work and at home.
5. The question you most want answered each morning, such as "who am I forgetting to follow up with?"
6. How you like to be worked with: short or detailed, blunt or gentle.

**Done when** each question has an answer or was skipped.

## 4. Write

Ask only what their answers leave open, under Approval. Then replace the `setup: pending` line of `_system/store.md` with one line per kind of note, saying whether it lives in this folder or in Notion. When any kind lives in Notion, build it as `_system/notion.md` says. Then write:

- **Today's daily note**, from its template, with their answers in their words under `## Dump`, below a bold `HH:MM` line with the time now. It is the source of everything else setup writes.
- **About me** from answers 1, 2, 4, 5 and 6, in their words, with the language named under `## How to work with me`.
- **One page** for each person and company in answer 3, from its template: the opening line in their words, `kind` as their words show, `stage` only when they said enough to choose, what they said is true today under `## Now`, and one Timeline line for anything dated they said.
- **A to-do** for each thing they said they must do or are waiting for.

When the folder is a Git repository, commit as `setup: <their name>'s brain`.

**Done when** `_system/store.md` no longer carries `setup: pending` and every person and company they named has a page.

## 5. Show them

Reply with what now exists and where to open it, what they can say (the first and third columns of the Jobs table in `AGENTS.md`, without the setup row), and the habit that keeps the brain alive: one dump a day, "process my dump" and "process my meetings" at the end of the day, and "do my week" on Friday.

Then ask for their first dump now: five minutes on what happened, what they owe and what worries them. When recordings work, they start a new note in Granola, title it "Dump" and talk. Until then, they type or dictate it into this chat.

**Done when** they have the list of things to say and know how to give a dump.
