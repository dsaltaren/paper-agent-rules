---
name: paper-design
description: Design a new screen, or a variation of an existing one, in Paper, starting from a clone of your master file so the work is built from real screens, components and tokens. Use for "design X in paper", "mock up Y", "variations of Z", "explore layouts". Do NOT use to apply a change that is already decided, that is the `paper-hands` agent. Documenting a flow cedes to `paper-flows`, system documentation to `paper-docs`, creating tokens to `paper-tokens`.
---

# Design a screen from the master

![How it works: clone the master, study the closest screen, design on a duplicate, choose a variation, build it in code](../../images/how-paper-design-works.png)

A master file holds your reference screens, components and tokens. A new design starts from a
clone of it, never from an empty file: an empty file means redrawing pieces that already exist,
and redrawn pieces drift.

Read `paper.config.md` first (project root, then `~/.claude/`). This skill uses `MASTER_FILE`,
`SOURCE_OF_TRUTH`, `THEMES`, `SCREEN_SIZES`, `FILE_PAGES` and `CODE_REPO`.

**No `MASTER_FILE`?** Ask which existing file to start from. If there is none, say so, create a
new file, run `paper-tokens`, and skip the clone steps.

## What a master needs

- **Reference screens** of the real product, grouped by section, in every theme you support.
- **Components built from the code**, each linked to the code component it represents. The screens
  are assembled from instances of them, not from loose layers.
- **Tokens** that match `SOURCE_OF_TRUTH`.
- **Named maintainers.** Everyone else works in clones and reports what is wrong or missing.

If the user's master lacks some of this, work with what it has and say what is missing. Do not
build it into the master from here.

## 1. Never write to the master

- The only write call that may name the master is the clone, as `cloneFileId`.
- Before every write, check `fileId`. If it is the master, do not send it.
- Always pass `fileId`. Some calls fall back to the file the user has open, which may be the
  master.
- If something in the master looks wrong or missing, tell the user. Do not fix it from here.

## 2. Clone it

1. `create_file` with `cloneFileId` set to the master and a `name` for the work.
2. `get_basic_info` on the new file. Its id is different, and it has the master's pages, tokens
   and components. If any are missing, stop and say so.
3. Give the user the link, and work only there.

If cloning fails, ask the user to duplicate the master by hand and send the link.

A clone is a snapshot: later changes to the master do not reach it. Long work may need a fresh
one.

If `FILE_PAGES` is set, create any page that is missing and put them in order with
`arrange_pages`.

## 3. Study before drawing

- **Find the nearest reference screen:** the same surface, the same kind of view, or the same
  flow. Read its layer tree. If nothing is close, say so before inventing a layout.
- **Find the components you need** and read `get_guide({ topic: "components/using" })`. Place
  instances and set their props. Do not redraw a control that exists. If a piece is missing, say
  so before drawing it.
- **Check against the code** when `CODE_REPO` is set. If the master and the code disagree, name
  the difference. Do not quietly pick one.

**A screen captured from the live app is a reference, not a base.** It arrives as loose layers
with fixed values: no components, no tokens. Rebuild it from instances, compare the two, then ask
whether to remove the capture.

## 4. Design

- Duplicate the reference screen into empty canvas and change the duplicate. Never edit the
  reference itself or place work over it.
- Put variations in a row so they compare at a glance. Name them `<screen> · <variation>`.
- Make variations differ in structure, not only in styling.
- Cover the themes and sizes in `THEMES` and `SCREEN_SIZES` that the change affects.
- Use realistic content, including the worst cases: the longest name, the most items, the empty
  state. Mark anything invented in a note outside the artboard, never inside the screen.
- Use flex layouts and named layers, so the design converts cleanly to code.

## 5. Show and iterate

After each round, show each new artboard once, with its name, the file link and the reference it
builds on. Change your own artboards in place. When one is chosen, ask whether to remove the
rest. Never delete anything you did not create, and never delete components or tokens.

Once a direction is chosen and only repetition is left (applying it to more screens, more themes),
hand a closed brief to `paper-hands`.

## 6. From the design to code

When the user asks for the chosen design in code:

- Read the artboard with `export_jsx` and `get_computed_styles`, never from a screenshot.
- Reuse the code component each instance is linked to, after checking that it supports the design.
- Use the codebase's own tokens and conventions, not the raw pixels and hex values Paper reports.

## Report

The file link, the artboards created, the references and components used, differences found
between master and code, and anything missing from the master.
