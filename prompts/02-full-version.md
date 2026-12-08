# The full version

Paste this into a new Claude chat to build everything my tracker ended up with, all at once.

```
Build me a household task tracker called "Where Was I?" as a Claude artifact
that saves its data, so it lasts between visits. Design it for a phone first.

The problem it solves: every chore hides other chores, and I end up carrying
the whole tree in my head until I can't start anything.

Data: every task has a title, a parent (blank for a top-level project),
a kind (project, blocker or ripple), status (todo or done), size (S, M, L),
area, due date, not-before date, who it needs, an optional link to another
task, and an order. Blockers must happen before their parent is done.
Ripples came up along the way and can wait.

Features:
1. Project list sorted the way you'd pick today's work: anything due within
   2 days first, then small before large, then fewest open blockers.
   Anything that can't start yet goes to the bottom.
2. Tap a task to step into it. Show a breadcrumb that scrolls to where I am,
   a "Back to [parent]" button, and a separate "Mark this done" button.
3. A ▸ arrow opens a task's steps in place, as deep as they go.
4. A quick-add bar at the bottom adds inside the current task, as a ripple
   unless I switch it to a blocker. Undo after every add.
5. Tabs: Now, Inbox (unsorted quick adds), Later (all open ripples by area),
   and Describe.
6. If I finish something that still has open blockers inside, ask first:
   Finish it all / Just this one / Cancel. Leave ripples and linked steps open.
7. Linked tasks: one real step can appear in two projects; checking off the
   original checks off the copy.
8. Describe tab: I type a messy paragraph, you ask Claude to turn it into new
   tasks (add only, never change existing ones), show a preview tree, and
   save only when I say so. Ask one question at a time about hidden steps.

My rule, which every Claude touching this should follow: every task is
either small, or broken into smaller tasks.
```

## After it's built

- Add the shared rules from [rules/adding-rules.md](../rules/adding-rules.md) so every Claude adds tasks the same way.
- Optionally add the [daily pick skill](../skill/where-was-i-daily-pick/SKILL.md) so a Claude assistant can hand you one thing each morning.
