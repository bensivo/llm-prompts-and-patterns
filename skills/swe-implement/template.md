# Implementation Log: <Short title of the change>

<!--
Template rules (delete this comment block in the real file):
- The "Summary" section is for the HUMAN reviewer. Plain language, max ~6 bullets, no jargon.
- Everything under "Details" is for the next agent OR a future maintainer. Be accurate about what really
  happened, including failures and deviations. Never claim a test passed unless you ran it.
- This file is written at the END of implementation, from what actually happened, not from the plan.
-->

## Summary (for the human)

- **Status:** <done / partly done / blocked>
- **What was built:** <one or two plain sentences>
- **Tests:** <e.g. "24 passing, 0 failing", from a real run>
- **Checked in the simulator:** <what you did in the running app and what you saw, in plain words, or "not checked" and why>
- **Differences from the plan:** <count, with the most important one, or "none">
- **Needs your attention:** <anything to review, decide, or follow up, or "nothing">

---

## Details (for the next agent)

### Inputs
- Discovery: `discovery.md`
- Plan: `plan.md`

### Plan step results
<Mirror the plan's "Implementation order". Mark each step done, skipped, or changed.>

- [x] 1. <step> - done
- [x] 2. <step> - done, see deviation D1
- [ ] 3. <step> - not done: <reason>

### Files changed
| File | Change | Notes |
|---|---|---|
| `AppCore/...` | created / modified | <...> |

### Deviations from the plan
<Anything done differently than planned, and why. If none, write "None".>

| # | Plan said | What was done | Why |
|---|---|---|---|
| D1 | <...> | <...> | <...> |

### Verification
<Exact commands run and their real results. Paste short output.>

**Unit tests**
```bash
make test
```
```
<result summary>
```

**Lint and UI tests**
```bash
make lint
make ui-test
```
```
<result summary>
```

**In the simulator**
- Device and iOS version: <...>
- Expected (from plan): <...>
- Actual: <...>

### Acceptance criteria
<Each criterion from the plan, with evidence.>

- [x] <criterion> - <evidence: test name, command, or observed output>
- [ ] <criterion> - <why not met>

### Known issues and follow-ups
- <issue or leftover work, with enough detail to pick it up cold>

### How to try it
```bash
make run
```
<Then: where to tap to reach the change.>

### Notes for future changes
<Non-obvious things learned while building that the next person should know.>
