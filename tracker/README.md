# The tracker

[index.html](index.html) is the working app: one self-contained page, with personal details removed. It runs as a Claude artifact and uses two artifact capabilities:

- **Database** (`db`), to save your tasks between visits
- **Ask Claude** (`sample`), for the Describe tab

Outside a Claude artifact it opens, but nothing saves and Describe is hidden.

## Make it yours

1. In a new Claude chat, attach `index.html` (or paste its contents) and say:

   ```
   Publish this as my own artifact. Give it a database where only I, the owner,
   can read and write, and let it ask Claude for the Describe tab.
   ```

2. Open the artifact. It starts empty. Add a first project with the bottom bar, or open **Describe** and type a room.
3. Optional: ask Claude to write [the rules](../rules/adding-rules.md) into your tracker as the `config/rules` record. Without it, the Describe tab uses a short built-in version.
4. Optional: on your phone, install the artifact as an app from its page, so it opens like any other app.
5. Optional: add the [daily pick skill](../skill/where-was-i-daily-pick/SKILL.md) with your artifact's slug, so a Claude assistant can hand you one thing each morning.

## Using it

| Where | What it does |
|---|---|
| **Now** | Your projects, in daily pick order. Tap a name to step in, ▸ to look inside |
| Bottom bar | Quick add inside wherever you are. Saves as a ripple unless you switch it to a blocker |
| **Inbox** | Quick adds waiting to be sorted |
| **Later** | Every open ripple, grouped by area |
| **Describe** | Type a messy paragraph. Claude asks about hidden steps and shows a preview. Nothing saves until you tap Save |
| ⋯ on any task | Rename, blocker or ripple, size, area, dates, who it needs, move up or down, delete |
| **Mark this done** | Finishes the task. If steps are still open inside, it asks first |
