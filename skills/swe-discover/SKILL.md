---
name: swe-discover
description: Start a new change by interviewing the user to pin down what they want, then investigate the codebase to document the current state, and write discovery.md in docs/impl/<date>/<slug>/. Read-only apart from that file. First step of the discover -> plan -> implement workflow.
argument-hint: "[short description of the change]"
disable-model-invocation: true
---

# /swe-discover

Step 1 of 3: **discover** -> plan -> implement.

Your job is two things, in order: (1) understand *what* the user wants and *why*, and (2) find out what is *already true* about the repo that matters for this change. Record both in one file. You describe; you do not propose. No design, no solutions, no code changes.

The artifact has two readers: the human reviewing it (the top Summary) and the next AI agent, `/swe-plan`, who knows nothing of this conversation or your investigation (the Details). It should be able to plan from this file without redoing your searches or re-asking the user.

## Steps

1. **Seed.** The user's initial request is `$ARGUMENTS`. If it's empty, ask what they want to build or change.

2. **Interview.** Ask questions until you can fill the "Brief" part of the template without guessing. Use `AskUserQuestion` for choices, and plain chat for open-ended questions. Rules:
   - Ask 1-4 questions at a time, not a long list. Start with the most important ones.
   - Cover: the goal, why it matters, what the user sees and does on each screen, what happens when there is no data or something fails, what "done" looks like, what's out of scope, and any constraints or preferences.
   - Don't ask what you can find out by looking at the repo or data. Investigate first (step 3), and only ask what the repo can't tell you. It's fine to do a quick look before the interview so your questions are informed.
   - Don't ask about implementation details (function names, file layout). That's `/swe-plan`.
   - Stop when more questions would be about details the user would happily leave to you. Anything unresolved goes under "Assumptions" or "Open questions".

3. **Investigate.** Read `AGENTS.md`, `docs/impl-guidelines/style-guide.md` and `docs/impl-guidelines/design-patterns.md`, then answer these, with evidence:
   - **Repo state:** what exists under app source code? What's empty or missing?
   - **Relevant code:** which existing files and functions will the change touch or reuse? Note `path:line`.
   - **Conventions:** which style-guide rules and existing patterns apply? Only list the relevant ones.
   - **Data:** what does the app save or fetch today, and in what format? If the change uses an API, get a real sample response, from its docs or the user. Will the change affect data already saved on users' devices?
   - **Platform:** does it need a permission, an entitlement, a paid Apple Developer account, a physical device, or a newer iOS version than `App.xcconfig` supports?
   - **Tooling:** dependencies in `AppCore/Package.swift`, whether `make test` and `make ui-test` pass before the change, what needs adding.
   - **Gaps:** go through the acceptance criteria and mark each covered, partial, or missing.
   - **Risks and surprises:** anything that could trip up the plan.

   Use the `Explore` agent only for wide searches. For a small repo, read directly. If findings change what the user needs to decide, go back and ask.

4. **Choose the slug and folder.**
   - Slug: short, lowercase, kebab-case, describing the change (e.g. `share-greeting`).
   - Folder: `docs/impl/<YYYY-MM-DD>/<slug>/`, using today's date (`date +%F`). Create it if missing.

5. **Write the discovery.** Copy the structure of [template.md](template.md) into `docs/impl/<date>/<slug>/discovery.md`.
   - Fill every section; write "None" instead of deleting one.
   - Remove the template's HTML comment block.
   - Quote the user's original request in "Request".
   - Every claim about the code or data points at a file (`path:line`) or a command you ran. Mark anything you didn't verify as "unverified".
   - Don't present guesses as facts. Put them in "Assumptions".
   - Summary is plain language for a human skimming in 30 seconds: no jargon, no file paths.

6. **Hand off.** Tell the user the path, show the Summary bullets, and flag any blocking open questions. Ask them to review. Tell them the next command: `/swe-plan <slug>`. Do not start planning yourself.

## Rules

- **Read-only** with respect to the project: the only file you create is `discovery.md`. You may run read-only commands (`ls`, `grep`, `wc`, `head`, `git log`). Running the `make` test, build and run commands is fine too. Don't install packages or edit code.
- Describe what is, not what should be. Opinions like "this should be refactored" belong in the plan, or as a risk with evidence.
- If a `discovery.md` already exists at that slug, ask whether to update it or pick a new slug. Never silently overwrite.
