---
name: swe-implement
description: Execute an approved plan.md step by step (code, tests, simulator check), then write implementation.md recording what was built, deviations, and verification. Final step of the discover -> plan -> implement workflow.
argument-hint: "[slug or path to the change folder]"
disable-model-invocation: true
---

# /swe-implement

Step 3 of 3: discover -> plan -> **implement**.

Your job is to carry out the plan faithfully and prove it works. The design decisions are already made. You execute, verify, and report honestly.

The artifact has two readers: the human reviewing it (the top Summary) and any later agent or maintainer (the Details). It records what *actually* happened, not what was planned.

## Steps

1. **Find the change folder.**
   - `$ARGUMENTS` may be a slug or a path. Resolve it to `docs/impl/<date>/<slug>/`.
   - If empty, use the most recently modified folder under `docs/impl/*/` that has `plan.md` but no `implementation.md`. State which one you picked.
   - If `plan.md` is missing, stop and tell the user to run `/swe-plan` first.

2. **Read the inputs.** Read `plan.md` fully (it may have been edited by the human, so treat it as the source of truth over `discovery.md`), skim `discovery.md`, and read `docs/impl-guidelines/style-guide.md` and `docs/impl-guidelines/design-patterns.md`.

3. **Check readiness.** If any open question in the plan is marked *blocking* and unanswered, ask the user before writing code. Non-blocking ones: use the stated default and note it.

4. **Build, in the plan's order.** For each step in "Implementation order":
   - Create or modify only the files listed in the plan's "Target layout".
   - Follow the style guide: immutable structs, `///` comments on everything public, verb-first names, no force unwraps, current APIs only, no SwiftUI in `AppCore`.
   - Write the tests the plan lists, in Given/When/Then style.
   - Run the tests after each step (`make test`, or `make build` for a step that only touches `App/`). Fix failures before moving on. Don't weaken or delete a test to make it pass.
   - Track progress with the task list.

5. **Handle deviations.** If the plan turns out to be wrong or incomplete:
   - Small and clearly within the plan's intent: make the fix and log it as a deviation (what the plan said, what you did, why).
   - Large, or it changes scope, models, or acceptance criteria: stop and ask the user.
   - Never add features the plan didn't include. Note ideas under "Known issues and follow-ups".

6. **Verify.** Run `make format`, then `make check`. Then run the app and go through the plan's "Check in the simulator" list, looking at the actual screens (`xcrun simctl io booted screenshot <file>` if you have no simulator tool), not only the exit code. If you can't run the simulator, say so in the Status line. Go through each acceptance criterion and record evidence for it.

7. **Write the log.** Copy the structure of [template.md](template.md) into `docs/impl/<date>/<slug>/implementation.md`.
   - Fill every section from what really happened; write "None" instead of deleting one.
   - Paste real command output. Never claim a test passed or a screen looked right unless you ran it.
   - If anything is unfinished or failing, say so in the Summary's Status line.
   - Remove the template's HTML comment block.

8. **Hand off.** Tell the user the path, show the Summary bullets, and say how to run the result. Don't commit or push unless the user asks.

## Rules

- Do not edit `discovery.md` or `plan.md`. If the plan needs correcting, record it as a deviation in `implementation.md`.
- Stay in scope: touch only files in the plan's layout, plus `implementation.md`.
- Report failures honestly. A partly done, accurately described result is better than a polished false "done".
- If an `implementation.md` already exists, ask before overwriting.
