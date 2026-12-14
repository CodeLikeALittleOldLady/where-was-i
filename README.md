# Where Was I?

**A household task tracker for the chores that hide other chores.**

Created by Alison MacLellan and Lovelace (Claude), one real chore at a time.
Part of [Code Like a Little Old Lady](https://presents.codelikealittleoldlady.ai).

---

## The problem

I picked what should have been the simplest job on my list: change the tablecloth.

To change the tablecloth, I had to clear the table. To clear the table, I had to sort the mail. To reach the chairs, I had to move what was parked on them. The linen bag was full, so now there was laundry.

Every chore came with twenty more, and I was carrying all of them in my head: the steps, what each one depended on, and which should come first. So I couldn't start any.

That's analysis paralysis. For me it wasn't a list problem. It was a *holding it all in my head* problem.

## What this is

A small app that holds the whole tree for you, so you only have to hold one next step.

- **Tasks contain tasks.** Housework is recursive: every task, once you touch it, turns out to be a project.
- **Blockers and ripples.** A *blocker* must happen first. A *ripple* came up along the way and can wait. Treating every ripple like a blocker is what makes projects feel infinite.
- **A breadcrumb back.** Step into one piece, and always see the way back up.
- **Quick capture.** Something comes up mid-task? Type it. It saves as a ripple, right where you are.
- **One pick a day.** The project list is sorted the way you'd choose today's work: due soon first, small before large, waiting items last.
- **Describe it in a message.** Type a room the way you'd say it, messy and all. Claude turns it into steps, asks about the hidden one, and shows a preview before anything is saved.

It runs as a [Claude artifact](https://claude.com/features/artifacts): a small web app inside Claude, with its own saved data. It installs on a phone home screen like an app.

## Build your own

There are three ways in, from most personal to fastest.

| Path | What you do | Best for |
|---|---|---|
| **1. Start from use** | Paste [prompts/01-start-here.md](prompts/01-start-here.md) into Claude and build it up one real chore at a time | Learning the method; ending up with a tool shaped by your house |
| **2. Build the full version** | Paste [prompts/02-full-version.md](prompts/02-full-version.md) into Claude | Getting everything at once |
| **3. Use this code** | Follow [tracker/README.md](tracker/README.md) to publish [tracker/index.html](tracker/index.html) as your own artifact | Starting exactly where mine ended up |

I recommend path 1. The finished tool matters less than the habit it taught me: **every task is either small, or it gets broken into smaller tasks.**

There's also an experiment in progress: [prompts/03-replit-mobile.md](prompts/03-replit-mobile.md) rebuilds the idea as a phone app with Replit, to see what another builder makes of it and how far it is from a prompt to TestFlight.

## What's in this repository

| Folder | What's inside |
|---|---|
| [prompts/](prompts/) | The two prompts above |
| [docs/the-story.md](docs/the-story.md) | The longer write-up: why I built it and what I learned |
| [docs/how-it-grew.md](docs/how-it-grew.md) | Every feature, and the real moment in the house that caused it |
| [docs/data-model.md](docs/data-model.md) | The shape of the data, for anyone building their own |
| [rules/adding-rules.md](rules/adding-rules.md) | The shared rules every Claude follows when adding tasks |
| [skill/where-was-i-daily-pick/](skill/where-was-i-daily-pick/) | A Claude skill that picks one project and one first step each day |
| [tracker/](tracker/) | The working app, with personal details removed |

## How it was built

Almost nothing was designed up front. I used the tracker for real, and each time something in the house didn't fit, we changed it. A package sitting on the buffet gave us linked steps. Wrapping paper arriving Monday gave us start dates. A confusing button got split in two. [docs/how-it-grew.md](docs/how-it-grew.md) has the full list.

I built it with three AI partners, each with a different job:
- **Lovelace** (Claude): built the tracker and asked the questions that found hidden steps
- **Walter** (Claude, in Duet): reads the tracker each morning and picks one thing
- **Rowan** (ChatGPT): reviewed the demo video and pushed it toward one clear story

## Privacy

Your tasks live in your own copy's storage, readable only by you. Nothing in this repository contains anyone's real task list.

## License

MIT. See [LICENSE](LICENSE). Take it, change it, make it yours.
