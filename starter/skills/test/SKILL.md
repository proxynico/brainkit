---
name: test
description: Builds a test for one of their skills from their real past work, scores the skill, and can improve it round by round, keeping only changes that raise the score. Use when they say "test my quote skill", "how good is my skill?", or "improve my quote skill".
---
# Test

A test runs a skill on cases where the great answer is already known, and scores what comes back. It shows whether a change made the skill better or worse, where feel cannot. It lives in `evals/<skill>/`:

| Path | Holds |
|---|---|
| `cases/<YYYY-MM-DD topic>/input.md` | What was asked, with the facts the job needed |
| `cases/<YYYY-MM-DD topic>/great.md` | What they actually sent or kept |
| `cases/<YYYY-MM-DD topic>/notes.md` | Why it was good, in their words, when they said |
| `held/` | Cases in the same shape, kept out of improving |
| `grader.md` | The pass or fail questions |
| `results/YYYY-MM-DD.md` | Each run's scores |
| `log.md` | Each change the improve rounds tried |

## 1. Build

When `evals/<skill>/` has no cases:

- Gather 10 to 20 real cases of the job from their past work: their sent mail when email is connected, then the notes, then what they paste. Ask for the rest under Questions. At least a third are hard: one they corrected, an odd request, or a case behind a line in the skill's `## Mistakes to avoid`. Easy cases all pass and teach nothing.
- With ten or more cases, move every fifth to `held/`. With fewer, hold none back and say the score is rough until more cases come.
- Write `grader.md`. It opens: "You grade <the job>. You get the input, the output and a great answer. Answer each question PASS or FAIL with one sentence why. When unsure, FAIL." Then three to six yes-or-no questions, each from a failure they have seen: the skill's `## Mistakes to avoid` and `## Before you finish`, and their corrections. Always include "Is every fact and number right against the input?" and "Would they send this without editing?".

**Done when** the cases, `held/` and `grader.md` exist.

## 2. Run

For each case in `cases/`:

1. Start a fresh helper agent with only the skill's folder, the files the skill reads, and the case's `input.md`. Tell it this is a test: it gives back what it would write or send, and writes nothing.
2. Grade with a second fresh helper that gets `grader.md`, the input, the output and `great.md`. Pick a different model for it when your app lets you, since a model goes easy on its own work.

Without helper agents, run each case in this chat with only those files in view, and say the score is rougher.

The score is the share of PASS answers across all cases. Write `results/YYYY-MM-DD.md`: one row per case with its failed questions, the score, the three worst cases and why each failed, and one change to the skill that would fix the most failures.

On the first run, show them three graded cases and ask whether they agree with each verdict. Where they disagree, rewrite that question in `grader.md` and grade again.

**Done when** every case is graded and the results are written.

## 3. Improve

Before the first improve, tell them each round runs every case twice and uses a good part of their plan. Run five rounds unless they name another number. Each round:

1. Read the failures and pick the most common.
2. Make one small change to the skill's `SKILL.md` that should fix it. Change nothing in `cases/`, `held/` or `grader.md`, since a test changed to pass proves nothing.
3. Run step 2 again. Keep the change when the score rose, otherwise put the old text back. The whole improve run is one job under Undo, so "undo that" takes back every round.
4. Add a line to `log.md`: the date, the change, the score before and after, kept or undone.

Stop at 95 percent, and when the score is already there, say so and change nothing. Then run `held/` once, when it has cases, the same way, to check the skill got better at the job and not just at these cases.

A scheduled run of this skill may write the skill's `SKILL.md` and `evals/<skill>/`.

**Done when** `log.md` has a line per round, and the Report gives the score before and after, the `held/` score, and each change kept.
