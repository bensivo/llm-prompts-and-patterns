# Brief: <Short title>

<!--
Template rules (delete this comment block in the real file):
- The Summary is for the engineer. Plain language, about 30 seconds to read, no file paths.
- The Details are for the next agent, which has only this file and the repo.
- Facts come from the engineer or the repo. Everything else goes under "Assumptions".
- No screens or layouts, except where "Path" asks for them.
-->

## Summary

- **Who it's for:** <the main users, in a few words>
- **What they need:** <the main thing they are trying to do>
- **Why now:** <the problem with how it works today>
- **Success looks like:** <the most important criterion>
- **Not included:** <the main thing left out>
- **What exists today:** <related screens and data, in plain words>
- **Path:** <all four steps, or what is skipped and why>
- **Open questions:** <count and the most important one, or "none">

---

## Details

### Request
> <The engineer's original request, quoted.>

### Users and goals
<One row per goal. Number them; the map refers to these numbers.>

| # | User | Goal | How they do it today | How often, and where |
|---|---|---|---|---|
| G1 | <who> | <what they want to get done> | <current way> | <e.g. weekly, on a phone> |

### Problem and motivation
<What goes wrong today, for whom, and why it's worth fixing.>

### Success criteria
- [ ] S1: <checkable statement>

### Scope
**In scope**
- <...>

**Out of scope**
- <...>

### Constraints and preferences
<Devices, accessibility, deadlines, technical limits. Include ideas the engineer already has, marked as preferences.>

- <...>

### Existing UI
| What | Where | Relevance |
|---|---|---|
| <screen, component or navigation> | `path:line` | <changes / reuse the pattern / links to it> |

### Existing data
| Data | Where | Useful fields | Watch out for |
|---|---|---|---|
| <model or source> | `path:line` | <fields> | <missing values, long text, large counts> |

### Path
- **Steps to run:** <discover -> map -> ideate -> refine>
- **Skipped, and why:** <"None", or the step and the reason, agreed with the engineer>
- **If `map` is skipped, the screen:** <file name, purpose, content in priority order, actions, states with ids; otherwise "Not applicable">
- **If `ideate` is skipped, the pattern to follow:** <name and `path:line`; otherwise "Not applicable">

### Assumptions
- <assumption the engineer has not confirmed>

### Open questions
- <question> (blocking: yes/no)
