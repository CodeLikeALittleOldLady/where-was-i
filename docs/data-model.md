# Data model

The tracker stores two kinds of records in its artifact database.

## Tasks (`tasks/<id>`)

One record per task. A project is simply a task with no parent, so the whole tree comes from one self-reference.

| Field | Values | Notes |
|---|---|---|
| `title` | text | Short, in the owner's own words |
| `parent` | task id, or `null` | `null` makes it a top-level project |
| `kind` | `project`, `blocker`, `ripple` | A blocker must happen before its parent is done. A ripple came up along the way and can wait |
| `status` | `todo`, `done` | |
| `triaged` | `true` / `false` | `false` for quick captures not yet sorted (they show in the Inbox) |
| `size` | `S`, `M`, `L`, or empty | Rule: anything not small should have steps inside |
| `area` | text | A room or place, such as Kitchen or Errands. Groups ripples on the Later tab |
| `due` | `YYYY-MM-DD` or empty | Must happen by this date |
| `notBefore` | `YYYY-MM-DD` or empty | Can't start until this date: waiting on a delivery or a person |
| `needs` | a name, or empty | Someone else this step depends on |
| `linkTo` | task id, or absent | A linked copy: shows the original's status. Check off the original, never the copy |
| `order` | number | Order among siblings. Steps are done in this order |
| `created`, `doneAt` | epoch ms | |
| `notes` | list of `{by, text, at, q?}`, or absent | A short thread on the item. `q: true` marks a question from someone else; it stays open, and shows in Inbox, until the owner adds a later note |

## Settings

| Record | Holds |
|---|---|
| `state/focus` | The task you were last inside, so the tracker reopens there |
| `config/rules` | The shared rules for adding tasks (see [rules/adding-rules.md](../rules/adding-rules.md)). The Describe tab and any Claude assistant read the same record |

## Ranking (the daily pick order)

Top-level projects are sorted the way you'd choose today's work:

1. Anything that can't start yet (a future `notBefore`, or every open blocker waiting) goes to the bottom.
2. Due soon first: overdue, today, or within 2 days, earliest first. A due date on any step inside counts for the project.
3. Then size: S, M, unsized, L.
4. Then fewest open blockers, then oldest, then `order`.

Steps inside a project keep their `order`, because the first open blocker is the next thing to do.

## Shared contract

If more than one Claude writes to the tracker (the page's Describe tab, a chat, a daily assistant), they all depend on these field names. Change the model in one place and every writer breaks quietly. Write it down before changing it.
