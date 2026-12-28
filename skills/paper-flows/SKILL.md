---
name: paper-flows
description: Document a user flow inside a Paper file, as a flow document (use case, steps with their source, step cards by actor, problem and answer) with the flow's real screens beside it in one row and a notes strip under each. A wired canvas diagram is the alternative, only for interaction logic and only when asked. Use for "document this flow", "flow map", "map these screens". Do NOT use for design-system documentation, that is `paper-docs`. Do NOT use to create the token set, that is `paper-tokens`.
---

# Flow documentation in Paper

![How it works: agree on the steps in chat, write the flow document, place the real screens, then connect them with arrows and notes](../../images/how-paper-flows-works.png)

A flow document answers one question: what path does the user take, and where does the design
decide something.

Read `paper.config.md` first (project root, then `~/.claude/`). This skill uses `SCREEN_SIZES`,
`DOC_STYLE`, `TRACKER` and `FILE_PAGES`. If the file has no tokens, run `paper-tokens` before
drawing.

## Agree the steps first

1. `get_basic_info` for artboards, tokens and pages. Read the screens the flow uses.
2. **Write the step list in chat before drawing.** One line per step: an id, who acts, what
   happens, and where it comes from. A flow drawn before the path is agreed gets drawn twice.
3. Ask before moving existing artboards. The arrangement belongs to the user.

**Actors:** User, App, System, Decision.
**Sources:** a screen in the file, an issue in `TRACKER`, a brief, `Proposed` (you suggest it), or
`Gap` (nobody has decided). Never present a proposal as if it had a source.

## The default: flow document plus screen row

Use this unless the user asks for a wired diagram. One row per flow, left to right:

1. **Flow document**, an artboard named `Flow N: <name>`, about 3600 wide, height `fit-content`.
   Four blocks, no wires inside:
   - **Header:** the name, the decision in a few words, a one-line subtitle.
   - **Use case and steps** (left): one paragraph on who does what and what they get, then one
     row per step with id, actor, the step and its source. Gaps in the danger colour.
   - **Step cards** (centre): one card per step, in order, with number, actor and up to three
     lines. App and System are filled, Decision has a dashed outline, User a solid outline.
   - **Problem and answer** (right): two columns. What is wrong today, and what the design does
     about it.
2. **Screens**, in step order: the real artboards at product size, one per interaction, named
   `<id> · <flow> · <what happens>`.
3. **A short arrow** in each gap, with an optional label of a word or two.
4. **A notes strip** under each screen, same width: what happens at this step, and gaps. Review
   markers for invented content go here, never inside the screen.

Leave enough space between rows that the notes of one never reach the next: the tallest screen,
its notes, and about 300px.

**Never redraw a screen for the document.** Move it into the row, with permission, or use
`duplicate_nodes`. A copy goes stale when its original changes, so prefer the original and say
which screens are copies. A screen used in two flows does need one copy per flow, named with its
flow number.

## The alternative: a wired diagram

For interaction logic: which steps need a Continue, where a branch leaves, what returns where.
Only when the user asks for it.

Paper has no connectors that follow a node. A wire is a static SVG and must be redrawn when
anything moves. So place everything on a grid first, and wire last.

### Level of each step

| Level | Use when | What it is |
|---|---|---|
| **Schematic** | The user passes through | A card with a name |
| **Real screen** | The design decision is here | The artboard itself |
| **Annotation** | The content matters, the layout does not | A note listing what it holds |

- **At most three real screens per flow.** If it needs more, it is probably two flows.
- **Never fill a schematic card with invented UI.** A box with a name is honest. A box with made-up
  buttons documents a design that does not exist.
- **A step nobody has designed gets an annotation saying so.** It is often the most useful node on
  the page.

### Layout

- One row per flow, all artboards at the same `top`. Move them with `update_styles` (`left`,
  `top`). `move_nodes` changes parent and order, not position.
- The gap between screens is set by the longest label, not by the arrow. Start at 250px.
- Only a sequence goes on the row. A state of the same screen hangs below it. A branch that leaves
  drops to its own band. Parallel destinations stack in a column and fan out from one origin.
  Putting any of them next in the row says "and then this", which is false.

### What each wire means

| Wire | Means |
|---|---|
| Horizontal, solid | The next screen |
| Horizontal, solid and thick | The user confirms with a button to advance |
| Horizontal, dashed | A selection: same screen, new state |
| Vertical, dashed | The same screen in another state |
| Vertical, solid, to its own band | A branch that leaves the flow |
| Dashed, running back | A return to an earlier screen |

One wire colour throughout: the difference is dash and weight. Put a legend to the left of the row
whenever you use more than two kinds.

### Drawing

- **One small `<svg>` per hop**, placed in the gap. It is easier to move and delete than one SVG
  covering the canvas.
- A dot at the origin, an arrowhead just before the target, 8px radius on elbows.
- **Labels go above the wire, never on it.** Work out the label's right edge and compare it with
  the next artboard's `left`. If it lands inside, move the label.
- **Wires run in the gaps**, never across a screen.
- A decision diamond is a rotated square, so it is wider than its box: a 94px square needs a 134px
  wrapper. Give it one, or it covers its neighbours.
- Repeated parts (card, decision, note, label): build one of each in an artboard named
  `Flow kit`, then use `duplicate_nodes`.
- **To change a wire, write the new one and delete the old one.** `mode: "replace"` has left the old
  SVG drawn on the canvas with no parent. If you use it, check the old id with `get_node_info`.
- **Redraw every wire after moving artboards.** Coordinates are absolute, and an arrow that now
  points at empty canvas still looks plausible.

## Colour and names

- Loose nodes on the canvas inherit its background. Check whether it is light or dark before
  styling, and take the values from `DOC_STYLE`.
- Accent colour marks sequence and outcome, nothing else.
- Name every node you place: `Flow 3 / wire, open project`, `Flow 1 / note, exit`. A layer panel
  full of `Frame` and `SVG` is unusable.

## Check with numbers

- `get_basic_info`: the artboards in a row share a `top`, and their `left` values step evenly with
  no overlap.
- Every label's right edge is clear of the next artboard, and no wire crosses a screen.
- One screenshot of one wire and one label, early, to confirm they read against the canvas.
- Every gap has an annotation, not an invented screen.

Call `finish_working_on_nodes` when done.

## Delegating

Once the steps and levels are agreed, placing and wiring is mechanical. Hand it to `paper-hands`
with the step list, the positions and the nodes to duplicate. Keep the level decision: it is a
judgement about the product.
