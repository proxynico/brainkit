# Notes in Notion

When `_system/store.md` says `store: notion`, every note lives in Notion under one private page named Brain. Read `AGENTS.md` and the playbooks through the table below.

## What each path is

| In the folder | In Notion | Properties besides the title, `Name` |
|---|---|---|
| `me/about.md` | The page About me | |
| `todo.md` | The database To-dos, one row per to-do | `Done` checkbox, `Completed` date, `List` select (Mine, Waiting on, Home), `Due` date, `People` relation, `Companies` relation, `Source` text |
| `people/` | The database People | `Aliases` text, comma-separated, `Company` relation to Companies |
| `companies/` | The database Companies | `Kind` select and `Stage` select, with the values the Pages rule lists, `Aliases` text, `Last touch` date |
| `meetings/` | The database Meetings | `Date`, `People` relation, `Companies` relation, `Recording` text |
| `daily/` | The database Daily, each page titled `YYYY-MM-DD` | `Date` |
| `weeks/` | The database Weeks | |
| `library/` | The database Library | `Type` select (read, research, idea), `Link` URL, `Date` |
| `company/` | The page Company handbook, with one sub-page per subject | |

## How the rules read

- **Shape.** A template's frontmatter keys are the properties above, and `type` is dropped because the database says it. The body keeps the template's headings. Create each meeting as a regular page in Meetings, not with a meeting-note tool.
- **Links.** `[[Name]]` is a mention of that page. A mention shows the page's own name, so it replaces the word they used. A source at the end of a line is a mention of its page, and a to-do's source goes in `Source`.
- **To-dos.** A section of `todo.md` is a value of `List`. Ticking is `Done`. A title reads as its line would in the folder, names included as plain words. Its relations carry the same people and companies, and the company of each person it names, so a company's next step is found by its relation.
- **People of a company.** The `Company` relation on People lists them, so a company page has no `## People` section.
- **Last touch.** Maintain this date under the Pages rule when an approved job files a direct exchange, including one on a person's page. For existing data, verify the stored date against the notes before using it. Propose correcting an outdated date in the next write.
- **Completion dates.** `Completed` holds the date in the To-dos rule. For an older database, propose adding the date property with the next approved write that needs it. Until that property exists, query the checked rows by `Done` alone. A missing completion date needs evidence or their answer.
- **Reading.** Query open To-dos for daily work. For a recap also query checked rows with `Completed` on or before that week's Sunday or empty. Compare these with their recaps as the week playbook says. Find related to-dos and meetings through their own relations, since back-relations include trashed pages. Follow all result pages. If a needed list is incomplete, report the gap and leave the existing recap and tasks intact.

## Building it

Use the `brain:` URL in `_system/store.md` whenever it exists. Before the first create, save a unique temporary page name such as `Brain setup <random suffix>` there. Create a private top-level page with that name, save its URL immediately as `brain:`, then rename it Brain. After a lost response, locate that exact temporary name before retrying. If you cannot establish whether it was created, ask for the page link or confirmation that no page exists. For an older partial setup without a name or link, ask which Brain is theirs.

Inspect that page's children before writing. Reuse each existing page, database, property, relation and view; create only what is missing. Build About me and each active part. Add relations when both databases exist and show both sides (`People`, `To-dos`, `Meetings`).

Adding a part later builds its page or database the same way, with the relations to and from it and its views below.

Then set the views of the databases you built, where the connector supports view edits (change each database's first table view for Open and Check in, and add Pipeline as a second view since Notion cannot turn a default table view into a board):

- To-dos, **Open**: first view, a table of rows not done, grouped by `List`, sorted by `Due`.
- Companies, **Check in**: first view, a table sorted by `Last touch`, oldest first.
- Companies, **Pipeline**: second view, a board by `Stage`, for `Kind` customer.

If the connector cannot create or edit a view's type, filter, grouping or sort, do not stall: note the skipped view in the Report with the one-line setting so they can click it in Notion later.

After checking the online notes, remove unused starter copies of `.obsidian/`, `me/about.md` and `todo.md` from this folder (and `me/` if empty). Keep any files the person changed.

**Done when** About me and the page or database of every part in use exist under Brain, Brain's link is saved in `_system/store.md`, and each view is either verified or named in the Report.

## Undo

Git does not reach Notion. Before a job's first write to Notion, note the time. Its Report names every page it created and every page it changed.

"Undo that" reverses the last job that wrote to Notion:

1. Read each changed page as it was at the noted time, through the connector's version tools.
2. Edit the page back to that: each property the job set, and each line it added, changed or removed. Leave what they changed themselves since.
3. For a dump, keep the daily note and put that job's words back under `## Dump` once, including chat or recorded text first saved by the job. Keep a recording's link and start time with its restored words. Preserve other pending and filed entries.
4. List the other pages the job created and ask them to confirm moving those to Trash.

For a page you cannot read back, name it and tell them to open its version history in Notion.

**Done when** every page the Report named is set back, kept on purpose, in Trash, or named to them.
