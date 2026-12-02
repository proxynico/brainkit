# Skill

A skill is a job they taught you: a playbook in `_system/playbooks/` and its row under Their skills in `AGENTS.md`. This playbook saves one, changes one, or removes one.

## 1. Place

Choose by what they ask:

| It is | It goes to |
|---|---|
| A job they will ask for again, with steps | A new skill |
| A change to a job that exists, theirs or one in the Jobs table | That job's playbook, edited |
| How they want replies or to be worked with | `me/about.md`, under `## How to work with me` |
| A lasting decision | The Calls rule |
| A skill they no longer want | Its playbook and its row, removed |

**Done when** what they asked has one place.

## 2. Get the job

A skill needs four things: what they will say to start it, what it reads, what it gives back, and what it keeps in the notes.

- When they did the job with you in this chat, take all four from how it went, corrections included.
- When they only described it, run it once on a real case of theirs before saving, and take the four from that run. The run writes nothing to the notes.
- Ask what is still open under Ask last.

**Done when** you hold the four, each from the chat or their answer.

## 3. Draft

Write the playbook the way the others in `_system/playbooks/` are written:

- `# <Name>`, the name they will call it, then one line on what it does.
- Numbered steps in plain words, each ending in **Done when** and the check that says it is finished.
- Their own words for each choice they made in the run: a length, an order, a tone, a figure.
- What it reads named by its path in Layout, its connector, or its app. A step that works an app follows `computer.md`.
- What it keeps goes to a place Layout names, through the rule or playbook that owns that place. A draft or an answer stays in the chat.
- A rule from `AGENTS.md` named, such as "under Approval", and never copied or changed.

Name the file after the skill, in lowercase with hyphens: `quote-for.md`.

**Done when** another agent could run the job from the draft alone and get what they got.

## 4. Approve and write

Send the steps in plain words and the phrase that starts it, then the list under Approval. On their yes, write the playbook and add its row under Their skills: the phrases they would say, the file, and what it does.

This job writes only in this folder, so "undo that" takes it back as Undo says for this folder, wherever the notes live.

**Done when** the playbook and its row are written, or removed, and the Report gives the phrase to say.
