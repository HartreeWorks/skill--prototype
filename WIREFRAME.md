# Wireframe

One self-contained HTML file of **grey-box screens**, rough on purpose, with the main path clickable. It answers "what screens, in what order, holding what?" fast enough that the user can react, and you can redraw, several times in one sitting. Speed is the point: finish in minutes, not hours.

Reference: `examples/garden-plots.html` in this skill (four screens of a community-garden plot booking flow). Read it before your first wireframe in a session and copy its CSS as the starting point.

## Style

- **System font, greys, one frame.** `system-ui` at 14px, a light grey page background, each screen inside one white frame with a mid-grey border. A pale yellow highlight and a red/green pair for deletions and insertions are the only colours. No brand kit, no icons beyond plain Unicode (★ ▾ → 🎤), no shadows, no animation.
- **Dashed boxes for regions, solid boxes for controls.** A dashed border marks an area (an input, a chat panel, a placeholder); a solid dark border marks a button; a filled dark button is the primary action. Segmented toggles and pills cover tabs, statuses and filters.
- **Grey bars stand in for body text.** Stacks of 9px grey bars of varying width replace paragraphs. Write real text only where its content is the design: headings, labels, statuses, one or two sample sentences that show what a feature does with real material.
- **Real sample content where it matters.** Use the project's own names, titles and examples (real item names, plausible counts and dates) so the user judges the screen against their real use. Placeholder lorem hides whether a layout fits.
- **Screens, not states.** One `<section>` per screen. Show a disclosure or panel in its open state inline rather than building the closed state too.

## Wiring

Three ways to move between screens, all always present:

1. **Top bar** — a sticky dark bar listing every screen by number and name (`1 Plots`, `2 Plot` …), the current one highlighted, so the user can jump anywhere.
2. **Keyboard paging** — ⌥← and ⌥→ go to the previous and next screen in top-bar order, wrapping at the ends. The top bar ends with a muted hint, pushed to its right edge: `⌥← ⌥→ page`.
3. **Clickable main path** — the controls a user would press to get to the next screen take them there: clicking a list card opens its detail screen, a toggle such as Essay | Review switches to the matching screen, a primary button ("Regenerate →") goes to the screen it starts, a back button goes back. Wire every control on the main path, keep the top bar in sync when they fire, and give each wired control `cursor:pointer` so it reads as live.

Leave side controls inert (filters, secondary buttons, menu items). One small `go(screenId)` function and `data-go="sN"` attributes on wired elements cover all of it:

```js
function go(id) {
  document.querySelectorAll(".screen").forEach(s => s.classList.toggle("on", s.id === id));
  document.querySelectorAll("nav button").forEach(b => b.setAttribute("aria-pressed", b.dataset.s === id));
  scrollTo(0, 0);
}
document.addEventListener("click", e => {
  const t = e.target.closest("[data-go], nav button");
  if (t) go(t.dataset.go || t.dataset.s);
});
// ⌥← / ⌥→ page through the screens in top-bar order (not while typing in a field).
document.addEventListener("keydown", e => {
  if (!e.altKey || e.metaKey || e.ctrlKey || !["ArrowLeft", "ArrowRight"].includes(e.key) || e.target.closest("input, textarea, [contenteditable]")) return;
  const ids = [...document.querySelectorAll("nav button[data-s]")].map(b => b.dataset.s);
  const i = ids.indexOf(document.querySelector(".screen.on")?.id);
  go(ids[(i + (e.key === "ArrowRight" ? 1 : -1) + ids.length) % ids.length]);
  e.preventDefault();
});
```

The hint goes last in the top bar: `<span class="keyhint">⌥← ⌥→ page</span>`, styled `margin-left:auto; color:#aaa; font-size:12px`.

The wireframe is done when you can walk the main path from the first screen to the last by clicking the controls a user would click, without the top bar.

## Where it goes

Save it as `wireframes/index.html` in the project's working folder for the task (a work folder, a project's `docs/` or plans folder), or in a scratch folder when there is no project. Keep revisions in the same file; the user reloads the tab.

## Handover

1. Open it in the user's browser (`open <absolute path>` on macOS). Skip screenshot reviews, the brand kit and polish: a wireframe is rough on purpose, and polishing it spends the speed it exists for.
2. In chat, give the absolute path, then the design notes: open questions, assumptions you made, alternatives you considered for a screen. Notes live in chat; the page holds only the screens.
3. End with one line offering the other mode: once the flow is agreed, a prototype in the project's real style.

When the user replies with changes, edit the same file and repeat the handover in two lines; they reload the tab.
