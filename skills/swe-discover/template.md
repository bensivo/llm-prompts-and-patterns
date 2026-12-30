# Discovery: <Short title of the change>

<!--
Template rules (delete this comment block in the real file):
- The "Summary" section is for the HUMAN reviewer. Plain language, max ~8 bullets, no jargon, no file paths.
- Everything under "Details" is for the NEXT AI AGENT (the plan step). Be specific and unambiguous.
- Part 1 (Brief) records what the user said or confirmed. Anything you assumed goes under "Assumptions", never as fact.
- Part 2 (Current state) is factual: describe what IS, not what should be. No proposals or design; that belongs in the plan.
- Every claim about the code or data should point at a file (path:line) or a command you ran. Say "unverified" when you did not check.
-->

## Summary (for the human)

- **What we're doing:** <one sentence, plain language>
- **Why:** <one sentence on the motivation>
- **Done looks like:** <one sentence the user could check by eye>
- **Not doing:** <the main thing we're deliberately leaving out>
- **Current state:** <one sentence: what exists today that relates to this change>
- **Reusable:** <what we can build on, in plain words>
- **Missing:** <what doesn't exist yet and will need building>
- **Surprises / risks:** <anything odd about the code or data, or "none found">
- **Open questions:** <count and the most important one, or "none">
- **Next step:** review this, fix anything wrong, then run `/swe-plan <slug>`

---

## Details (for the next agent)

# Part 1: Brief

### Request
<The user's original request, close to verbatim. Quote it.>

### Goal
<1-3 sentences: the outcome we want, stated precisely.>

### Motivation
<Why this change matters. Helps later steps make good tradeoffs.>

### User experience
<What the user sees and does, screen by screen. Include designs or reference apps the user mentioned.>

- Main path: <step by step>
- Empty state: <what shows when there is no data>
- Failure states: <bad input, no network, permission refused>

### Acceptance criteria
<Checkable statements. The implement step will verify against these.>

- [ ] <criterion 1>
- [ ] <criterion 2>

### Scope
**In scope**
- <...>

**Out of scope**
- <...>

### Constraints and preferences
<Things the user said must or must not happen: libraries, minimum iOS version, iPad support, offline use, privacy. Reference `docs/impl-guidelines/style-guide.md` where relevant instead of restating it.>

### Assumptions
<Things you inferred but the user did not confirm. Each should be easy for the human to correct.>

- <assumption>

# Part 2: Current state

### Inputs read
<Every artifact and file you relied on, so the next agent knows what's been covered.>

- `docs/impl-guidelines/style-guide.md`
- <other files, data, commands run>

### Repo state
<Short description of the relevant layout. Include a tree of only the relevant parts. Mark each entry as existing, empty, or missing.>

```
App/
    <...>
AppCore/
    <...>
UITests/
    <...>
```

### Relevant existing code
<One entry per file or function that the change will touch or reuse.>

| Location | What it does | Relevance |
|---|---|---|
| `path/to/File.swift:LINE` `functionName` | <...> | <reuse / modify / reference only> |

### Conventions that apply
<Only the rules from `docs/impl-guidelines/style-guide.md` or the codebase that matter for this change, as short bullets. Do not paste the whole guide.>

- <rule>

### Data findings
<Only if the change saves or fetches data. Describe the real shape of it, with samples copied from the real thing.>

- **Source:** <file on the device, or API endpoint>
- **Shape:** <format, field list, which fields can be missing>
- **Sample:**
  ```
  <real sample>
  ```
- **Already on users' devices:** <what older versions saved that must keep working, or "nothing">
- **How verified:** <command or method>

### Platform requirements
<Permissions, entitlements, paid Apple Developer account, physical device, iOS version. "None" if none.>

### Dependencies and tooling
<Dependencies, `App.xcconfig` settings, test setup, and whether the tests pass today. Note anything missing that will need adding.>

### Gaps relative to the acceptance criteria
<Go through the acceptance criteria above and say what is already covered vs not.>

| Criterion | Status | Notes |
|---|---|---|
| <criterion> | covered / partial / missing | <...> |

### Risks and surprises
- <thing that could bite the plan, with evidence>

### Open questions
<Things neither the user nor the repo could answer yet. Say what's needed to answer each, and whether it blocks planning.>

- <question> (blocking: yes/no)
