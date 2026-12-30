# Map: <Short title>

<!--
Template rules (delete this comment block in the real file):
- The Summary is for the engineer. Plain language, no file paths.
- The Details are for the agents that draw the wireframes. Anything missing here won't be drawn.
- Say what is on each screen, never where it goes.
- Write states as `file.html#state-name`. The wireframes use the same names as ids.
-->

## Summary

- **Flows:** <count, and what each one gets done>
- **New screens:** <names, or "none">
- **Changed screens:** <names, or "none">
- **Key screens to explore first:** <names, and why in a few words>
- **Changes to the brief:** <what was updated, or "none">
- **Open questions:** <count and the most important one, or "none">

---

## Details

### Inputs
- Brief: `brief.md`

### Flows

#### Flow 1: <goal, e.g. "Reserve an item"> (G1)
<One sentence: where it starts, and what is true when it ends.>

```mermaid
flowchart TD
    start([<where they start>]) --> a[<Screen>]
    a -->|<action>| b[<Screen>]
    b --> check{<decision or check>}
    check -->|<problem>| b
    check -->|<fine>| done([<goal met>])
```

### Screens

| Screen | File | Status | Used in flows |
|---|---|---|---|
| <name> | `<file>.html` | new / changed / existing | 1, 2 |

#### <Screen name> - `<file>.html`
- **Status:** <new, or changed/existing with `path:line`>
- **Purpose:** <one sentence>
- **Content, in priority order:**
  1. <most important>
  2. <...>
- **Actions:**

  | Action | Leads to |
  |---|---|
  | **<main action>** | `<file>.html` or `<file>.html#state-name` |
  | <other action> | <...> |

- **States:**

  | State | When | What it must say or offer |
  |---|---|---|
  | `<file>.html#state-empty` | <...> | <...> |

### Key screens for ideation
<1-3 screens.>

- **<Screen>:** <why its layout is uncertain, and why it matters>

### Goal check
| Goal | Flow | Ends at |
|---|---|---|
| G1 | 1 | <screen or state> |

### Open questions
- <question> (blocking: yes/no) - <default if unanswered>
