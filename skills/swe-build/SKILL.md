---
name: swe-build
description: Run the full discover -> plan -> implement workflow in one go, without stopping for review between phases. Still interviews the user up front and writes discovery.md, plan.md and implementation.md in docs/impl/<date>/<slug>/. Use when the user wants the whole change built in a single session.
argument-hint: "[short description of the change]"
disable-model-invocation: true
---

# /swe-build

All three steps in one session: **discover -> plan -> implement**.

This skill is a runner. It does not have its own procedure. The three existing skills are the source of truth, so follow them as written and do not restate or paraphrase their steps.

## Steps

1. **Load the procedures.** Read these fully before starting:
   - `.claude/skills/swe-discover/SKILL.md` and `template.md`
   - `.claude/skills/swe-plan/SKILL.md` and `template.md`
   - `.claude/skills/swe-implement/SKILL.md` and `template.md`

2. **Discover.** Follow `/swe-discover` with `$ARGUMENTS` as the seed, from step 1 through step 5 (interview, investigate, choose the slug, write `discovery.md`).

3. **Plan.** Follow `/swe-plan` using the slug you just chose, from step 2 through step 5 (read inputs, design, resolve decisions, write `plan.md`). The folder is already known, so skip its step 1.

4. **Implement.** Follow `/swe-implement` using the same slug, from step 2 through step 7 (read inputs, check readiness, build, handle deviations, verify, write `implementation.md`). Skip its step 1.

5. **Hand off.** Do each skill's hand-off step once, at the end, not between phases. Give the user the three file paths, the Summary bullets from `implementation.md`, and how to run the result. Don't commit or push unless asked.

## What changes from running the skills separately

- **No review stops between phases.** Don't end your turn after `discovery.md` or `plan.md`, and ignore the "ask them to review" and "next command" lines in those skills' hand-off steps.
- **Everything else still applies.** The stop points inside each skill stay in force:
  - The `/swe-discover` interview (the one place you must talk to the user before building).
  - `/swe-plan` forks that the discovery doesn't answer.
  - Unanswered *blocking* open questions.
  - `/swe-implement` deviations that change scope, models or acceptance criteria.
  - Asking before overwriting an existing `discovery.md`, `plan.md` or `implementation.md`.
- **Phase boundaries are real.** Each phase writes its file before the next begins, and the next phase reads that file as its input, as the skills specify. `/swe-plan` must not edit code, and `/swe-implement` must not edit `discovery.md` or `plan.md`, even though they now run in one session.
- **Carry no private context across phases.** Anything the plan or implementation needs must be in the written files, so that re-running `/swe-plan` or `/swe-implement` on its own later still works.

## Rules

- Never skip a phase or fold two together. All three documents must exist when you finish.
- If any phase fails or stops on a question, say which phase you are in and what is unfinished. Don't continue to the next phase on a guess.
- Report failures honestly in `implementation.md` and in your final message, as `/swe-implement` requires.
