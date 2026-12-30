---
name: wf-map
description: Turn a wireframing brief into user flows and a list of screens, with each screen's purpose, content, actions and states, and write map.md next to it. Describes no layout. Second step of the discover -> map -> ideate -> refine workflow.
argument-hint: "[slug or path to the design folder]"
disable-model-invocation: true
---

# /wf-map

Step 2 of 4: discover -> **map** -> ideate -> refine.

Your job is to decide which screens are needed and how people move between them. You decide what is on each screen, not where it goes.

`map.md` has two readers: the engineer reviewing it (the Summary), and the agents that draw the wireframes (the Details). If a state or action isn't in the map, it won't be drawn.

## Steps

1. **Find the design folder.** `$ARGUMENTS` is a slug or a path; resolve it to `docs/design/<date>/<slug>/`. If it's empty, use the most recently changed folder that has `brief.md` but no `map.md`, and say which one you picked. If there's no `brief.md`, stop and suggest `/wf-discover`.

2. **Read `brief.md`**, and open the UI and data files it cites.
   - If its "Path" section skips `map`, say so and ask whether they want a map anyway.
   - If a blocking open question is unanswered, ask it now.

3. **Write one flow per user goal** (G1, G2, ...). Start where the person really starts, such as an email or the app's menu, and end when the goal is met. Include the points where they decide something, and the places where it can go wrong.

4. **Derive the screens from the flows.** Mark each as **new**, **changed** or **existing**.
   - Every screen must appear in a flow. Don't add screens because apps usually have them.
   - Prefer changing an existing screen to adding a new one.
   - Give each a short kebab-case file name, such as `reservations.html`. `refine` uses these names.

5. **Define each new or changed screen:**
   - **Purpose:** what the person gets done here, in one sentence.
   - **Content, in priority order:** most important first, using real fields from the brief.
   - **Actions, and where each leads:** a screen, a state of a screen, or somewhere outside the map. Mark the main action.
   - **States:** go through empty, loading, error, and very large or long data, plus any the flows need, such as validation errors, success and confirmation. Leave out those that can't happen. Write each as `file.html#state-name`, for example `reservations.html#state-empty`.

   For existing screens, only list what links to or from them.

6. **Pick 1-3 key screens** for `ideate`: those where the layout is most uncertain and matters most to the goals. Say why. Routine screens can follow whatever direction is chosen.

7. **Check the map:**
   - Every goal has a flow that reaches it.
   - Every step in a flow is a screen or state in the list.
   - Every action leads to something that exists in the list, or is marked as outside it.
   - No screen is unreachable.

8. **Write `map.md`** using the structure of [template.md](template.md). Fill in every section, write "None" instead of deleting one, and remove the comment block. If `map.md` already exists, ask before replacing it.

9. **Hand off.** Give the path and the Summary bullets. Ask: **can each user goal be completed? Are any screens missing or unnecessary?** Say they can edit the file directly. Name the next command: `/wf-ideate <slug>`, or `/wf-refine <slug>` if the brief skips `ideate`. Then stop.

## If the brief is wrong

If mapping shows that the problem, users or scope were misunderstood, say what you found and propose the change. Once the engineer agrees, update `brief.md` first, then continue.

## Does not

- Describe layout or visual arrangement. "Shows the due date" belongs here; "due date in the top right" and "in a sidebar" don't.
- Create any HTML.
- Start the next step.
