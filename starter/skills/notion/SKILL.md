---
name: notion
description: Copies their notes into Notion so they can read them on their phone or share them, as a read-only copy of this folder. Use when they say "send my brain to Notion", "update my Notion", or on its schedule.
---
# Notion

A copy of their notes in Notion, to read on a phone or share. The notes in this folder stay the real ones: each run rewrites the copy from them, so a change made in Notion is lost at the next run.

## 1. Connect

Look for a Notion connector among your tools. When there is none, give the steps as the setup skill's step 1 does, and wait. Tell them the connector lets you read every page their Notion account can see, and that you write only under one page, Brain.

**Done when** Notion is connected.

## 2. Find Brain

Use the `notion:` link in the frontmatter of `me.md` when there is one. Otherwise create a private top-level page named Brain, open it with the line "A copy of my notes. Change them by asking my AI: edits here are replaced at the next copy.", and save its link as `notion:` in `me.md`.

On the first run, ask under Questions whether their journal, `daily/` and `weeks/`, goes too, with the default yes, and write their answer under `## How to work with me` in `me.md`.

**Done when** Brain's link is in `me.md`.

## 3. Copy

Copy `me.md`, `todo.md`, `facts.md`, `decisions.md` and every note in `people/`, `companies/`, `projects/`, `meetings/` and `library/`, and `daily/` and `weeks/` unless they said no. Under Brain, each folder is one page named for it, such as People, holding its notes as sub-pages, and each file is a page of its own. Find a page again by its title under its parent.

- A page takes the note's title and body, without the frontmatter. Each `[[link]]` becomes a mention of that note's page when it exists, and plain words otherwise.
- Create the page of a new note, rewrite a page whose text differs from its note, and move to Trash a page under Brain whose note is gone.

A scheduled run of this skill may write under Brain.

**Done when** every copied note has one page under Brain that matches it, and the Report gives Brain's link.

## Undo

"Undo that" after the first copy moves Brain to Trash and takes its link and journal line out of `me.md`, so the next copy starts clean. A later copy only mirrors this folder, so there is nothing to take back: after "undo that" takes back another job, the next copy brings Notion in line.
