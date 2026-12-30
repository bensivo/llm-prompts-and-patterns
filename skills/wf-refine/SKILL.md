---
name: wf-refine
description: Ask the engineer to pick a direction from the ideas, build every new or changed screen as linked, clickable grey-box wireframes, then improve them in rounds of feedback and critique, logging each round in feedback.md. Run it again for each round. Final step of the discover -> map -> ideate -> refine workflow.
argument-hint: "[slug or path to the design folder] [feedback]"
disable-model-invocation: true
---

# /wf-refine

Step 4 of 4: discover -> map -> ideate -> **refine** (repeat as needed).

Your job is to turn the engineer's chosen direction into a complete set of wireframes, then improve it through feedback. The engineer makes the design decisions. You draw, critique and keep the record.

## Start here

1. **Find the design folder.** The first word of `$ARGUMENTS` is a slug or a path if it matches a folder in `docs/design/<date>/`; anything after it is feedback. If no folder is named, use the most recently changed one that is ready for this step, say which one you picked, and treat all of `$ARGUMENTS` as feedback.

2. **Read everything in it:** `brief.md`, `map.md`, `ideation.md` and `feedback.md`, where they exist.
   - No `brief.md`: stop and suggest `/wf-discover`.
   - No `map.md` or `ideation.md`: check "Path" in the brief. If the step was skipped on purpose, use what the brief gives instead: the screen description, or the pattern to follow. If not, stop and suggest the missing step.

3. **Choose the kind of run.** No `feedback.md` means a first run. If it exists, this is a later run. If it exists but some screens in the map were never built, finish the first run from step 3.

## First run

1. **Ask the engineer to pick.** Point them to `ideas/index.html`, and ask which option they want, or which parts to combine. You may repeat the recommendation from `ideation.md`, but never pick for them, and don't build until they answer. If the brief skips `ideate`, the pattern it names is the direction, so don't ask.

2. **Record the direction** in `feedback.md`, using the structure of [template.md](template.md): what was chosen, what was borrowed, and the engineer's reasons. If they gave none, ask once. Remove the template's comment block.

3. **Build the screens** in `wireframes/`, following "Drawing rules" below. If the design folder has no `wireframe.css`, copy `.claude/wireframe-kit/wireframe.css` into it; if it has one, leave it alone.
   - Build one page for every screen marked new or changed in the map, using the file name given there.
   - Start from the chosen option's markup for key screens. For the rest, read `.claude/wireframe-kit/layouts/README.md` and open only what fits, or use `.claude/wireframe-kit/components.html`. An existing pattern in the app wins over the kit.
   - Include every state the map lists, as `<div class="state" id="state-...">` in the page's `.states` section. The id matches the map.
   - Use the same navigation, names and example data on every screen, so a flow tells one consistent story.

4. **Link the flows.** Each action in the map goes to the screen or state listed for it. Inside a state, link onward too, so nobody gets stuck. Things outside the map keep `href="#"`.

5. **Build `wireframes/index.html`** from `.claude/wireframe-kit/gallery.html`. Its comment says what to change. Include every screen, links to each of its states, and a link to where each flow starts.

6. **Check** (see below), then **hand off** (see below).

## Later runs

1. **Collect feedback.** Use what came with the command, or ask. If it's vague ("feels cluttered"), ask pointed questions about one screen at a time, such as "Can a first-time user tell what to do here?", "What did you look for and not find?" or "Which part would you remove first?"

2. **Critique the wireframes yourself**, against the brief and the map. Look at the pages, not only the markup.
   - Can each goal be reached, and is the next action obvious on every screen?
   - Does the most important content in the map come first?
   - Do the states tell people what happened and what to do next?
   - Are names and navigation the same everywhere? Does it hold up with long or large data, and on a narrow screen?

   Present your findings **separately** from the engineer's feedback, most important first, with a recommended change for each. Ask which to apply. If you find nothing worth changing, say so.

3. **Revise the wireframes in place.** Apply the engineer's feedback and the findings they accepted, and nothing else. If a request conflicts with the brief or map, say so before applying it. If a name, link or shared part changes, change it on every screen and in the gallery.

4. **Log the round** in `feedback.md`: each item, its source (engineer or agent), whether it was applied or declined, and why. Add a new section; don't rewrite earlier rounds.

5. **Check**, then **hand off**.

## Check

- Every link and `#anchor` resolves, and every class exists in `wireframe.css`.
- Follow each flow in the map, link by link, from start to finish.
- Every state in the map has a matching id in the wireframes, and says or offers what the map lists for it.
- Every item under "Content" in the map is on its screen, with the most important first, on a phone as well.
- If you have a browser tool, open each page at desktop width and at about 375px wide, and fix anything that overlaps or runs off the side. If a page opens without styles, the viewer is loading that file alone: serve the design folder on localhost while you check, then stop the server. If you can't view the pages, say so.

Then update "Done check" in `feedback.md`. The design is done when:
- every flow can be clicked through from start to finish
- every listed screen and state has a wireframe
- the brief's success criteria are met, as far as a wireframe can show
- the engineer has no further feedback they want applied. Only they can say this.

## Hand off

Give the path to `wireframes/index.html`, what was built or changed, and which "Done" conditions remain. Ask them to **click through each flow, then either give more feedback with `/wf-refine <slug> <feedback>` or call it done**. If they call it done, record that in "Done check". Then stop.

## Drawing rules

- Link `../wireframe.css` and use its classes. Small inline styles for spacing or widths are fine. No new colors, fonts, shadows or icons.
- Plain HTML with no JavaScript. Anything that goes to another page or state is a link: `<a class="btn" href="...">`.
- Realistic content that fits the user's domain: believable names, dates and amounts. No lorem ipsum, and nothing copied from real customer data.
- One main button (`.btn.primary`) per screen where possible. States and dialogs can have their own.
- Label every field, and use headings in order.

## Going back a step

Wireframes must not drift away from the documents. When feedback shows that an earlier step was wrong, say so, get the engineer's agreement, and update that document **before** the wireframes:

- **A screen, flow or state is missing or wrong:** update `map.md`.
- **The direction isn't working:** ask them to pick a different option, and record the change under "Direction"; or suggest `/wf-ideate <slug>` for new ones.
- **The problem or users were misunderstood:** update `brief.md`, then check the map against it.

Log the change in the current round.

## Does not

- Pick a direction, or decide the design is done, on the engineer's behalf.
- Add color, branding or visual polish.
- Write production UI code, or edit the app's own code.
