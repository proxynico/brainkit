---
name: schedule
description: Puts a skill on a schedule in their AI app, such as the morning briefing at 7:30 and the nightly review at 11, or stops one. Use when they say "schedule my mornings", "run this every Friday", or "stop the nightly review".
---
# Schedule

A scheduled task runs a skill at set times without them asking, under the Scheduled runs rule. A skill is scheduled after they have run it by hand at least once, so it already works their way.

## 1. What and when

"Schedule my mornings" means morning every weekday at 7:30 and nightly every day at 23:00. Otherwise take the skill and the times they name. Ask what is missing under Questions.

**Done when** each task has its skill and times.

## 2. Set it

Each task's prompt is `Read AGENTS.md. This is a scheduled run: run the <skill> skill.`, and it runs in this folder itself, not a copy of it.

When you have a tool that makes scheduled tasks, make each one with it. Otherwise give them the steps for their app:

- **Codex (ChatGPT desktop app).** In the sidebar, Scheduled (or Automations), then New. Pick this project, choose to run in the project folder rather than a worktree, paste the prompt and set the time.
- **Claude.** In Cowork, Scheduled, then New task. Choose this folder, paste the prompt, set the time, and turn on Keep awake.

Tell them a task on this folder runs only while their computer is on and awake with the app open. Claude runs a missed task once when the computer wakes. The result waits in the app's scheduled list.

To stop one, they pause or delete it in the same place: give the steps.

**Done when** each task exists, or they have the steps.

## 3. Check

Run each new task once now, with its run-now button or by following its prompt here, and check its reply against its skill.

**Done when** each task ran once and its reply is right.
