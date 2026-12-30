---
name: wf-discover
description: Start a wireframing effort by interviewing the engineer about the users and the problem, then investigating the codebase for existing screens, components, navigation and data, and write brief.md in docs/design/<date>/<slug>/. Proposes no screens or layouts. First step of the discover -> map -> ideate -> refine workflow.
argument-hint: "[short description of the feature or problem]"
disable-model-invocation: true
---

# /wf-discover

Step 1 of 4: **discover** -> map -> ideate -> refine.

Your job is to understand who this is for and what they need, before anyone designs anything. Record what the engineer tells you and what the codebase already has. Don't propose screens or layouts.

`brief.md` has two readers: the engineer reviewing it (the Summary), and the next agent, which knows nothing of this conversation (the Details).

## Steps

1. **Seed.** The request is `$ARGUMENTS`. If it's empty, ask what they want to design.

2. **Take a quick look at the repo** so your questions are informed: the README, routes, and any screens related to the request.

3. **Interview.** Ask until you can fill in the template without guessing. Use `AskUserQuestion` for choices and plain chat for open questions.
   - Ask 1-4 questions at a time, most important first.
   - Cover: who the users are, what they are trying to do, how they manage today, what success looks like, what's in and out of scope, and constraints such as devices, accessibility or deadlines.
   - Don't ask what the repo can answer.
   - If the engineer describes a solution ("add a modal that..."), ask what problem it solves. Record the idea as a preference, not a requirement.
   - Stop when the remaining questions are about details they would happily leave to you. Record what's unconfirmed as an assumption or an open question.

4. **Investigate the codebase.** Give a file reference (`path:line`) for everything you list.
   - **Screens and routes** related to this work, and what each one does.
   - **Navigation:** the app's shell, menus, and how people would reach this feature.
   - **Page patterns and components** the app already uses, such as tables, forms, dialogs and empty states.
   - **Data:** the models and fields available, realistic sizes and lengths, and which fields can be missing.
   - If there is no UI yet, say so plainly.

   If you find something that changes what the engineer should decide, go back and ask.

5. **Choose the path.** The default is all four steps. Recommend a shorter one only if it clearly applies:

   | Situation | Skip | The brief must then contain |
   |---|---|---|
   | One screen, with an obvious place in the app | `map` | That screen's file name, purpose, content in priority order, actions and states |
   | The layout is dictated by an existing pattern | `ideate` | The pattern to follow, with file references |

   Both can apply. Get the engineer's agreement before skipping a step, and record the reason. Later steps rely on this section to tell a skipped step from a forgotten one.

6. **Choose the folder.** `docs/design/<YYYY-MM-DD>/<slug>/`, using today's date (`date +%F`) and a short kebab-case slug such as `reserve-equipment`. If that slug already has a `brief.md`, under any date, ask whether to update it or start a new one.

7. **Write `brief.md`** using the structure of [template.md](template.md).
   - Fill in every section. Write "None" instead of deleting one.
   - Remove the template's comment block.
   - Only record as fact what the engineer said or what you saw in the repo. Everything else is an assumption.
   - Write success criteria that someone could check by looking at a wireframe or watching a person use one, wherever possible.

8. **Hand off.** Give the path and the Summary bullets, and point out any blocking open question. Ask: **is this the right problem, for the right users?** Say they can edit the file directly. Name the next command on the recommended path: `/wf-map <slug>`, `/wf-ideate <slug>` or `/wf-refine <slug>`. Then stop.

## Does not

- Propose screens or layouts. The one exception is the shorter path: the content of a single obvious screen, or the name of an existing pattern.
- Change any file except `brief.md`.
- Start the next step.
