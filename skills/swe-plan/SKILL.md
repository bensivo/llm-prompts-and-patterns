---
name: swe-plan
description: Turn a discovery into a concrete implementation plan (files, models, function signatures, tests, order of work) and write plan.md next to them. Changes no code. Second step of the discover -> plan -> implement workflow.
argument-hint: "[slug or path to the change folder]"
disable-model-invocation: true
---

# /swe-plan

Step 2 of 3: discover -> **plan** -> implement.

Your job is to decide *how* the change will be built, in enough detail that `/swe-implement` can execute it without making design decisions. You write a plan; you change no code.

The artifact has two readers: the human reviewing it (the top Summary) and the next AI agent, `/swe-implement`, who only has the files in this folder (the Details). If the plan is vague, the implementation will be too.

## Steps

1. **Find the change folder.**
   - `$ARGUMENTS` may be a slug or a path. Resolve it to `docs/impl/<date>/<slug>/`.
   - If empty, use the most recently modified folder under `docs/impl/*/` that has `discovery.md` but no `plan.md`. State which one you picked.
   - If `discovery.md` is missing, stop and tell the user to run `/swe-discover` first.

2. **Read the inputs.** Read `discovery.md` (both its brief and current-state parts), `docs/impl-guidelines/style-guide.md` and `docs/impl-guidelines/design-patterns.md` fully. If a blocking open question in the discovery is still unanswered, ask the user now before planning around it.

3. **Design.** Make every decision the implementer would otherwise have to make:
   - **Layout:** every file to create or modify, following `docs/impl-guidelines/codebase-organization.md`. Nothing outside this list gets touched.
   - **Models:** full definitions (immutable structs, `Decimal` for money, enums for fixed options).
   - **Logic and services:** for each function, the file, signature, behavior, edge cases, and what it throws. Verb-first names, no abbreviations. Decisions go in pure logic functions, outside access goes behind a service protocol.
   - **Repositories:** for state shared between screens, what each one owns, and its actions. Follow the rules under "Repositories" in `design-patterns.md`.
   - **View models:** the state each screen holds, and what each action does to it.
   - **Screens:** what is shown in each state (loading, empty, loaded, failed), how the user gets there, and the accessibility identifiers.
   - **Errors:** each thing that can go wrong, and the exact words the user sees.
   - **Saved data:** if a format changes, how data from older versions is still read.
   - **Tests:** one unit test per behavior, in Given/When/Then form. Plus a UI test for the main path, and a list of things to check by eye in the simulator.
   - **Order:** small steps, from the inside out (see "Building a feature" in `design-patterns.md`), each leaving the tests passing.
   - **Setup:** packages to add, permissions, `App.xcconfig` or project changes.

   Prefer the simplest design that meets the discovery's acceptance criteria. Don't add features its scope doesn't include; list them under "Out of scope" instead.

4. **Resolve decisions with the user.** If there's a real fork where the discovery doesn't tell you the answer (e.g. how a screen is reached, where data is kept), ask the user with `AskUserQuestion`, with your recommendation first. For small choices, decide, and record it in "Decisions". Anything left unresolved goes in "Open questions" with a default, marked blocking or not.

5. **Write the plan.** Copy the structure of [template.md](template.md) into `docs/impl/<date>/<slug>/plan.md`.
   - Fill every section; write "None" instead of deleting one.
   - Remove the template's HTML comment block.
   - Summary is plain language for a human skimming in 30 seconds. State clearly which new and changed files there are, and anything you need answered.

6. **Hand off.** Tell the user the path, show the Summary bullets, and ask them to review it. Note that editing `plan.md` directly is fine; `/swe-implement` follows the file as it stands. Tell them the next command: `/swe-implement <slug>`. Do not start implementing.

## Rules

- **The deliverable is the file `docs/impl/<date>/<slug>/plan.md`, written to disk with the Write tool.** This holds even if the session is in plan mode: the harness's plan file (under `~/.claude/plans/`) does NOT replace it. Write `plan.md` first (it is the only repo file this skill may create), and only then, if plan mode is active, call ExitPlanMode.
- **Never start implementing, even after the user approves the plan or exits plan mode.** Approval of the plan is not a request to implement. After `plan.md` exists, stop and tell the user to run `/swe-implement <slug>`. Do not create, edit or delete anything in `App/`, `AppCore/`, `UITests/`, or `docs/impl-guidelines/`, and do not set up an implementation task list.
- Before finishing, check that `plan.md` exists at the path above (`ls`). If it doesn't, you are not done.

- The only file you create is `plan.md`. Don't edit code or project settings.
- Plan from the evidence in `discovery.md`. If you need a fact it doesn't have, check it with a read-only command and say so in the plan, rather than guessing.
- If a `plan.md` already exists, ask before overwriting.
