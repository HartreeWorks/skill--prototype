# Prototype

A skill that has your agent build throwaway code to answer a design question: a clickable grey-box wireframe of a new flow, a one-file demo that pushes a state model through awkward cases, or several radically different UI variants on one route.

![Grey-box wireframe of a plot detail screen for a community garden booking app, with a dark top bar listing four screens and a "Book this plot" button](./assets/plot-detail.png)

Screen 2 of the reference wireframe that ships with the skill. The top bar jumps to any screen, ⌥← and ⌥→ page through them, and the buttons on the main path take you to the next screen.

## Three modes

The skill picks the mode from your question, and asks when it can't tell:

1. **Wireframe**: "what screens, in what order, holding what?" Grey boxes in one HTML file, the main path clickable, done in minutes.
2. **Logic prototype**: "does this state model feel right?" A single shareable HTML file with free-play buttons and guided walkthroughs, written so a non-developer can drive it.
3. **UI prototype**: "what should this look like?" Three to five structurally different variants on one route, switched with `?variant=` and a floating bar.

Each prototype is marked as throwaway, starts with one command or a double-click, and is kept on a throwaway branch once it has answered its question.

## Installation

```bash
npx skills add HartreeWorks/skill--prototype
```

## Try it

Ask your agent:

```text
Wireframe a sign-up flow for a monthly book club: browse upcoming books, pick a meeting, RSVP, and get a confirmation with what to read first.
```

Your agent writes a four- or five-screen wireframe, opens it in your browser, lists the open questions it ran into, and offers to turn the agreed flow into a styled prototype.

## Updates

At most once a day, the skill checks for a new release. When there is one, your agent shows what changed, reviews the code changes, and asks whether to update now, update automatically from now on, or not now. Automatic updates wait three days after a release first appears. To stop the checks, ask your agent to run `scripts/check-update.sh --off`.

## Documentation

See [SKILL.md](./SKILL.md) for complete documentation and usage instructions.

## About

Based on the `prototype` skill in [Matt Pocock's skills](https://github.com/mattpocock/skills) (MIT licence). Wireframe mode and the fidelity choice added by [Peter Hartree](https://x.com/peterhartree) of [AI Wow](https://wow.pjh.is).

Find more skills at [HartreeWorks/skills](https://github.com/HartreeWorks/skills).
