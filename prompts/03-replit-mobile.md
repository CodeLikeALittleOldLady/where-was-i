# Experiment: Where Was I? as a phone app, built with Replit

This is a learning build, not a replacement for the Claude artifact. The question it asks is simple: what does Replit's Agent make of the same idea, and how far is it from a prompt to an app on my phone through TestFlight?

The app keeps its data on the phone only. It doesn't sync with the artifact tracker, and nothing personal goes into it.

## The path

1. **Start in Replit.** Create a new app, paste the prompt below, and choose **Mobile app** as the app type. Use Plan mode, so the Agent works through screens, navigation and tap targets before it writes code. The tree is the hard part.
2. **Try it on a phone.** Install Expo Go and scan the QR code from Replit's preview. Iterate there until it feels right in one hand.
3. **Publish to TestFlight.** In the Publishing tab, start publishing to the App Store. Replit opens Expo's Launch flow, where you sign in with an Apple Developer account (it needs two-factor authentication). Choose the bundle ID carefully: the first one you publish with stays tied to the project. The upload can take up to 45 minutes.
4. **Install it from TestFlight.** Now it's a real app, with a home-screen icon.

## The prompt

```text
Build a phone app called "Where Was I?" for capturing household tasks mid-task and coming back to them later.

The shape: tasks are a tree. Every task can contain tasks, as deep as needed. A top-level task is a project.

Each task has:
- title
- parent (or none, for a project)
- kind: "blocker" (must be done before its parent is done) or "ripple" (came up along the way, can wait)
- status: todo or done
- triaged: false when quickly captured, true once sorted
- size: S, M, L or empty
- area: free text, like Kitchen
- due: optional date
- created and doneAt timestamps

Screens, as tabs along the bottom:
1. Now: the list of projects. Tap a project to go inside it. Inside any task, show its blockers first, then its ripples. Show a breadcrumb at the top so I always know where I am, with a clear Back.
2. Inbox: every untriaged task from anywhere in the tree, newest first, with a "Sorted" button.
3. Later: every open ripple from anywhere, grouped by area.
4. Done: everything finished, grouped by the day it was closed, newest first. Each item shows the project it belongs to.

Inbox, Later and Done are views over the same tree, not separate lists. Nothing moves between them.

Capture is the most important action. A text box pinned at the bottom of Now adds a task inside whatever I'm looking at. It saves as an untriaged ripple, with one tap to switch it to a blocker. It must work one-handed in a couple of seconds, because I'm usually in the middle of something.

Marking a task done that still has open blockers asks: finish everything inside, just this one, or cancel.

Keep the data on the phone only. No accounts, no server, no sync. Seed it with three sample projects so the app isn't empty on first launch.

Design: calm, plum and white, large tap targets (at least 44pt), readable at arm's length.
```

## What to watch for

These are the moments worth writing down as they happen.

- **Does the Agent keep the tree?** The common shortcut is two fixed levels, projects and tasks. If it flattens the tree, notice when, and what it takes to get recursion back.
- **Does it build a server anyway?** The prompt says phone only. If a backend appears, Replit will want the web app published before the App Store build.
- **Are Inbox, Later and Done views or copies?** If items get moved between lists instead of filtered, the lens idea was lost in translation.
- **Prompt to TestFlight: how long?** That's the headline number.

## Notes from the build

**First run.** Replit built something not too bad from the first prompt. Two things stood out straight away:

- Tasks inside a project didn't expand. You could only step in, not peek inside. (The first prompt never asked for it, so that one's on the prompt.)
- On iPhone, the tab bar sat on top of the add box.

Comparing the result with the artifact also showed how much the first prompt left out. Much of what makes the artifact pleasant is small behaviour that grew one real moment at a time, and none of it was written down for Replit.

## Follow-up 1: the two fixes

```text
Two fixes:

1. Expand in place. Any task that has tasks inside it gets a ▸ at the start of its row. Tapping ▸ opens its children indented underneath, without leaving the current screen, and turns into ▾. This works at every depth, so a child can be opened too. Remember which ones are open between launches. Tapping the title itself still steps inside, as now.

2. On iPhone the bottom tab bar covers the add box. The add box must always sit fully visible above the tab bar, respect the bottom safe area, and move up above the keyboard while typing.
```

## Follow-up 2: what the artifact does that the first prompt left out

Send this once the fixes work.

```text
Add these, keeping everything else as it is:

1. Reopen where I left off. On launch, open inside the task I was last looking at, not the project list. That's the whole idea behind the name.

2. Inside a task, show:
   - a breadcrumb back to the top, which scrolls so the current task is always visible
   - one line saying how many blockers are left ("2 blockers to clear before this is done", or "Nothing blocking. You can finish this.")
   - two separate buttons: "← Back to <parent>" (only navigates) and "Mark this done ✓" (only finishes, and stays on the screen). On a finished task it reads "Reopen".
   - a "Show finished (n)" button that lists this task's finished children.

3. Mark this done, when blockers are still open inside: ask "Finish it all", "Just this one", or "Cancel". "Finish it all" finishes the blockers inside too, but leaves ripples open, because ripples can wait.

4. After a quick add, show "Saved in <where>" with an Undo button for about six seconds.

5. A ⋯ button on every row opens an edit panel: rename, blocker or ripple, size, area, due date, a start date ("not before", for things that can't begin yet), who it needs (a person's name, optional), move up or down, and delete. Delete needs a second tap to confirm, and says if it will delete everything inside too.

6. Under each title, a small summary line, only with what applies: "3 inside", "2 blocking", "due today", "due tomorrow", "overdue", "due Dec 18", "starts Dec 19", "needs Sam". Use the person's name from the task.

7. Order projects on Now by: anything waiting on a start date last; then anything due within 2 days (checking every open task inside, earliest date first); then size S, M, unsized, L; then fewest open blockers; then oldest first.
```

## What's still deliberately out

Describe, notes, linked tasks and the daily pick. They all need Claude to reach the data, which this version keeps on the phone.
