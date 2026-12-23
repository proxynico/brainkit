# brainkit

brainkit is the starter brain Nico gives friends, family and employees: one person, one computer, one ChatGPT (Codex) or Claude plan. `starter/` is the folder they download, and `guide/Brain-Kit-Guide.html` is the page that tells them how to set it up. This file is for agents that change the kit. `starter/AGENTS.md` is for the agent of the person who uses it, and neither file's rules apply to the other.

## Read when

- **Changing what the person's agent does:** read `starter/AGENTS.md` and the skill you change in `starter/skills/`, and Load writing-for-agents.
- **Changing the guide page:** Load design-html.
- **Asked how the full setup differs:** the kit is the small version of [outerloop](https://github.com/proxynico/outerloop), which adds an always-on machine that runs the scheduled work, captured email and chats, and a search index.

## Working rules

- The kit stays small: one rules file, one skill per job, plain files, no code, no always-on machine, no account beyond the AI plan, Granola, Obsidian, and the email and calendar the person already uses. A new skill or rule needs a failure seen in a trial run or Nico's decision.
- The reader's agent has only `starter/`. Nothing in it names Nico, a company, a machine, a path or a tool of his. Examples use the made-up Oakridge Foods, Northwind Lines and Sarah Miller.
- Each meaning has one home in `starter/`: shared rules in its `AGENTS.md`, a job's steps in its skill, a note's shape in its template.
- A change to what a person says or sees, such as a skill's phrase, a folder or a setup step, updates the guide page in the same pull request.

## Validate

- **Trial run.** Copy `starter/` to a new folder under `/tmp`. Start a fresh agent that reads only that folder's `AGENTS.md`, with no connectors, and for a change to the notion skill a second one with a Notion connector held to one throwaway page, deleted afterwards. Script a made-up person through each skill you changed and "undo that". Fix what it had to guess. A changed skill is proven by this run, since nothing else can check it.
- **Guide page.** Run design-html's phone check on the page and read each screen.
- `git diff --check` before committing.

## Not tested

As of 30 November 2026: Windows, the ChatGPT app, Notion's free plan, Both mode, a live Granola connection, Obsidian since the Notion change, the last Notion undo fixes.

## Environment

No runtime, package manager, environment variable or deployment. CI's `ci` job runs the secret scan.

## Publish

Branch from `main` and open a pull request. `ci` must pass, and merges are squash only, by sudxhome's [approvals.md](https://github.com/sudx-io/sudxhome/blob/main/approvals.md). After a merge that changes `starter/` or the guide, publish both from `main` with the files skill, under the same file names so the links people already have keep working:

```sh
work=$(mktemp -d /tmp/brainkit.XXXXXX)
cp -R starter "$work/brainkit"
mkdir -p "$work/brainkit/daily" # Obsidian needs its destination before the first daily note
(cd "$work" && zip -qr brainkit.zip brainkit -x '*.DS_Store')
~/bin/sudx-up "$work/brainkit.zip"
~/bin/sudx-up guide/Brain-Kit-Guide.html
rm -rf "$work"
```

The guide's download button links the zip's URL. When an upload prints a different URL, update the button and upload the guide again.
