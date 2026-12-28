---
name: paper-docs
description: Write design-system documentation inside a Paper file, in three levels (tokens, components, patterns), each entry with a live specimen plus the rules that govern it. Use for "document this component", "add this to the system docs", "paper docs". Do NOT use to document a user flow, that is `paper-flows`. Do NOT use to create the token set, that is `paper-tokens`.
---

# Design-system documentation in Paper

![How it works: each entry has a number and name, live specimens, every state drawn and labeled, and rules that can be checked](../../images/how-paper-docs-works.png)

Read `paper.config.md` first (project root, then `~/.claude/`). This skill uses `COMPONENT_SPEC`,
`DOC_STYLE`, `FILE_LANGUAGE` and `COPY_STYLE`.

## The three levels

Every entry lives in exactly one of three artboards. Classify before writing:

| Level | Test | Artboard |
|---|---|---|
| **Token** | Contains no other element of the system | `Doc: tokens` |
| **Component** | Assembles tokens and has behaviour | `Doc: components` |
| **Pattern** | A rule that only shows when several components appear together | `Doc: patterns` |

If an entry could be two of these, it is not defined well enough. Split it until the test is
clear.

If the file already has documentation, read it with `get_jsx` and match its structure, badge style
and spacing instead of starting a second format. New sections go at the end. Never renumber
existing ones without asking.

## Anatomy of a section

Always in this order:

1. **Number and heading.** The heading names the entry.
2. **Specimens.** The real UI at real size, one frame per state.
3. **State labels.** A short caption beside each specimen.
4. **Rules.** The list of rules that govern the entry.

## Specimen or prose

- **Specimens are product.** Real size, bound to tokens. Build them by placing an instance of the
  component or duplicating it from the file, never by redrawing: redrawn specimens drift. A
  specimen with literal values is broken.
- **Prose talks about the system.** It uses the sizes and colours in `DOC_STYLE`, not the
  product's tokens. If prose is bound to them, changing the product scale reflows the
  documentation.
- **Schematic diagrams are illustrations.** They take neither.

State labels often sit inside specimen frames, so tell prose from product by its style, not by the
name of its parent.

## Writing rules

- **Document rules, not pictures.** Every line can be checked ("the footer sits 8px from every
  edge"), not a description of the drawing.
- **Draw every state you document.** A state described and not drawn is the most expensive
  documentation error. No drawing, no entry.
- **A number needs its reason.** "12px inset" is noise. "12px inset, 4px more than the footer, so
  the list reads as recessed" is a rule.
- **No colours or radii in prose.** The bound specimen carries them, so they are never out of
  date.
- **Cut what the specimen already shows.**

## When there is a component spec

If `COMPONENT_SPEC` is set, find the component's entry before writing:

- Use its name in the heading, so the two can be matched.
- Bring its rules over instead of rewording them. The Paper entry adds specimens, states and
  measurements.
- If the drawing contradicts the spec, raise the conflict. Never document both versions.

## Keeping it true

- **Docs change in the same session as the design.** Stale documentation is worse than none:
  people trust it.
- **Back up before rewriting a whole entry**, by duplicating it to a separate artboard. A small
  edit does not need it.
- **Never add to the system silently.** If the work produced a new component or pattern, say its
  name, its level and what it does, and wait for a yes.

Check `artboardId` before editing, and call `finish_working_on_nodes` when done.

## Report

Which artboard and section number, which states are drawn, where each specimen came from, and any
existing rule the new entry contradicts.
