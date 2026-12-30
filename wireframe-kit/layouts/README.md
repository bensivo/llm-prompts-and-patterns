# Layout catalog

Eight complete example screens to copy from. Decide on the idea first, then look here for a layout that fits it.

1. Pick from the table below. Open only the files you might use.
2. If the user's app already has a navigation shell or page pattern, follow that instead.
3. If nothing fits, build the screen from the primitives in `../components.html`. Don't bend the idea to suit a layout.

| Layout | Good for | Bad for |
|---|---|---|
| [table](table.html) | Finding, comparing and sorting many similar records | Choosing by appearance; records that need a long read |
| [list-detail](list-detail.html) | Working through many items one after another | Comparing across columns; items that need the full width |
| [dashboard](dashboard.html) | Checking on something regularly and spotting problems | Doing one main task; apps with little data |
| [form](form.html) | Settings, and creating or editing one thing on one page | Long tasks where answers change later questions |
| [wizard](wizard.html) | Infrequent tasks where early answers change later questions | Short or frequent tasks; settings |
| [cards](cards.html) | Browsing, and choosing by picture | Comparing numbers; long lists where people know the name |
| [detail](detail.html) | Everything about one thing, with its actions | Working through a queue; mostly editing |
| [landing](landing.html) | First visit: what this is, and signing in | Anything signed-in people need regularly |

## Often confused

- **Table or cards:** do people compare facts, or recognize a picture? Facts need a table.
- **Table or list-detail:** do people look for one record, or go through all of them? Going through all of them suits list-detail.
- **Form or wizard:** can every question be shown at once and still make sense? Then use a form.
- **Detail or list-detail:** do people arrive from a link or search and then leave? Then use a detail page.

## What each file contains

- A comment at the top: what it's good and bad for, and what to replace.
- One full screen with realistic content.
- Other states below it, such as empty, loading and error. Keep the ones that apply.

The files link to `../wireframe.css`. A copy placed in `ideas/` or `wireframes/` needs no path change.
