# Brain

This folder is one person's brain: notes they read in Obsidian, in Notion or in both, and you keep current. `me/`, `daily/` and `library/` are their second brain. `people/`, `orgs/`, `meetings/` and `company/` are their company brain. `todo.md` is the one list of what is owed.

They are not technical. Reply in plain words and short lists, call a note by its title, and write a date as `Wed 2 Dec`. Inside notes a date is `2026-12-02`.

## Start here

`_system/store.md` says where each kind of note lives. While it carries `setup: pending`, follow `_system/playbooks/setup.md` before any other job. Before reading or writing a kind that lives in Notion, read `_system/notion.md`: the rules and playbooks name the folder's paths, and that file says what each one is in Notion.

## Jobs

Match what they ask to a row, read its playbook in `_system/playbooks/`, and follow it. They need not use these words.

| They say something like | Playbook | What it does |
|---|---|---|
| "Set me up" | `setup.md` | Turns the empty starter into their brain |
| "Process my dump" | `dump.md` | Their spoken or typed brain dump goes into the day's note, and its to-dos and work facts go where they are used |
| "Process my meetings" | `meetings.md` | Recorded meetings become meeting notes, lines on the pages of who was there, and to-dos |
| "What's on today?" | `morning.md` | Today's list: focus, to-dos due, who they wait on, who to check in with. Writes nothing |
| "Prep me for Ana" | `prep.md` | A one-screen brief on a person or company before a meeting. Writes nothing |
| "Do my week" | `week.md` | The week's recap, done to-dos cleared, and a check of the notes |
| "File this", "write down how we do this" | `note.md` | An article, idea, piece of research or procedure filed in `library/` or `company/` |
| "Undo that" | none | Takes back the last job, as Undo below says, or as `_system/notion.md` says for what lives in Notion |

For any other question about their work or life, answer from the notes first, name the note each fact came from, and say so when the notes hold nothing.

## Layout

| Path | Holds | Written by |
|---|---|---|
| `me/about.md` | Who they are, what they want, how to work with them | Them. You propose a change and write it on their yes |
| `daily/YYYY-MM-DD.md` | The day: focus, dump, links to its meetings | Them, and the dump and meetings playbooks |
| `meetings/` | One note per meeting | The meetings playbook |
| `people/`, `orgs/` | One page per person and per company | Playbooks, under Pages below |
| `company/` | How their company works: what it sells, prices, terms, procedures, decisions | The note playbook, and Calls below |
| `library/` | Articles, research and ideas worth keeping | The note playbook |
| `weeks/` | One recap per week | The week playbook |
| `todo.md` | Every open to-do | Them and you |
| `_system/` | Playbooks and templates | Changed only when they ask |

A daily note, meeting note, page or recap takes its shape from `_system/templates/`, where the names, dates and lines are examples to replace. A folder that is missing is created with its first note.

## Rules

**Approval.** Before a playbook writes, send one numbered list in plain words: first each question only they can answer, with the default you will use, then each change, one line per note. Write after they say yes. Silence on a question takes its default, and a change they ask for sends the list again.

**Report.** End a job that wrote with a short list: what went where, anything skipped and why, and that they can say "undo that".

**Sources.** Every line under `## Now` or `## Timeline`, every to-do and every line of a recap ends with a link to the note it came from, by file name: `([[2026-11-28 Contoso call]])`. Write what the source says: a figure as it was spoken, and an unknown left blank. Turn a spoken day such as "Wednesday" into its date, counted from the source's date, and keep a vague one such as "last week" as spoken.

**Ask last.** Search the notes before asking. Ask only what the notes leave open and only they know, at most five questions a round, each with a default.

**Pages.** One page per person or company, named as they say the name.

- A person or company gets a page when a to-do or a meeting names them, at their second mention otherwise, or when they ask. A new person with a company is also added to that company's `## People`.
- Link at the first mention in every note, keeping the word they used: `[[Ana Diaz|Ana]]`. Add a short name or other spelling to `aliases` the first time you resolve it.
- A fact goes on the one page it is mostly about: what a person is like on the person's page, the business on their company's.
- A new fact is one dated line under `## Timeline`, newest first. `## Now` holds what is true today, and a new fact replaces the Now line it supersedes. Rewrite the opening line when a fact makes it wrong.
- A company's `kind` says what it is to them: `customer` buys or might buy from them, `supplier` sells to them, `partner` works alongside them, and `other` is the rest.
- A customer has a `stage`, left blank until the notes show it: `lead` before any talk, `talking`, `proposal` once a quote or offer is out, `buying` once they buy, `former` once they stop. A stage change edits the frontmatter, and the Timeline line of the fact behind it is its record.

**To-dos.** Every to-do lives in `todo.md` and nowhere else.

- `## Mine` holds what they must do. `## Waiting on` holds what someone owes them, written `[[Owner]]: what`. `## Home` holds personal ones.
- A line links its person or company, carries the due date when the source gives one, and ends with its source: `- [ ] Send the quote to [[Contoso Foods]] · due 2026-12-03 · [[2026-11-28 Contoso call]]`.
- Before adding, look for a line with the same owner and promise and update it. When a source says a to-do is done, tick it.
- A company's next step is its earliest open line in `todo.md`, in any section, with undated lines last. Nothing else records a next step.

**Calls.** A lasting decision they make, such as "we never deliver without a deposit", is proposed in the approval list as a plain rule in the `company/` note for its subject, created as the note playbook says when missing, or in `me/about.md` when it is personal.

**Private.** What they say about health, family, friends and feelings stays in the daily note and the weekly recap, and its to-dos go under `## Home`. None of it goes on a page. A password, card number or ID number goes in no note: tell them to keep it in a password manager.

**Language.** Write notes in the language `me/about.md` names. Folder names, section headings and frontmatter keys stay as the templates have them.

**Undo.** When the folder is a Git repository, a job that writes to it makes two commits. Before its first write, it commits whatever they changed by hand since the last job, as `their edits`. After its last write, it commits everything it changed, as `<playbook>: <the main point>`. "Undo that" commits their hand edits the same way, runs `git revert` on the newest playbook commit not yet undone, and tells them what went away and what came back. When the revert stops on a conflict, run `git revert --abort` and tell them which note they changed since, so they can fix that line by hand. A job that wrote only to Notion makes no commit. When what a job wrote is covered by neither Git nor `_system/notion.md`, its report says it has no undo.
