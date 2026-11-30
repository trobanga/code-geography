# 41. The controls of the viewer lie in two bars and on the diagram

Status: accepted (2026-11-30)

## Context
All controls of the viewer were in one toolbar: the sources, the depth, the box search, `fit`,
`reset positions` and the legend. At a width of 1440 px the toolbar took two lines. Each control
had the same outline, and each text was in the monospace font of the system at 12 px, so a label
of a control looked like a name of the code base. The colour `--accent` had four meanings: the
selection, a step that waits for a second click, a reference mark in the source view, and an
error. The start screen was one paragraph of text.

## Decision
- The first bar holds what is shown: the switch `graph` / `commit`, `open`, the repository
  field with its token, and the box search at the right end. The second bar holds what the
  diagram draws: `test code` and the edge options. The bars of the repository, the commit, the
  commit context and the focus stay as they were.
- The depth controls (the four levels, `−` and `+`) lie on the diagram, at its top left. The
  depth is the zoom of this tool (ADR 0006), and the zoom control of a map lies on the map.
  `fit` and `reset positions` lie at the bottom right, the legend at the bottom left.
  `reset positions` shows only after a box was moved. The legend also shows the marks of a change
  while an overlay is shown. A diagram lower than 520 px does not show the legend.
- `fit` leaves 52 px free at each edge (before: 16 px), so that these controls do not cover a
  diagram that was fitted. A `reveal` (box search, detail panel) and the move that keeps a box
  in view use the same margin: the box that the developer asked for is never below a control.
- The second bar shows only while a graph is shown. The start screen holds the `open` controls
  itself; the first bar does not repeat them there.
- Two fonts. The controls are in Overpass. Names of the code base (boxes, ids, paths, shas,
  source lines) are in JetBrains Mono. A letter of JetBrains Mono is 0.6 em wide: 6.6 px at the
  11 px of a box label, which is below `BOX.charW` (6.7). Overpass Mono was measured at 6.78 px
  and is not used: a label would be wider than its box counts. The fonts come from the packages
  `@fontsource-variable/*` and are in the bundle. The page sends no request to another host for
  them; it holds tokens (ADR 0022).
- `--accent` has one meaning: the selection, with the marks that follow from it (the lines at a
  selected box, a reference in the source view), and a step that waits for a second click. A
  failure uses `--danger`. This colour is not used in the diagram, where red means `removed`.
- The shapes of the controls are classes in `web/src/app.css`: `bar`, `cap`, `btn`, `seg` (one
  choice of several), `field`, `check`, `chip` (a switch for one member of a set, with a checkbox
  inside), `menu`, `row`, `kind` (the letter of a node kind), `on-map`. A component does not
  write its own outline.
- No control has a new name, and each `data-*` and `aria-*` attribute stays. The edge kinds are
  chips; each still holds an `input` of the type `checkbox`.
- An error message has a `dismiss` button.

## Consequences
- The controls on the diagram cover a part of it. After a pan, a zoom, a focus or a new
  layout without a fit, a box can lie below the depth controls or the legend. The developer
  must move the diagram. The other choice is a third bar for the depth, which costs
  38 px of height at each width below about 1500 px. To change the choice, render
  `DepthControls` in the `lead` snippet of `EdgeBar`.
- A fitted diagram is smaller: 104 px of each dimension stay free.
- The bundle holds ten more font files (about 240 kB). A browser loads the two Latin files
  (about 80 kB).
- Checked with headless Chromium only, at 1440, 1280 and 1000 px, light and dark, with a local
  graph, a local repository and a wrong repository input. Not checked: Firefox, Safari, a touch
  screen, a width below 1000 px, the branch menu and the commit context of a forge.
