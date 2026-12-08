# Rules for adding tasks

Store this text in your tracker as the `config/rules` record (field `text`). The Describe tab reads it, and so can any Claude assistant you give the daily pick skill to. Change the rules once, and every reader follows.

Edit it to fit your household: add your own areas, the people you share chores with, and how you like to work.

```
How to add tasks to Where Was I?

Shape
- Projects are trees: every task can contain tasks. A top-level task is a project (parent null).
- Every task is either small (S), or it is broken into smaller tasks. Medium (M) and large (L) tasks should have steps inside.
- A blocker must happen before its parent is done. A ripple came up along the way and can wait. Anything that does not actually block the parent is a ripple.
- If a step clearly belongs to two projects, keep it in the one where it is done and add a linked copy (linkTo the original) in the other. A whole project can be linked into another project the same way.

What to ask about
- What "done" looks like, so a project has an edge where you can stop.
- Hidden steps: something to find, buy, charge, empty first, or make room for. Ask one question at a time.
- Dates: due (must happen by) and notBefore (cannot start until, usually waiting on a delivery or a person).
- needs: the name of another person a task depends on.

Writing tasks
- Short titles in the owner's own words. Order steps as they should be done.
- Inherit area from the parent when it has one. Errands that leave the house use the area Errands.
- Never rename, finish, move or delete existing tasks when adding.
```

To store it, ask Claude in a chat: *"Write this text into my Where Was I tracker as the config/rules record."*
