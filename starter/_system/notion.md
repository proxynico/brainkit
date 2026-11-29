# Notes in Notion

The rules in `AGENTS.md` and the playbooks name the folder's paths. For each kind of note that `_system/store.md` puts in Notion, read them through this file. Everything sits under one private page named Brain.

## What each path is

| In the folder | In Notion | Properties besides the title |
|---|---|---|
| `me/about.md` | The page About me | |
| `todo.md` | The database To-dos, one row per to-do | `Done` checkbox, `List` select (Mine, Waiting on, Home), `Due` date, `People` relation, `Companies` relation, `Source` text |
| `people/` | The database People | `Aliases` text, `Company` relation to Companies |
| `orgs/` | The database Companies | `Kind` select, `Stage` select, `Aliases` text, `Last touch` date |
| `meetings/` | The database Meetings | `Date`, `People` relation, `Companies` relation, `Recording` text |
| `daily/` | The database Daily, each page titled `YYYY-MM-DD` | `Date` |
| `weeks/` | The database Weeks | |
| `library/` | The database Library | `Type` select (read, research, idea), `Link` URL, `Date` |
| `company/` | The page Company handbook, with one sub-page per subject | |

## How the rules read

- **Shape.** A template's frontmatter keys are the properties above, and `type` is dropped because the database says it. The body keeps the template's headings.
- **Links.** `[[Name]]` is a mention of that page. A source at the end of a line is a mention of its page, and a to-do's source goes in `Source`.
- **To-dos.** A section of `todo.md` is a value of `List`. Ticking is `Done`. The owner of a Waiting on row and the people and companies a to-do names go in its relations, so its title holds only what is owed.
- **People of a company.** The `Company` relation on People lists them, so a company page has no `## People` section.
- **Last touch.** Each time you add a Timeline line to a company, set `Last touch` to the date of its newest line. The morning playbook reads it.
- **Done to-dos.** The week playbook leaves done rows in place. Its Done section lists the rows ticked during that week, by when they were last edited.
- **Reading.** List a database's rows through the connector's query tool. When the connection cannot list rows, say what you could not read, and answer nothing from a partial list.
- **Other store.** When some notes live in the folder: from Notion, name a folder note by its title in plain text. From a folder note, link a Notion page as `[Name](its URL)`.

## Building it

Setup creates the page Brain, private, at the top of their workspace. Inside it, it creates the page or database of each kind that lives in Notion, with the properties above and each relation shown on both sides. Then it adds three views:

- To-dos, **Open**: rows not done, grouped by `List`, sorted by `Due`.
- Companies, **Pipeline**: a board by `Stage`, for `Kind` customer.
- Companies, **Check in**: a table sorted by `Last touch`, oldest first.

Setup then deletes from the folder the files of the kinds that moved, and writes Brain's link in `_system/store.md`.

**Done when** each kind that lives in Notion has its page or database under Brain, and the three views open.

## Undo

Git does not reach Notion. The Report of a job that wrote to Notion names every page it created and every page it changed. "Undo that" reverses the last job of this chat: it moves the pages the job created to Trash, and sets each changed page back to how it read before the job, from the page's earlier version. For a page you cannot set back, name it and tell them to open its version history in Notion.
