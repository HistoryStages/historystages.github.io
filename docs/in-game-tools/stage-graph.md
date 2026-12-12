---
title: Stage Graph
description: "The player-facing progression map — nodes, edges, and how much of the tree you let people see."
sidebar_position: 2
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

The Stage Graph is a player-facing, interactive node graph of a modpack's progression. It shows stages as nodes connected by dependency edges, so players can see what they've unlocked, what's next, and how everything connects — without spoiling content they haven't reached yet.

There is one graph screen with two ways in. From the **pause menu** it is the player view, filtered by the rules below. From the **Stage Overview** in the [editor](/wiki/in-game-tools/in-game-editor) it is the admin view, which ignores those rules and shows every stage — that is where layout and per-stage styling are done. `/history graph` opens the player view, so an operator can check what a player would actually see. The player view has a **Back** button, and large graphs draw much faster.<Since v="6.2.0" />

![The Stage Graph](/img/screenshots/stage-graph.webp)

## Enabling It

The Stage Graph is **off by default**. A modpack creator enables it by setting `enabled = true` under `[general]` in `graph.toml`, either by hand or through the **Graph** tab of the in-game [Config Editor](/wiki/in-game-tools/in-game-editor#the-config-editor). Once enabled, a "Stage Graph" button appears on the vanilla pause menu for every player, next to the (still OP-only) editor button.

The screen title defaults to a translation key (`graph.historystages.title`) but can be set to custom rich text — including `&`-style color codes — via the same rich-text dialog used elsewhere in the editor.

## Visibility Modes

<Gallery items={[
  {src: "/img/ingame/graph-player-view.webp", alt: "The stage graph as a player sees it: only what is unlocked and what comes next"},
  {src: "/img/ingame/graph-node-details.webp", alt: "Clicking a stage shows what it needs and what it leads to"},
]} />

`[visibility].mode` controls which stages a player sees, from least to most restrictive:

| Mode | Behaviour |
| :--- | :--- |
| `ALL` | Every stage is shown, regardless of progress. |
| `PROGRESSIVE` *(default)* | Unlocked stages, their direct dependency neighbours in both directions, and anything currently researchable anywhere — including free-standing roots of untouched branches. |
| `PROGRESSIVE_STRICT` | Same neighbour ring around unlocked stages, but drops researchable stages that aren't connected to anything the player has already unlocked (no "floating" roots). A researchable stage that *is* a neighbour of something unlocked still shows. |
| `UNLOCKED_ONLY` | Only stages the player has already unlocked. |

A stage hidden by the current mode also hides its edges — there is no placeholder or "???" node. A
stage taken off the map in the editor is never shown to players, and a stage with a
[Hidden while ...](/wiki/stage-file/logic-blocks#hidden-while) block shows as "???" or disappears
while its condition holds. This is a **display filter only**: it improves readability and avoids spoilers, but it is not a security boundary, since stage data is already present on the client.

Two related toggles: `respectHiddenDisplay` (default `true`) applies each stage's [Hidden Display](/wiki/stage-file/hidden-display) settings inside the graph too, and `showIndividualStages` (default `true`) controls whether individual stages appear alongside global ones.

## Layout and Appearance

`[canvas]` controls the graph surface itself: background style (`GRID`, `SOLID`, or `TEXTURE` with a configurable texture), the base colour under it (`backgroundColor`, default `#17171A` — it shows through the grid, stands alone for `SOLID`, and takes over wherever a texture cannot be loaded), grid size, initial/min/max zoom, whether the view auto-fits on open, whether node/edge animations are enabled, and whether reachable stages slowly brighten and fade (`pulseReachable`, default `true`, off while animations are off).<Since v="6.3.0" />

`[edges]` controls how dependency lines are drawn: separate colors and line styles (`SOLID`/`DASHED`) for met vs. open dependencies, line width, routing (`STRAIGHT`, `ORTHOGONAL`, or `CURVED`), arrowheads, and the style used for "OR" dependency groups (dashed by default — this is the sole visual signal that a group is an OR rather than an AND).

`[panel]` controls which sections appear in a stage's detail window: stage dependencies, items, XP, advancements, kills, stats, scoreboard, triggers, unlocks, and description — each independently toggleable. `showBlockedReason` (default `true`) adds why a [blocked](/wiki/stage-file/logic-blocks#blocked-while) stage is blocked. Sections without a switch of their own — item tags, and anything an addon contributes — are always shown; the seven requirement switches map onto config values that only exist for those seven.

Clicking a stage opens its window as a card:<Since v="6.3.0" /> the stage's icon and state at the
top, then the stages it needs as chips and the items it needs as slots, each in the colour of its
state. How the card looks is set in the [stage window look editor](#the-look-editors). Which
sections it shows is still `[panel]`.

## The look editors

Node styles decide what the stages themselves look like. Everything around them is set in three
look editors, under **Look** in the **Graph** tab of the
[Config Editor](/wiki/in-game-tools/in-game-editor#the-config-editor).<Since v="6.3.0" /> Each one
shows a live preview next to its settings.

| Editor | What it covers |
| :--- | :--- |
| **Base style** | Accent, box, border, text and dim colours, how boxes are framed, corners, shadow, and how buttons are drawn. The other two editors use these unless they set their own value. |
| **Graph view** | The canvas (grid colour, darkening, vignette), lines (highlight on hover, shadow), stage names (colour, size, shadow, background, a tooltip on stages), the title bar (colour, size, position, band, divider, progress), buttons (in the title bar or at the bottom, zoom buttons for players without a mouse wheel), the sidebar (side, width, opacity, rows, selection, symbol, sort order, grouping by state, search field) and the legend (corner, size, box). **Node styles** at the top opens the [node style](#node-styling) screen. |
| **Stage window** | The card's frame (a colour or a tiled texture, opacity, border, corners, accent edge, shadow), its header (layout, icon tile, how the state is shown, the stage ID, title), text and headings, how stages and items are listed, the state colours, and the close button. |

A row tagged **Base style** follows the base style. Changing it gives it a value of its own, and the
× next to it goes back to following. Rows that have no effect with the current settings are dimmed,
so a texture setting on a frame that uses a plain colour does not look broken. **Reset all** puts
every value on that screen back to its default.

Side and width of the sidebar apply to the player view. The editor view keeps its sidebar on the
left.

The values are stored in `graph.toml`, one table per editor:

```toml
[look.base]
accentColor = "#FFCC00"
corners = "SQUARE"

[look.view]
hoverLines = "HIGHLIGHT"
progress = "BAR"
sidebarSide = "RIGHT"
boxColor = ""            # empty: take it from [look.base]

[look.window]
headerLayout = "COMPACT"
stageEntries = "CHIPS"
borderKind = "INHERIT"   # INHERIT: take it from [look.base]
```

In `[look.view]` and `[look.window]`, an empty colour or `INHERIT` means the value comes from
`[look.base]`.

:::note[Coming from 6.2]
A pack that never sets these keeps the look it had, with four things that are on by default: the
lines of the stage under the mouse are highlighted and the others fade (`hoverLines`, `NOTHING`
turns it off), the title bar shows how many stages are unlocked (`progress`, `OFF`), every sidebar
entry gets a small state diamond (`sidebarSymbol`, `NONE`), and reachable stages pulse
(`pulseReachable` in `[canvas]`). The stage window is the new card.
:::

## Node Styling

`[style.global.<state>]` and `[style.individual.<state>]` (eight blocks total, one per stage type × state — `unlocked`, `reachable`, `locked`, `blocked`) control the default look of every node: shape (`RECT`, `ROUNDED`, `CIRCLE`, `DIAMOND`, `HEXAGON`, and since 6.3.0 `OCTAGON`, `PENTAGON`, `SHIELD`, `STAR` and `NONE`, which draws only the icon), size, border color/width, fill color/opacity, label mode (`NONE`, `ID`, `DISPLAY_NAME`), label color, and whether the status badge is shown. The status badge is the `checkmark` switch: a tick on unlocked nodes, a red no-entry sign on [blocked](/wiki/stage-file/logic-blocks#blocked-while) ones. `blocked` defaults to a red look with the badge on. Global stages default to rounded rectangles, individual stages to diamonds, so the two are visually distinct at a glance.

### Per-Stage Overrides

<Gallery items={[
  {src: "/img/editor/graph-node-style.webp", alt: "The node style screen with a preview of every state"},
  {src: "/img/editor/graph-colour.webp", alt: "The colour picker"},
]} />

Beyond the graph-wide defaults, individual stages can have their own style, optionally varying by lock state. This is stored per-modpack in `settings/graph_stages.json` and is normally edited from the graph screen itself (accessible to OPs) rather than by hand. Each overridden stage can set:

- A **description** (literal text or a translation key) shown in its detail window.
- A base **style** applied in every lock state.
- A **style preset** it points at — see [Style presets](#style-presets).
- Per-state **style overrides** (`unlocked` / `reachable` / `locked` / `blocked`) layered on top of the base style.
- A **background** the whole map takes on once the stage is unlocked — see below.

Overridable fields are the same set as the TOML style blocks (shape, size, border, fill, label, checkmark, etc.). Resolution order is: built-in default → `graph.toml` defaults → the stage's preset → the stage's own base style → the stage's per-state override. This lets a modpack creator make a single milestone stage look distinct (a hexagon, a unique color) without changing the graph's overall theme — the two tabs below show the same fields on both sides of that resolution order: the config-wide default for `unlocked` global stages, and one stage overriding it.

<Tabs>
<TabItem value="toml" label="⚙️ graph.toml">

```toml
[style.global.unlocked]
shape = "ROUNDED"
size = 1.0
border = "#44CC99"
borderWidth = 2
fill = "#2E8B62"
fillOpacity = 0.35
label = "DISPLAY_NAME"
labelColor = "#DDDDDD"
checkmark = true
```

</TabItem>
<TabItem value="json" label="🗂️ graph_stages.json">

```json
{
  "global": {
    "iron_age": {
      "styles": {
        "unlocked": {
          "shape": "HEXAGON",
          "border": "#E8B347",
          "fill": "#B8791F",
          "checkmark": true
        }
      }
    }
  }
}
```

</TabItem>
</Tabs>

Every field left out of the override — `size`, `borderWidth`, `fillOpacity`, `label`, `labelColor` here — falls through to the `graph.toml` default above rather than to some separate built-in value, which is why a milestone stage only needs to name what actually changes.

### Style presets

![The style presets list](/img/editor/graph-presets.webp)

A preset is a named node look that stages point at. Change the preset once and every stage using it
follows. A stage's own style values still sit on top, so "Boss, but with a blue border" stays blue.
Presets cover the node look in every state, not the map background.

```json
{
  "presets": {
    "boss": { "name": "Boss", "style": { "shape": "HEXAGON", "size": 1.6 }, "styles": { "locked": { "fill": "#552222" } } }
  },
  "global": { "iron_age": { "preset": "boss", "style": { "border": "#4A7DFF" } } }
}
```

They live in `graph_stages.json` next to the stage entries, so they travel with the pack. A
preset's id comes from its name when it is created and never changes, so renaming it touches no
stage. Deleting a preset removes it from every stage; the stages keep their own values.

*In the graph editor:* **Presets** in the top bar lists them with a preview, how many stages use
each, and edit, rename and delete. Right-click → **Assign style preset** works on the whole
selection. The node style window has a preset row to pick one, edit it, or save the current look as
a new one; values that come from the preset are tagged. Copying and pasting a style carries the
preset along.

### The Background Changes As You Progress

A stage can carry a `background` block of its own, and the map then takes it on once that stage is unlocked — so the map visibly moves on as a pack is played rather than looking the same on day one and day sixty.

```json
{
  "global": {
    "iron_age": {
      "background": { "mode": "SOLID", "color": "#181899" }
    }
  }
}
```

All three fields — `mode`, `texture`, `color` — are optional; an empty one falls back to `graph.toml`. The block is edited from the graph's style window, in its own **Background** tab.

Four things about it are worth knowing, because each of them otherwise reads as a bug:

- **Whose background wins:** the **most recently unlocked** stage that has one, worked out per player, with global and individual stages competing in the same pool. Taking that stage away again hands the map to the next most recent.
- **Only players see it.** The editor always draws `graph.toml`, so an operator laying the graph out sees the theme rather than whatever they happen to have unlocked.
- **Worlds from before 6.0.0 have no unlock times.** Until something is unlocked again, the deepest already-unlocked stage in the tree wins — the closest guess at "latest" without a clock.
- **Unlocking something already unlocked does not make it the newest.** The recorded time is the first unlock.

## Editing the layout

<Gallery items={[
  {src: "/img/editor/graph-editor.webp", alt: "The stage graph in the editor, with the stage list on the left"},
  {src: "/img/editor/graph-node-menu.webp", alt: "Right-clicking a node"},
  {src: "/img/editor/graph-legend.webp", alt: "The graph legend"},
]} />

This is the editor view, opened from the Stage Overview.

**Placing stages.** Stages that are not on the map yet sit in a section at the bottom of the
sidebar, with their icons and an "indiv." tag, searchable like the rest of the sidebar. Drag a row
onto the map to place it. To take a stage off the map, drag it onto the sidebar or use **Remove from
graph** in its context menu. Players never see a removed stage or its lines.

**Several at once.** Ctrl+click adds or removes a stage from the selection, Ctrl+drag on empty space
draws a selection box, and dragging a selected stage moves the whole selection. **Select with all
dependents** picks a stage and everything that hangs off it. Esc clears the selection first and
closes the graph on the second press.

**Re-arrange** lays a tree out automatically. It leaves an empty column between layers so captions
do not run into each other, and moves a stage that needs nothing up to the column before its first
dependent.

**Hiding a line.** **Lines** in a stage's right-click menu lists every line into and out of it, each
with a tick.<Since v="6.3.0" /> Untick one and it is no longer drawn, in the player view either. The
stage still needs its prerequisites; only the drawing changes. It helps when a stage that everything
needs would otherwise draw a line across half the map. A hidden line is stored on the stage it points
to, as `hiddenFrom` in `graph_stages.json`.

**Stages that lock nothing** carry a grey ∅ in the editor view. That is fine for a step in between,
and a hint when it was not meant that way.

**Undo and redo** cover every layout change: moving, placing, taking stages off and re-arranging.
The history survives a detour into the stage editor and ends when you disconnect. If someone else
changes the same tree in the meantime, the history is dropped rather than overwriting their work.

### Keyboard shortcuts

| Key | What it does | Where |
| :--- | :--- | :--- |
| Ctrl+Z / Ctrl+Y (or Ctrl+Shift+Z) | undo / redo | editor |
| Ctrl+A / Ctrl+D | select all / select none | editor |
| Delete | take the selection off the map | editor |
| Ctrl+F | jump to the sidebar search | both |
| Space | fit everything into view | both |
| `+` / `-` / `0` | zoom in / out / back to the start zoom | both |
| F1 | show or hide the shortcut overview | both |
| Esc | close the overview, then clear the selection, then close | both |

Letters go by the character printed on the key, so Ctrl+Z is Z on a QWERTZ keyboard too. The **?**
at the top right opens the same overview, docked so the map stays usable.

## Configuring In-Game

`graph.toml` can be edited entirely in-game via the **Graph** tab of the [Config Editor](/wiki/in-game-tools/in-game-editor#the-config-editor), alongside the existing Client and Common tabs. Changes save immediately and sync to connected clients, same as the other config tabs.
