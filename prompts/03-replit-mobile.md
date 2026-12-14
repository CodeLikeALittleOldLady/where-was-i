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

## What this version leaves out

Compared with the artifact: no Describe tab (Claude breaking a description into steps), no notes, no linked tasks, and no daily pick from another agent. Those all depend on Claude being able to reach the data, and here the data lives only on the phone.

## Notes from the build

_To be filled in as it happens._
