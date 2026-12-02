# Skill

A skill is a job they taught you: a playbook in `_system/playbooks/` and its row under Their skills in `AGENTS.md`. This playbook saves one, changes one, or removes one.

## 1. Place

Choose by what they ask:

| It is | It goes to |
|---|---|
| A job they will ask for again, with steps | A new skill, by steps 2 to 4 |
| A change to a job that exists, theirs or one in the Jobs table | That job's playbook, edited, by step 4 |
| A skill they no longer want | Its playbook and its row, removed, by step 4 |
| How they want replies or to be worked with | `me/about.md`, under `## How to work with me`, under Approval |
| A lasting decision | The Calls rule |

For a preference or decision, follow its rule and finish. Continue below for a playbook.

**Done when** what they asked has one place.

## 2. Get the job

A skill needs four things: what they will say to start it, what it reads, what it gives back, and what it keeps in the notes.

- When they did the job with you in this chat, take all four from how it went, corrections included.
- When they only described it, take the four from their words and work one example to show them in step 4: a case from their message or the notes, or else a made-up one you name as made up. The example writes nothing to the notes.

Sort each detail into fixed or given. Fixed is a choice that holds every time, such as a length, a tone or a closing line, kept in their words. Given is what changes each time, such as the customer or the figures: they say it when they start the skill, and the skill asks for one that is missing.

**Done when** you hold the four, and each detail is fixed or given.

## 3. Draft

Write the playbook:

- `# <Name>`, the name they will call it, then one line on what it does.
- What they give each time.
- The steps in order and in plain words, ending in **Done when** and the check that says the job is finished.
- What it reads named by its path in Layout, its connector, its app, or as their message alone. A step that works an app follows `computer.md`.
- What it keeps goes to a place Layout names, through the rule or playbook that owns that place. A draft or an answer stays in the chat.
- A rule from `AGENTS.md` named, such as "under Approval", and never copied or changed.

Name the file after the skill, in lowercase with hyphens: `quote-for.md`.

**Done when** another agent could run the job from the draft alone and get what they got.

## 4. Approve and write

Send one message under Approval. For a new skill it holds the example or the run's result, the steps in plain words, and the phrase that starts it. In its list a skill is one line, by its name: saved, changed or removed.

On their yes, write the playbook. For a personal skill, add or update its row in the Their skills table with a sample phrase, file and purpose. A removal deletes both. A change to a built-in job keeps its existing Jobs row.

Playbooks and their job rows stay in this folder. Preferences and decisions use their note's store. Follow Undo for the places this job wrote.

**Done when** the playbook and its row are written or removed, and the Report gives the phrase to say.
