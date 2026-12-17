---
name: prototype
description: Build a throwaway wireframe or prototype to answer a design question. Use when the user asks for a wireframe, mock-up or prototype, wants to sketch a flow or screens, sanity-check whether a state model or logic feels right, or explore what a UI should look like.
---

# Prototype

A prototype is **throwaway code that answers a question**. The question decides the shape, and fidelity is part of the shape.

## Before starting: check for updates

If `scripts/check-update.sh` exists in this skill's folder, run
`bash <this skill's folder>/scripts/check-update.sh` from the user's project
folder. It checks at most once a day and prints nothing when the skill is
current.

- **It reports an update:** run it with `--diff` and read the code changes.
  Show the user the release notes and a short summary of the changes, flagging
  anything the notes do not explain. Ask whether to update now, update now and
  automatically from now on, or not now. For the first run it with `--apply`;
  for the second run it with `--enable-auto`, then `--apply`; for the third
  carry on.
- **It reports an automatic update:** run it with `--diff` and read the
  changes. If they match the release notes and do nothing risky, run it with
  `--apply` and tell the user in one line. Otherwise show the user your
  concerns and ask.
- **After `--apply` succeeds:** re-read this SKILL.md before continuing.
- **It reports a migration conflict:** show the user the conflicting files
  and wait for them to choose which version to keep.

## Pick the fidelity

Two modes, chosen before anything else:

- **Wireframe** → [WIREFRAME.md](WIREFRAME.md). Grey boxes in one HTML file, the main path clickable, done in minutes. Answers "what screens, in what order, holding what?" Pick it for a new tool or flow, an early idea, several screens at once, or whenever the layout and the flow are still open.
- **Prototype** → pick a branch below. Real styling (the project's brand or component library), real interaction, a screenshot review. Answers "does this feel right?" once the flow is settled. Pick it when the screens already exist or a wireframe has been agreed, when the question is about look, feel or state logic, or when the result goes to people outside the build (researchers, users, testers).

The user's words decide first: "wireframe", "sketch", "rough", "grey boxes", "quick look" mean wireframe; "prototype", "mock-up in our style", "something people can test" mean prototype. When their words and the situation leave it open, ask them in one line which mode they want, naming your recommendation. Whichever mode you build, end the handover with one line naming the other: after a wireframe, offer to take the agreed flow to a prototype; after a prototype, offer a wireframe for the next open question.

## Prototype branches

Identify which question the prototype answers, from the user's prompt or the surrounding code:

- **"Does this logic / state model feel right?"** → [LOGIC.md](LOGIC.md). Build a single shareable HTML file — free-play buttons plus tabbed guided walkthroughs — that pushes the state machine through cases that are hard to reason about on paper, and that a non-developer can drive.
- **"What should this look like?"** → [UI.md](UI.md). Generate several radically different UI variations on a single route, switchable via a URL search param and a floating bottom bar.

The two branches produce very different artifacts — getting this wrong wastes the whole prototype. If the question is ambiguous and the user isn't reachable, default to whichever branch better matches the surrounding code (a backend module → logic; a page or component → UI) and state the assumption at the top of the prototype.

## Rules for prototypes

Wireframes follow their own rules in [WIREFRAME.md](WIREFRAME.md); these apply to both prototype branches.

1. **Throwaway from day one, and clearly marked as such.** Locate the prototype code close to where it will be used (next to the module or page it's prototyping for) so context is obvious — but name it so a casual reader can see it's a prototype, not production. For throwaway UI routes, obey whatever routing convention the project already uses; don't invent a new top-level structure.
2. **Trivial to run.** A UI prototype starts from one command in the project's task runner — `pnpm <name>`, `python <path>`, `bun <path>`, etc. A logic demo is a single HTML file the user double-clicks. Either way, no thinking required to start it.
3. **No persistence by default.** State lives in memory. Persistence is the thing the prototype is _checking_, not something it should depend on. If the question explicitly involves a database, hit a scratch DB or a local file with a clear "PROTOTYPE — wipe me" name.
4. **Skip the polish of production code.** No tests, no error handling beyond what makes the prototype _runnable_, no abstractions. The point is to learn something fast.
5. **Surface the state.** After every action (logic) or on every variant switch (UI), print or render the full relevant state so the user can see what changed.
6. **Review before handover.** Open it in a browser and screenshot each variant or state before showing the user.

7. **Capture it when done.** Fold any validated decision into the real code, then capture the prototype itself as a **primary source**: commit it to a throwaway branch, out of main, and leave a context pointer to that branch on the implementation issue. Capture the answer too — the verdict and the question it settled — in the issue or a commit. The main branch keeps only the validated decision.
