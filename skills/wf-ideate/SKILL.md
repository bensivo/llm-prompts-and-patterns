---
name: wf-ideate
description: Create about three structurally different grey-box HTML wireframes of the key screens in map.md, with a side-by-side comparison page, and write ideation.md with the tradeoffs and a recommendation. Third step of the discover -> map -> ideate -> refine workflow.
argument-hint: "[slug or path to the design folder]"
disable-model-invocation: true
---

# /wf-ideate

Step 3 of 4: discover -> map -> **ideate** -> refine.

Your job is to give the engineer a real choice while changing direction is still cheap. Three variations on one layout are not a choice.

## Steps

1. **Find the design folder.** `$ARGUMENTS` is a slug or a path; resolve it to `docs/design/<date>/<slug>/`. If it's empty, use the most recently changed folder that has `map.md` but no `ideation.md`, and say which one you picked.
   - No `brief.md`: stop and suggest `/wf-discover`.
   - No `map.md`: check "Path" in the brief. If `map` was skipped on purpose, use the screen described there. If not, stop and suggest `/wf-map`.
   - The brief skips `ideate`: say so, and ask whether they want options anyway.
   - `ideation.md` already exists: ask whether to replace the options or add more. New ones continue the letters (`d.html`).

2. **Read `brief.md` and `map.md`**, and look at the existing screens they cite. The key screens in the map are what you draw.

3. **Choose the concepts before looking at any layout.**
   - Name what varies between the options, such as "one page or step by step", "table or cards", or "choose the item first or the date first".
   - Write one sentence per option. Each should suit a different belief about how people work.
   - Test: could you turn one option into another by moving or restyling blocks? If so, they're the same option. Replace one.
   - Aim for three. Two is fine if a third would be padding; say so.

4. **Find layouts that fit.** Read `.claude/wireframe-kit/layouts/README.md`, then open only the layouts you need. If none fits an idea, build it from `.claude/wireframe-kit/components.html`. If the app already has a navigation shell or page pattern, follow that over the kit.

5. **Set up the folder.** Create `ideas/`. If the design folder has no `wireframe.css`, copy `.claude/wireframe-kit/wireframe.css` into it. If it has one, leave it alone.

6. **Build `ideas/a.html`, `b.html`, `c.html`**, following "Drawing rules" below.
   - One page per option, covering every key screen. If there are several, put each in its own `<section id="screen-...">` with a heading, and a list of links to them at the top.
   - Use the same content in every option, so the engineer compares structure and not wording.
   - Show the main state of each screen. Add another state only if it's where the options differ.
   - Use a `.note` to explain a choice that isn't obvious.

7. **Build `ideas/index.html`** from `.claude/wireframe-kit/gallery.html`. Its comment says what to change. Show the options side by side (`--min: 280px` on the grid fits three in a row), each with its concept, what it's best at and what it's worst at. Mark your recommendation in words.

8. **Check the pages.** Every link and `#anchor` resolves, and every class exists in `wireframe.css`. If you have a browser tool, open each page at desktop width and at about 375px wide, and fix anything that overlaps or runs off the side. If a page opens without styles, the viewer is loading that file alone: serve the design folder on localhost while you check, then stop the server. If you can't view the pages, say so.

9. **Write `ideation.md`** using the structure of [template.md](template.md). Judge each option against the brief's goals and success criteria, not general taste. Recommend one, and say what would change your mind.

10. **Hand off.** Give the path to `ideas/index.html` first, then the Summary bullets. Ask: **are these options different enough to choose between? Which do you prefer, and what would you borrow from the others?** Name the next command: `/wf-refine <slug>`. Then stop.

## Drawing rules

- Link `../wireframe.css` and use its classes. Small inline styles for spacing or widths are fine. No new colors, fonts, shadows or icons.
- Plain HTML with no JavaScript. Anything that goes to another page or state is a link: `<a class="btn" href="...">`.
- Realistic content that fits the user's domain: believable names, dates and amounts. No lorem ipsum, and nothing copied from real customer data.
- One main button (`.btn.primary`) per screen where possible.
- Label every field, and use headings in order.

## If the map is wrong

If drawing shows that a screen, action or state is missing or wrong, say so. Once the engineer agrees, update `map.md` first, then continue. If the problem itself was misunderstood, do the same with `brief.md`, then check the map against it.

## Does not

- Draw every screen. Only the key ones.
- Settle on a direction. The engineer picks at the start of `refine`.
- Start the next step.
