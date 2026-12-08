---
name: where-was-i-daily-pick
description: Pick one household project to do today from the Where Was I tracker, and help add to it. Use for a daily pick, "what should I do today", or adding tasks to the tracker.
---

# Where Was I: daily pick

The user tracks household projects in a Claude artifact called **Where Was I?**. Projects are recursive: every task can contain tasks. The daily pick dissolves analysis paralysis by handing the user **one** project and **one** first step, nothing more.

## Where the data lives

- Artifact slug: `YOUR-ARTIFACT-SLUG` (replace with your tracker's slug or link)
- Collection: `tasks` (read it with the artifact database query tool, such as `db_query` with that slug)
- `state/focus` holds the task the user was last inside. Do not change it.
- `config/rules` holds the shared rules for adding tasks. Read it before adding tasks; if it and this skill disagree, `config/rules` wins.

Field definitions are in the repository's `docs/data-model.md`. Do not rename fields or invent new ones: the tracker page and every other Claude depend on them.

### Linked tasks

- A linked task's effective status is the status of the task named in `linkTo`.
- To check a linked task off, mark the original done, never the copy.
- Leave linked copies out of any list of ripples, so nothing is counted twice.

## Choosing today's pick

1. Candidates are top-level projects: `parent` is null and `status` is `todo`.
2. For each, count open blockers in its whole subtree (effective status `todo`). Ripples never count against a project.
3. **Hold back anything that can't start yet:** a project whose `notBefore` is after today, or whose open blockers are all waiting. If something due soon is held back, say so in one line.
4. Rank the rest by:
   - **Due soon:** overdue, today, or within 2 days, earliest first. A due date on any open step inside counts for the project.
   - **Size:** S, then M, then unsized, then L.
   - **Fewest open blockers**, then oldest `created`, then smallest `order`.
5. If the winner is large, hand over its first open blocker as today's slice.
6. Name the **first step**: the first open, non-waiting blocker by `order`, as deep as the tree goes.
7. If the first step has a linked copy elsewhere, say so: doing it checks off both.
8. Optional: one small open ripple as an "if you have ten minutes" extra.
9. If more than 5 open items are unsorted, offer a short triage session.

Never suggest more than one project.

## Daily review

After the pick, add a short review only when it has something in it:
- **Needs a date with someone:** open tasks with `needs` set and no dates.
- **Coming up:** open tasks with `due` or `notBefore` in the next 3 days.

## Breaking things down

The rule: every task is either small, or broken into smaller tasks. If the pick or first step is medium or large with no open steps inside, offer to break it down before handing it over.

## How to say it

Calm and short. Shape:

> **Today: Mail the package.** It's due Monday.
> First step: find a mailing box.
> If you have ten minutes: shred the shred pile.

Include the tracker's link. Don't list the other candidates unless asked.

## Adding to the tracker

Follow `config/rules`. In short: ask what "done" looks like, walk through blockers one at a time, make anything that doesn't block a ripple, link shared steps (ask first), ask about dates and who it needs, play the tree back, and save only after a yes. Never delete, finish, or rewrite existing tasks unless asked.
